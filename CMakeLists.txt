cmake_minimum_required(VERSION 3.13)
project(talos_hotline_miami LANGUAGES C CXX)

set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(TALOS_DIR "" CACHE PATH "Path to local talos core checkout")
set(TALOS_GIT_REPOSITORY "https://github.com/eldandelion/talos.git"
    CACHE STRING "Git repository URL for FetchContent fallback")
set(TALOS_GIT_TAG "main" CACHE STRING "Git tag/branch for FetchContent fallback")

set(TALOS_BUILD_CLI OFF CACHE BOOL "" FORCE)
set(TALOS_BUILD_TESTS OFF CACHE BOOL "" FORCE)

if(TALOS_DIR AND EXISTS "${TALOS_DIR}/CMakeLists.txt")
    add_subdirectory("${TALOS_DIR}" "${CMAKE_CURRENT_BINARY_DIR}/talos-build")
elseif(EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/third_party/talos/CMakeLists.txt")
    add_subdirectory("${CMAKE_CURRENT_SOURCE_DIR}/third_party/talos"
                     "${CMAKE_CURRENT_BINARY_DIR}/talos-build")
else()
    include(FetchContent)
    FetchContent_Declare(
        talos
        GIT_REPOSITORY "${TALOS_GIT_REPOSITORY}"
        GIT_TAG "${TALOS_GIT_TAG}"
    )
    FetchContent_MakeAvailable(talos)
endif()

add_executable(hotline-miami-loader
    src/main.cpp
    src/hlm_hooks.cpp
)
target_compile_options(hotline-miami-loader PRIVATE -Wall -Wextra -Wno-unused-parameter)
target_link_libraries(hotline-miami-loader PRIVATE talos::core)

option(HLM_BUILD_TESTS "Build Hotline Miami integration test binary" ON)
if(HLM_BUILD_TESTS)
    find_package(PkgConfig QUIET)
    if(PkgConfig_FOUND)
        pkg_check_modules(SDL2 QUIET sdl2)
    endif()
    if(NOT SDL2_FOUND)
        find_path(SDL2_INCLUDE_DIRS NAMES SDL.h PATH_SUFFIXES SDL2)
    endif()

    enable_testing()
    add_executable(hlm_integration_tests
        tests/test_hlm_integration.cpp
        src/hlm_hooks.cpp
    )
    target_include_directories(hlm_integration_tests PRIVATE
        ${CMAKE_CURRENT_SOURCE_DIR}/src
        ${SDL2_INCLUDE_DIRS}
    )
    target_compile_options(hlm_integration_tests PRIVATE -Wall -Wextra -Wno-unused-parameter)
    target_link_libraries(hlm_integration_tests PRIVATE talos::core)
    add_test(NAME hlm_integration_tests
             COMMAND hlm_integration_tests
             WORKING_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR})
endif()
