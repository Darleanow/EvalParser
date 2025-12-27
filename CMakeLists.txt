cmake_minimum_required(VERSION 3.30)
project(EvalParser)

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

add_executable(
  EvalParser 
  src/main.cpp
)

target_include_directories(EvalParser PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/include)
