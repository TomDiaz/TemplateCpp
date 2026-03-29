include(cmake/deps.cmake)

cmake_minimum_required(VERSION 3.28)
project(MiProyecto LANGUAGES CXX)

set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin)

include(FetchContent)

add_executable(main src/main.cpp)
target_compile_features(main PRIVATE cxx_std_17)
target_include_directories(main PRIVATE include)

target_link_libraries(main PRIVATE deps)
