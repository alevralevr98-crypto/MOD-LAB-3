
cmake_minimum_required(VERSION 3.22)

project(MOD_LAB_V3)

add_library(MOD_LAB SHARED
    src/main.cpp
    src/ModMenu.cpp
)

find_library(log-lib log)

target_link_libraries(MOD_LAB
    ${log-lib}
)
