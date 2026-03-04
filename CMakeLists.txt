cmake_minimum_required(VERSION 3.1)
project(A-plus-B)

set(CMAKE_CXX_STANDARD 14)

include_directories(${PROJECT_SOURCE_DIR}/)

add_executable(code solution.cpp)