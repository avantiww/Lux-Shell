cmake_minimum_required(VERSION 4.2.0 FATAL_ERROR)

set(PROJECT_NAME Lux)
project(${PROJECT_NAME})

set(CMAKE_CXX_STANDARD 17)

add_executable(${PROJECT_NAME} 
	src/main.cpp
)

add_subdirectory(external/glfw)
target_link_libraries(${PROJECT_NAME} glfw)