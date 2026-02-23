#=============================================================================
# CMake Project Template
#=============================================================================
#
# This is a CMake project template providing version management, build/install
# APIs, and standardized C++ library creation utilities.
#
# Usage:
#   # Configure
#   cmake -B build -G Ninja
#   cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
#
#   # Build
#   cmake --build build
#
#   # Install
#   cmake --install build
#   cmake --install build --prefix /custom/path
#
#   # Run tests
#   cmake -B build -G Ninja -Dmyproject_BUILD_TESTS=ON
#   ctest --test-dir build
#
#   # Format code
#   cmake --build build --target format
#
# Options:
#   myproject_BUILD_TESTS   - Build unit tests (default: OFF)
#   myproject_BUILD_EXAMPLES - Build examples (default: OFF)
#   myproject_BUILD_SHARED  - Build shared libraries (default: OFF)
#
# Version:
#   Project version is automatically derived from git tags (format: vX.Y.Z)
#   Create a tag: git tag v1.0.0
#
#=============================================================================

cmake_minimum_required(VERSION 3.10..4.1)

# Get version from git tag
include(cmake/get_version.cmake)
xc_get_project_version(PROJECT_VERSION)

# Initialize project with version
project(myproject LANGUAGES CXX VERSION ${PROJECT_VERSION})

#-----------------------------------------------------------------------------
# Project Options
#-----------------------------------------------------------------------------

# Build tests
option(${CMAKE_PROJECT_NAME}_BUILD_TESTS "Build unit tests" OFF)

# Build examples
option(${CMAKE_PROJECT_NAME}_BUILD_EXAMPLES "Build examples" OFF)

#-----------------------------------------------------------------------------

# Config file name for find_package()
set(CONFIG_FILE_NAME "${CMAKE_PROJECT_NAME}Config.cmake")

# Enable testing if tests are enabled
if(${CMAKE_PROJECT_NAME}_BUILD_TESTS)
    enable_testing()
endif()

# Include utility functions
include(cmake/xc_utils.cmake)

# Include dependency installation (optional)
include(cmake/install_deps.cmake)

# Add directory to format target
xc_add_format_dir(myproject)

# Add project subdirectory
add_subdirectory(myproject)

# Add test subdirectory if tests are enabled
if(${CMAKE_PROJECT_NAME}_BUILD_TESTS)
    include(cmake/install_test_deps.cmake)
    add_subdirectory(test)
endif()

# Add examples subdirectory if examples are enabled
if(${CMAKE_PROJECT_NAME}_EXAMPLES)
    add_subdirectory(examples)
endif()

# Include format configuration
include(cmake/formate.cmake)

#-----------------------------------------------------------------------------
# Installation Configuration
#-----------------------------------------------------------------------------

# Install export set
install(
    EXPORT ${CMAKE_PROJECT_NAME}
    NAMESPACE ${CMAKE_PROJECT_NAME}::
    FILE "${CMAKE_PROJECT_NAME}Targets.cmake"
    DESTINATION ${MYPROJECT_CMAKE_INSTALL_DIR}
)

# Generate and install config file for find_package()
include(CMakePackageConfigHelpers)

configure_package_config_file(
    "cmake/${CONFIG_FILE_NAME}.in"
    ${CONFIG_FILE_NAME}
    INSTALL_DESTINATION ${MYPROJECT_CMAKE_INSTALL_DIR}
    PATH_VARS CMAKE_PROJECT_NAME
)

install(FILES
    "${CMAKE_CURRENT_BINARY_DIR}/${CONFIG_FILE_NAME}"
    DESTINATION ${MYPROJECT_CMAKE_INSTALL_DIR}
)