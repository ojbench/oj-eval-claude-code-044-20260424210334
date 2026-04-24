cmake_minimum_required(VERSION 3.10)

project(mystring)

set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Add executable
add_executable(code main.cpp)

# Set compiler options for better warnings
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS -Wall -Wextra -O2")