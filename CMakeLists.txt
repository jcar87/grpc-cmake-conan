cmake_minimum_required(VERSION 3.15)
project(test_package LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

find_package(protobuf CONFIG REQUIRED)
find_package(gRPC  REQUIRED)

#use RPATH instead of RUNPATH on Linux with GCC
add_link_options($<$<CXX_COMPILER_ID:GNU>:-Wl,--disable-new-dtags>)


add_executable(test_package test_package.cpp helloworld.proto)
target_link_libraries(test_package gRPC::grpc++)
target_include_directories(test_package PRIVATE ${CMAKE_CURRENT_BINARY_DIR})
if(TEST_ACTUAL_SERVER)
    target_compile_definitions(test_package PRIVATE -DTEST_ACTUAL_SERVER)
endif()
protobuf_generate(
    TARGET ${PROJECT_NAME}
    LANGUAGE cpp
)
protobuf_generate(
    TARGET ${PROJECT_NAME}
    LANGUAGE grpc
    GENERATE_EXTENSIONS .grpc.pb.h .grpc.pb.cc
    PLUGIN protoc-gen-grpc=$<TARGET_FILE:gRPC::grpc_cpp_plugin>
)
