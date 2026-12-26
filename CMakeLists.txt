cmake_minimum_required(VERSION 3.16)
project(PacketAnalyzer VERSION 2.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

include_directories(${CMAKE_SOURCE_DIR}/include)

add_executable(dpi_engine
    src/dpi_mt.cpp
    src/pcap_reader.cpp
    src/packet_parser.cpp
    src/sni_extractor.cpp
    src/types.cpp
)

if(APPLE)
    target_compile_options(dpi_engine PRIVATE -pthread -O2)
    target_link_options(dpi_engine PRIVATE -pthread)
else()
    find_package(Threads REQUIRED)
    target_compile_options(dpi_engine PRIVATE -O2)
    target_link_libraries(dpi_engine PRIVATE Threads::Threads)
endif()
