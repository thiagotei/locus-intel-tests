cmake_minimum_required(VERSION 3.16)
project(sido.ov LANGUAGES C CXX)

find_package(Git REQUIRED)

find_program(MAKE_EXE NAMES gmake nmake make)

SET (EXECUTABLE_OUTPUT_PATH ${PROJECT_BINARY_DIR}/bin)

set(BLA_VENDOR OpenBLAS)

add_library(Math::BLAS_LAPACK INTERFACE IMPORTED)
find_package(LAPACK REQUIRED)

set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -std=c++17  -Drestrict=__restrict__")


IF(NOT LAPACK_FOUND)
  message(FATAL_ERROR "OpenBLAS LAPACK is not found. Set -DOpenBLAS_ROOT=<>")
ENDIF()

INCLUDE_DIRECTORIES(${OpenBLAS_ROOT}/include/openblas ${PROJECT_SOURCE_DIR}/../include)

message(STATUS "LAPACK linker flags: ${LAPACK_LINKER_FLAGS}")
message(STATUS "LAPACK libraries: ${LAPACK_LIBRARIES}")
set_target_properties(Math::BLAS_LAPACK PROPERTIES INTERFACE_LINK_LIBRARIES
                                                   "${LAPACK_LINKER_FLAGS};${LAPACK_LIBRARIES}")

#add_executable(lu lu.cpp)
#target_link_libraries(lu PRIVATE Math::BLAS_LAPACK)

add_executable(class_lu class_lu.cpp)
target_link_libraries(class_lu PRIVATE Math::BLAS_LAPACK)

add_executable(non_class_lu non_class_lu.cpp)
target_link_libraries(non_class_lu PRIVATE Math::BLAS_LAPACK)

#foreach(LU 4 8 9 11 16)
#  set(a non_class_fixed_lu.${LU})
#  add_executable(${a} non_class_fixed_lu.cpp)
#  target_compile_definitions(${a} PUBLIC LU_SIZE=${LU})
#  target_link_libraries(${a} PRIVATE Math::BLAS_LAPACK)
#endforeach()
