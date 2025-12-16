
set(CMAKE_VERBOSE_MAKEFILE 1)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

cmake_minimum_required(VERSION 4.1.0)

project(main)

# include_directories(${PROJECT_SOURCE_DIR}/include)
add_executable(main main.cpp)
# target_link_libraries(main PRIVATE event ws2_32 mswsock advapi32)






