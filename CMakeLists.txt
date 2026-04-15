# The following five lines of boilerplate have to be in your project's CMakeLists.txt
cmake_minimum_required(VERSION 3.16)

# This allows the build system to find the AP and Station code as components
set(EXTRA_COMPONENT_DIRS "ap" "station")

include($ENV{IDF_PATH}/tools/cmake/project.cmake)
project(esp_csi_sensing)