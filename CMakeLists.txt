cmake_minimum_required(VERSION 3.16.0)

# Project root CMakeLists.txt
# Register project components
list(APPEND EXTRA_COMPONENT_DIRS
    "${CMAKE_CURRENT_LIST_DIR}/src"
    "${CMAKE_CURRENT_LIST_DIR}/lib/wifi_manager"
    "${CMAKE_CURRENT_LIST_DIR}/lib/llm_client"
)
list(REMOVE_DUPLICATES EXTRA_COMPONENT_DIRS)

include($ENV{IDF_PATH}/tools/cmake/project.cmake)

project(esp32-llm-serial)
