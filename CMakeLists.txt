# ---- rdbsp v2 Project ----
cmake_minimum_required(VERSION 3.20)

project(rdbspv2)

include(CMakeDependentOption)

# set(CMAKE_BUILD_TYPE "Debug")
# set(CMAKE_BUILD_TYPE "Release")

add_executable(rdbsp Apps/rdbsp.cpp)

