cmake_minimum_required(VERSION 3.5)

set(CMAKE_USER_MAKE_RULES_OVERRIDE ${CMAKE_SOURCE_DIR}/cmake/UserOverride.cmake)

project(fortranutils
    DESCRIPTION "Various utilities for Fortran programs"
    LANGUAGES Fortran)

set(CMAKE_MODULE_PATH ${PROJECT_SOURCE_DIR}/cmake)

option(WITH_LAPACK "Build with LAPACK support" ON)
option(WITH_HDF5 "Build with HDF5 support" OFF)

# Make sure that CMAKE_BUILD_TYPE is either Debug or Release:
if (NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE Debug
        CACHE STRING "Build type (Debug, Release)" FORCE)
endif ()
if (NOT (CMAKE_BUILD_TYPE STREQUAL "Debug" OR
        CMAKE_BUILD_TYPE STREQUAL "Release"))
    message("${CMAKE_BUILD_TYPE}")
    message(FATAL_ERROR "CMAKE_BUILD_TYPE must be one of: Debug, Release (current value: '${CMAKE_BUILD_TYPE}')")
endif ()

if (CMAKE_Fortran_COMPILER_ID STREQUAL "GNU")
    execute_process(COMMAND ${CMAKE_Fortran_COMPILER} -dumpversion
                        OUTPUT_VARIABLE GCC_VERSION)
    if (GCC_VERSION VERSION_LESS 4.5)
        set(common "-std=f2008 -Wall -Wextra -Wimplicit-interface -fPIC -Werror -fmax-errors=1")
        set(CMAKE_Fortran_FLAGS_RELEASE "${common} -O3 -march=native -ffast-math -funroll-loops")
        set(CMAKE_Fortran_FLAGS_DEBUG   "${common} -g -fbounds-check -fcheck-array-temporaries -fbacktrace")
    endif()

    # gfortran
    # Enable this if you want to check for single/double corruption (and use
    # the Debug build):
    #set(CMAKE_Fortran_FLAGS_DEBUG "${CMAKE_Fortran_FLAGS_DEBUG} -fdefault-real-8")
endif ()

include(GNUInstallDirs)

add_subdirectory(src)

include(CTest)
if(BUILD_TESTING)
    add_subdirectory(tests)
endif()

message("\n")
message("Configuration results")
message("---------------------")
message("Build type: ${CMAKE_BUILD_TYPE}")
message("Build tests: ${BUILD_TESTING}")
message("Fortran compiler: ${CMAKE_Fortran_COMPILER}")
if (CMAKE_BUILD_TYPE STREQUAL "Debug")
    message("Fortran compiler flags: ${CMAKE_Fortran_FLAGS_DEBUG}")
else ()
    message("Fortran compiler flags: ${CMAKE_Fortran_FLAGS_RELEASE}")
endif ()
message("With LAPACK: ${WITH_LAPACK}")
message("With HDF5: ${WITH_HDF5}")
message("Installation prefix: ${CMAKE_INSTALL_PREFIX}")

# Export target information
install(EXPORT fortran_utils_Targets
    FILE fortran_utilsTargets.cmake
    NAMESPACE fortran_utils::
    DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/fortran_utils
)

export(EXPORT fortran_utils_Targets
    FILE "${CMAKE_BINARY_DIR}/fortran_utilsTargets.cmake"
    NAMESPACE fortran_utils::
)

include(CMakePackageConfigHelpers)
configure_package_config_file(
    "${PROJECT_SOURCE_DIR}/cmake/fortran_utilsConfig.cmake.in"
    "${CMAKE_BINARY_DIR}/fortran_utilsConfig.cmake"
    INSTALL_DESTINATION "${CMAKE_INSTALL_LIBDIR}/cmake/fortran_utils"
)

install(FILES "${CMAKE_BINARY_DIR}/fortran_utilsConfig.cmake"
    DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/fortran_utils
)