cmake_minimum_required(VERSION 3.10.0)
project(template VERSION 0.1.0 LANGUAGES C CXX)

set(CMAKE_RUNTIME_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/bin")

add_library(template template.cpp)

