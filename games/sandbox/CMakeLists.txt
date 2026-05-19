add_executable(sandbox
  src/main.cpp
)

set_target_properties(sandbox PROPERTIES
  CXX_STANDARD 20
  CXX_EXTENSIONS OFF
)

target_add_extra_warnings(sandbox)

target_link_libraries(sandbox PRIVATE
  kyxen::kyxen
)
