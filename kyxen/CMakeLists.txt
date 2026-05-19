include("${CMAKE_CURRENT_LIST_DIR}/../cmake/KyxenDependencies.cmake")

add_library(kyxen
  src/Application.cpp
)

add_library(kyxen::kyxen ALIAS kyxen)

set_target_properties(kyxen PROPERTIES
  CXX_STANDARD 20
  CXX_EXTENSIONS OFF
)

target_add_extra_warnings(kyxen)

target_include_directories(kyxen
  PUBLIC
  "${CMAKE_CURRENT_LIST_DIR}/include"
)

target_link_libraries(kyxen
  PUBLIC
  SDL3::SDL3
)
