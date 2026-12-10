cmake_minimum_required(VERSION 3.10)
project(mio_progetto CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

include(FetchContent)
set(BUILD_SHARED_LIBS OFF CACHE BOOL "" FORCE)
set(BUILD_EXAMPLES OFF CACHE BOOL "" FORCE)
FetchContent_Declare(
  raylib
  GIT_REPOSITORY https://github.com/raysan5/raylib.git
  GIT_TAG 5.5
  GIT_SHALLOW 1
)
FetchContent_MakeAvailable(raylib)
# Raccoglie tutti i .cpp dentro library/
file(GLOB LIBRARY_SOURCES CONFIGURE_DEPENDS  "${CMAKE_SOURCE_DIR}/src/library/*.cpp")

add_executable(mio_progetto
    src/main.cpp
    ${LIBRARY_SOURCES}
)

target_include_directories(mio_progetto PRIVATE
    ${CMAKE_SOURCE_DIR}/src/library
)

target_link_libraries(mio_progetto raylib)
