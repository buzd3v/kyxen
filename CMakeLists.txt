cmake_minimum_required(VERSION 3.21)

project(
  kyxen
  VERSION 0.1.0
  LANGUAGES CXX C
)

list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/cmake")

set(CPM_DOWNLOAD_VERSION "0.40.7")
set(CPM_DOWNLOAD_LOCATION "${CMAKE_CURRENT_SOURCE_DIR}/cmake/_deps/CPM-${CPM_DOWNLOAD_VERSION}.cmake")
get_filename_component(CPM_DOWNLOAD_DIRECTORY "${CPM_DOWNLOAD_LOCATION}" DIRECTORY)
file(MAKE_DIRECTORY "${CPM_DOWNLOAD_DIRECTORY}")

if(NOT EXISTS "${CPM_DOWNLOAD_LOCATION}")
  message(STATUS "Downloading CPM.cmake ${CPM_DOWNLOAD_VERSION} to ${CPM_DOWNLOAD_LOCATION}")
  file(
    DOWNLOAD
    "https://github.com/cpm-cmake/CPM.cmake/releases/download/v${CPM_DOWNLOAD_VERSION}/CPM.cmake"
    "${CPM_DOWNLOAD_LOCATION}"
    TLS_VERIFY ON
    STATUS CPM_DOWNLOAD_STATUS
  )

  list(GET CPM_DOWNLOAD_STATUS 0 CPM_DOWNLOAD_RESULT)
  list(GET CPM_DOWNLOAD_STATUS 1 CPM_DOWNLOAD_MESSAGE)
  if(NOT CPM_DOWNLOAD_RESULT EQUAL 0)
    file(REMOVE "${CPM_DOWNLOAD_LOCATION}")
    message(FATAL_ERROR "Failed to download CPM.cmake: ${CPM_DOWNLOAD_MESSAGE}")
  endif()
endif()

include("${CPM_DOWNLOAD_LOCATION}")
include(TargetAddExtraWarnings)

if(WIN32)
  set(BUILD_SHARED_LIBS OFF CACHE BOOL "Build shared libraries")
else()
  set(BUILD_SHARED_LIBS ON CACHE BOOL "Build shared libraries")
endif()

if(MSVC)
  add_compile_options(/JMC-)
endif()

add_subdirectory(kyxen)

if(PROJECT_IS_TOP_LEVEL)
  add_subdirectory(games)
endif()
