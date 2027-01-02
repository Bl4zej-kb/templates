cmake_minimum_required(VERSION 3.10.0)
project({___--PROJECT_NAME--___} VERSION 0.1.0 LANGUAGES C CXX)

set(CMAKE_RUNTIME_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/bin")

add_executable({___--PROJECT_NAME--___} src/main.cpp)

target_include_directories({___--PROJECT_NAME--___} PRIVATE ${CMAKE_SOURCE_DIR}/inc)