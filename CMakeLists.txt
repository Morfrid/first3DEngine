cmake_minimum_required(VERSION 3.16)
project(OpenGLTest C CXX)

set(CMAKE_CXX_STANDARD 17)

find_package(OpenGL REQUIRED)
find_package(glfw3 3.3 REQUIRED)

add_executable(app src/main.cpp src/glad.c)
target_include_directories(app PRIVATE include)
target_link_libraries(app PRIVATE glfw OpenGL::GL dl)