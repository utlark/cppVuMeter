cmake_minimum_required(VERSION 3.30)
project(cppVuMeter)

set(CMAKE_CXX_STANDARD 26)

add_executable(cppVuMeter main.cpp)

target_link_libraries(cppVuMeter PRIVATE portaudio)
