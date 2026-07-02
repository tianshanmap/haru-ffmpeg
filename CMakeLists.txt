# set minimum cmake version
cmake_minimum_required(VERSION 4.2 FATAL_ERROR)
project(haru_ffmpeg VERSION 1.0.0 LANGUAGES CXX)

# Set C++ standard
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(PkgConfig REQUIRED)

# Search for the required FFmpeg components
pkg_check_modules(FFMPEG REQUIRED IMPORTED_TARGET
        libavcodec
        libavformat
        libavutil
        libswscale
)
include(FetchContent)
FetchContent_Declare(
        file_utils
        GIT_REPOSITORY https://github.com/tianshanmap/haru-file-utils.git
        GIT_TAG main # Can be a tag (yaml-cpp-x.x.x), a commit hash, or a branch name (master)
)
FetchContent_MakeAvailable(file_utils)

# Define the library
add_library(haru_ffmpeg SHARED
        src/haru_ffmpeg.cpp
        include/haru_ffmpeg.h
)
target_link_libraries(haru_ffmpeg PkgConfig::FFMPEG file_utils)

# Target include directories (Public for users, Private for internal source)
target_include_directories(haru_ffmpeg PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
        $<INSTALL_INTERFACE:include>
)
