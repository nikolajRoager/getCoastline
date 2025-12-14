cmake_minimum_required(VERSION 4.0)
project(getCoastline)

set(CMAKE_CXX_STANDARD 20)

find_package(TBB REQUIRED)
link_libraries(TBB::tbb)

find_package(PNG REQUIRED)
link_libraries(png)
add_executable(getCoatline main.cpp
        poly.h
        poly.cpp)
