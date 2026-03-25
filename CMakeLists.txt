cmake_minimum_required(VERSION 3.15)

project(Structure_From_Motions VERSION 1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_executable(MyExecutable
    src/main.cpp
    src/example.cpp
)

target_include_directories(Structure_From_Motions
    PRIVATE include
)