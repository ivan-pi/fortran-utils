
add_library(fortran_utils
    constants.f90 sorting.f90 types.f90 utils.f90
    mesh.f90
    ppm.f90
    optimize.f90
    special.f90
    amos.f90
)

# Expose .mod files
target_include_directories(fortran_utils PUBLIC
    $<BUILD_INTERFACE:${CMAKE_CURRENT_BINARY_DIR}>
    $<INSTALL_INTERFACE:include>
)

if(WITH_LAPACK)
    find_package(LAPACK REQUIRED)
    target_sources(fortran_utils
        PRIVATE lapack.f90 splines.f90 linalg.f90)
    target_link_libraries(fortran_utils PRIVATE LAPACK::LAPACK)
endif()

if(WITH_HDF5)
    find_package(HDF5 REQUIRED COMPONENTS Fortran)
    target_sources(fortran_utils
        PRIVATE h5_utils.f90)
    target_link_libraries(fortran_utils PRIVATE hdf5::hdf5_fortran)
endif()

add_subdirectory(legacy/amos)
target_link_libraries(fortran_utils PUBLIC p::amos)

# GNUInstallDirs conventions apply here
install(TARGETS fortran_utils amos
    EXPORT fortran_utils_Targets
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
    INCLUDES DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}
)

# Install Fortran module files (.mod)
install(DIRECTORY "${CMAKE_CURRENT_BINARY_DIR}/"
        DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}
        FILES_MATCHING PATTERN "*.mod")
