cmake_minimum_required(VERSION 3.17)
if(CMAKE_SOURCE_DIR STREQUAL CMAKE_CURRENT_SOURCE_DIR)
   project(port_freeimage LANGUAGES C CXX)
endif()
include(ExternalProject)
set(PORT_RUNTIME_OUTPUT "${CMAKE_BINARY_DIR}/output" CACHE PATH "Directory for port runtime libraries")
ExternalProject_Add(external_freeimage
   SOURCE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/driver"
   CMAKE_ARGS -DCMAKE_C_COMPILER=${CMAKE_C_COMPILER} -DCMAKE_CXX_COMPILER=${CMAKE_CXX_COMPILER}
      -DCMAKE_BUILD_TYPE=${CMAKE_BUILD_TYPE} -DCMAKE_LIBRARY_OUTPUT_DIRECTORY=${PORT_RUNTIME_OUTPUT}
      -DCMAKE_SYSROOT=${CMAKE_SYSROOT}
   BUILD_COMMAND ${CMAKE_COMMAND} --build <BINARY_DIR> --target port_freeimage --parallel 4
   BUILD_ALWAYS TRUE
   BUILD_BYPRODUCTS "${PORT_RUNTIME_OUTPUT}/libport_freeimage.so"
   INSTALL_COMMAND "")
add_library(port_freeimage SHARED IMPORTED GLOBAL)
set_target_properties(port_freeimage PROPERTIES IMPORTED_LOCATION "${PORT_RUNTIME_OUTPUT}/libport_freeimage.so")
target_include_directories(port_freeimage INTERFACE "${CMAKE_CURRENT_SOURCE_DIR}/../port_freeimage/include")
add_dependencies(port_freeimage external_freeimage)
add_custom_target(freeimage_build DEPENDS external_freeimage)
install(FILES "${PORT_RUNTIME_OUTPUT}/libport_freeimage.so" DESTINATION binary)
foreach(codec jpeg jxr openexr openjpeg png rawlite tiff4 webp)
   install(FILES "${PORT_RUNTIME_OUTPUT}/libport_${codec}.so" DESTINATION binary)
endforeach()
install(DIRECTORY "${CMAKE_CURRENT_SOURCE_DIR}/../port_freeimage/include/" DESTINATION include)
include(../../external/InstallElfClosure.cmake)
port_install_elf_closure(libport_freeimage.so)
