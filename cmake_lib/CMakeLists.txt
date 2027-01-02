cmake_minimum_required(VERSION 3.10.0)
project({___--PROJECT_NAME--___} VERSION 0.1.0 LANGUAGES C CXX)

set(CMAKE_RUNTIME_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/bin")

add_library({___--PROJECT_NAME--___} lib.cpp)

