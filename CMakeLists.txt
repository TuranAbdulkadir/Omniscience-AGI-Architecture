cmake_minimum_required(VERSION 3.20)
project(OmniscienceAGI VERSION 1.0.0 LANGUAGES CXX CUDA)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -O3 -Wall")

include_directories(src)

add_executable(omniscience 
    src/main.cu
)
