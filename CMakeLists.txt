cmake_minimum_required(VERSION 3.31)
project(project_3)

set(CMAKE_CXX_STANDARD 20)

add_executable(project_3 src/main.cpp
        src/Graph.cpp
        src/Graph.h
        src/Pathfinder.cpp
        src/Pathfinder.h
        src/Edge.cpp
        src/Edge.h
)

file(COPY ${CMAKE_SOURCE_DIR}/data DESTINATION ${CMAKE_BINARY_DIR})