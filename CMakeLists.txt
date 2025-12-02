cmake_minimum_required(VERSION 3.20)
project(triangle LANGUAGES CXX)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_FLAGS_DEBUG "-Wall -Wextra -g")
set(CMAKE_CXX_FLAGS_RELEASE "-O3")
set(SRC_DIR "${CMAKE_SOURCE_DIR}/src")

if(NOT EMSCRIPTEN)
    find_package(OpenGL REQUIRED)
    find_package(glfw3 REQUIRED)
endif()

file(GLOB_RECURSE PROJECT_SOURCES
    "${SRC_DIR}/*.cpp"
)

add_executable(triangle
    ${PROJECT_SOURCES}
)

if(EMSCRIPTEN)
    target_link_options(triangle PRIVATE
        "-sUSE_GLFW=3"
        "-sUSE_WEBGL2=1"
        "-sFULL_ES3=1"
        "-sWASM=1"
        "-sALLOW_MEMORY_GROWTH=1"
        "--shell-file" "${CMAKE_SOURCE_DIR}/shell.html"
    )

    set_target_properties(triangle PROPERTIES
        OUTPUT_NAME "index"
        SUFFIX ".html"
    )
else()
    target_link_libraries(triangle PRIVATE
        OpenGL::GL
        glfw
    )
endif()
