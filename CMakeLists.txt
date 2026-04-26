cmake_minimum_required(VERSION 3.22)

project(hello_world VERSION 0.1 LANGUAGES CXX C)

# ----------------------------------------------------------------------------
# Global C++ settings
# ----------------------------------------------------------------------------
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# ----------------------------------------------------------------------------
# TT-Metal paths
# ----------------------------------------------------------------------------
if("$ENV{TT_METAL_HOME}" STREQUAL "")
    message(FATAL_ERROR
        "TT_METAL_HOME is not set.\n"
        "Export it before running cmake:\n"
        "  export TT_METAL_HOME=/path/to/tt-metal")
endif()

set(TT_METAL_HOME "$ENV{TT_METAL_HOME}")

if(NOT DEFINED TT_METAL_BUILD_DIR)
    set(TT_METAL_BUILD_DIR "${TT_METAL_HOME}/build")
    if(NOT EXISTS "${TT_METAL_BUILD_DIR}/tt_metal" AND
       EXISTS "${TT_METAL_HOME}/build_Release/tt_metal")
        set(TT_METAL_BUILD_DIR "${TT_METAL_HOME}/build_Release")
        message(STATUS "Using legacy build dir: ${TT_METAL_BUILD_DIR}")
    endif()
endif()

message(STATUS "TT_METAL_HOME      : ${TT_METAL_HOME}")
message(STATUS "TT_METAL_BUILD_DIR : ${TT_METAL_BUILD_DIR}")

# ----------------------------------------------------------------------------
# Shared target configuration
# ----------------------------------------------------------------------------
set(TT_COMMON_COMPILE_DEFINITIONS
    FMT_HEADER_ONLY
    SPDLOG_FMT_EXTERNAL
)

set(TT_COMMON_COMPILE_OPTIONS
    -Wdelete-non-virtual-dtor
    -Wreturn-type
    -Wswitch
    -Wuninitialized
    -Wno-unused-parameter
    -mavx2
    -fPIC
    -fvisibility-inlines-hidden
    -fno-lto

    $<$<CXX_COMPILER_ID:Clang>:-Wsometimes-uninitialized>
    $<$<CXX_COMPILER_ID:Clang>:-Wno-c++11-narrowing>
    $<$<CXX_COMPILER_ID:Clang>:-Wno-error=local-type-template-args>
    $<$<CXX_COMPILER_ID:Clang>:-Wno-delete-non-abstract-non-virtual-dtor>
    $<$<CXX_COMPILER_ID:Clang>:-Wno-c99-designator>
    $<$<CXX_COMPILER_ID:Clang>:-Wno-shift-op-parentheses>
    $<$<CXX_COMPILER_ID:Clang>:-Wno-non-c-typedef-for-linkage>
    $<$<CXX_COMPILER_ID:Clang>:-Wno-deprecated-this-capture>
    $<$<CXX_COMPILER_ID:Clang>:-Wno-deprecated-volatile>
    $<$<CXX_COMPILER_ID:Clang>:-Wno-deprecated-builtins>
    $<$<CXX_COMPILER_ID:Clang>:-Wno-deprecated-declarations>

    $<$<CXX_COMPILER_ID:GNU>:-Wno-deprecated>
    $<$<CXX_COMPILER_ID:GNU>:-Wno-deprecated-declarations>
    $<$<CXX_COMPILER_ID:GNU>:-Wno-attributes>
    $<$<CXX_COMPILER_ID:GNU>:-Wno-stringop-overread>
    $<$<CXX_COMPILER_ID:GNU>:-Wno-stringop-overflow>
    $<$<CXX_COMPILER_ID:GNU>:-Wno-maybe-uninitialized>
    $<$<CXX_COMPILER_ID:GNU>:-Wno-narrowing>
    $<$<CXX_COMPILER_ID:GNU>:-Wno-non-template-friend>
    $<$<CXX_COMPILER_ID:GNU>:-Wno-error=non-template-friend>
)

set(TT_COMMON_INCLUDE_DIRS
    ${TT_METAL_HOME}/build/include
    ${TT_METAL_HOME}/build/include/metalium-thirdparty
)

set(TT_COMMON_LINK_LIBRARIES
    tt_metal
    fmt
)

# ----------------------------------------------------------------------------
# Helper: add a TT-Metal host executable
# Usage: add_tt_executable(target_name examples/.../host/main.cpp [more_sources...])
# ----------------------------------------------------------------------------


function(add_tt_executable TARGET_NAME)
    add_executable(${TARGET_NAME} ${ARGN})

    set_target_properties(${TARGET_NAME} PROPERTIES
        CXX_STANDARD ${CMAKE_CXX_STANDARD}
        CXX_STANDARD_REQUIRED ${CMAKE_CXX_STANDARD_REQUIRED}
        CXX_EXTENSIONS ${CMAKE_CXX_EXTENSIONS}
    )

    target_compile_definitions(${TARGET_NAME} PRIVATE ${TT_COMMON_COMPILE_DEFINITIONS})

    target_compile_options(${TARGET_NAME} PRIVATE ${TT_COMMON_COMPILE_OPTIONS})

    target_include_directories(${TARGET_NAME} PRIVATE ${TT_COMMON_INCLUDE_DIRS})

    target_link_directories(${TARGET_NAME} PRIVATE ${TT_METAL_BUILD_DIR}/lib)

    target_link_libraries(${TARGET_NAME} PRIVATE ${TT_COMMON_LINK_LIBRARIES})
endfunction()

add_tt_executable(
    element_wise_vector_add
    examples/element_wise_vector_add/host/main.cpp
)
