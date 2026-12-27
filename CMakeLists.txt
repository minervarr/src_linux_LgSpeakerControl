cmake_minimum_required(VERSION 3.20)

project(xboom_linux VERSION 0.1.0 LANGUAGES CXX)

# Linux platform of lg-speaker-control: the BlueZ RFCOMM transport and the C ABI
# shared library (libxboom_ffi.so) over the portable core (submodule src_LgSpeakerControl).
# Front ends (GTK, CLI, ...) are examples in test_LgSpeakerControl.
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_POSITION_INDEPENDENT_CODE ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

set(XBOOM_SANITIZE OFF CACHE BOOL "" FORCE)

# Release hardening. The point of the release profile is a shipped binary, not
# a debug one: keep stack protection and a fully resolved GOT.
option(XBOOM_RELEASE_HARDENING
  "Add stack protection and RELRO/NOW to Release builds" ON)
if(XBOOM_RELEASE_HARDENING AND CMAKE_BUILD_TYPE STREQUAL "Release")
  add_compile_options(-fstack-protector-strong -fstack-clash-protection)
  add_link_options(-Wl,-z,relro -Wl,-z,now)
endif()

# The core is the submodule src_LgSpeakerControl. A consumer that already provides
# the core (target xboom_core, e.g. an application with its own checkout) skips it.
if(NOT TARGET xboom_core)
  if(NOT EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/src_LgSpeakerControl/CMakeLists.txt")
    message(FATAL_ERROR
      "src_linux_LgSpeakerControl: the submodule src_LgSpeakerControl is not checked out.\n"
      "Run: git submodule update --init")
  endif()
  add_subdirectory(${CMAKE_CURRENT_SOURCE_DIR}/src_LgSpeakerControl
                   ${CMAKE_CURRENT_BINARY_DIR}/src_LgSpeakerControl)
endif()

# The C ABI shared library is for front ends that bind it (ctypes, ...). Embedding applications
# only need the RFCOMM transport and turn it off.
option(XBOOM_BUILD_FFI "Build libxboom_ffi.so (C ABI for front ends)" ON)

# --- Linux platform layer: BlueZ RFCOMM transport ---------------------------
# rfcomm.h is not self-contained: it expects bluetooth.h and the fixed-width
# integer types to be visible first. Check the combination the source uses.
include(CheckCXXSourceCompiles)
check_cxx_source_compiles("
  #include <cstdint>
  #include <bluetooth/bluetooth.h>
  #include <bluetooth/rfcomm.h>
  int main() { return 0; }
" XBOOM_HAVE_BLUEZ_RFCOMM)
if(NOT XBOOM_HAVE_BLUEZ_RFCOMM)
  if(XBOOM_BUILD_FFI)
    message(FATAL_ERROR
      "BlueZ headers (bluetooth/rfcomm.h) are required for the Linux platform")
  endif()
  message(WARNING
    "BlueZ headers (bluetooth/rfcomm.h) not found; xboom_platform_linux will not be built")
  return()
endif()

add_library(xboom_platform_linux STATIC rfcomm/src/rfcomm.cpp)
add_library(xboom::platform_linux ALIAS xboom_platform_linux)
set_target_properties(xboom_platform_linux PROPERTIES
  POSITION_INDEPENDENT_CODE ON)
target_include_directories(xboom_platform_linux PUBLIC
  ${CMAKE_CURRENT_SOURCE_DIR}/rfcomm/include)
target_link_libraries(xboom_platform_linux PUBLIC xboom::core)
target_compile_options(xboom_platform_linux PRIVATE
  -Wall -Wextra -Wpedantic -Wshadow -Wnon-virtual-dtor)

if(XBOOM_BUILD_FFI)
# --- C ABI shared library for front ends (ctypes, C, ...) --------------------------
# The portable half (core objects xboom::c) plus the Linux connect shim.
add_library(xboom_ffi SHARED native/xboom_linux.cpp $<TARGET_OBJECTS:xboom_c>)
target_include_directories(xboom_ffi PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/native)
target_link_libraries(xboom_ffi PRIVATE
  xboom::core
  xboom::platform_linux
)
target_compile_options(xboom_ffi PRIVATE
  -Wall
  -Wextra
  -Wpedantic
  -Wshadow
  -Wnon-virtual-dtor
)
set_target_properties(xboom_ffi PROPERTIES
  OUTPUT_NAME xboom_ffi
  LIBRARY_OUTPUT_DIRECTORY ${CMAKE_CURRENT_BINARY_DIR}/lib
)
target_link_options(xboom_ffi PRIVATE
  "-Wl,--version-script=${CMAKE_CURRENT_SOURCE_DIR}/native/xboom_ffi.map"
)
endif()

# Cross-module optimisation for a shipped build. The core is static, so every
# object that enters the facade has to be compiled for LTO to gain anything.
include(CheckIPOSupported)
check_ipo_supported(RESULT XBOOM_IPO_SUPPORTED OUTPUT XBOOM_IPO_ERROR)
if(CMAKE_BUILD_TYPE STREQUAL "Release" AND XBOOM_IPO_SUPPORTED)
  foreach(target xboom_core xboom_platform_linux xboom_ffi)
    if(TARGET ${target})
    set_property(TARGET ${target}
      PROPERTY INTERPROCEDURAL_OPTIMIZATION_RELEASE TRUE)
    endif()
  endforeach()
elseif(CMAKE_BUILD_TYPE STREQUAL "Release")
  message(STATUS "LTO unavailable, building without it: ${XBOOM_IPO_ERROR}")
endif()
