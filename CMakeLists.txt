cmake_minimum_required(VERSION 3.14)
project(nbtcpp VERSION 1.0.0 LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_POSITION_INDEPENDENT_CODE ON)

# ─── Options ──────────────────────────────────────────────────────────────────
option(NBTCPP_BUILD_EXAMPLES "Build example programs" ON)
option(NBTCPP_BUILD_TESTS    "Build unit tests"       OFF)

# ─── zlib ─────────────────────────────────────────────────────────────────────
# zlib 依赖经 vcpkg (ZLIB::ZLIB), 不再内部包含源码。
find_package(ZLIB REQUIRED)

# ─── Library sources ───────────────────────────────────────────────────────────
set(NBTCPP_SOURCES
    src/nbt_binary_reader.cpp
    src/nbt_binary_writer.cpp
    src/nbt_reader.cpp
    src/nbt_writer.cpp
    src/nbt_file.cpp
    src/tags/nbt_tag.cpp
    src/tags/nbt_container_tag.cpp
    src/tags/nbt_byte.cpp
    src/tags/nbt_short.cpp
    src/tags/nbt_int.cpp
    src/tags/nbt_long.cpp
    src/tags/nbt_float.cpp
    src/tags/nbt_double.cpp
    src/tags/nbt_string.cpp
    src/tags/nbt_byte_array.cpp
    src/tags/nbt_int_array.cpp
    src/tags/nbt_long_array.cpp
    src/tags/nbt_list.cpp
    src/tags/nbt_compound.cpp
    src/region_file.cpp
    src/chunk.cpp
    src/snbt/snbt_parser.cpp
    src/snbt/snbt_maker.cpp
    src/nbt_diff.cpp
)

# ─── Library ───────────────────────────────────────────────────────────────────
add_library(nbtcpp STATIC ${NBTCPP_SOURCES})
target_include_directories(nbtcpp
    PUBLIC  $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
            $<INSTALL_INTERFACE:include>
    PRIVATE src
)
target_link_libraries(nbtcpp PRIVATE ZLIB::ZLIB)
target_compile_definitions(nbtcpp PRIVATE NBTCPP_HAS_ZLIB)

# ─── Examples ──────────────────────────────────────────────────────────────────
if(NBTCPP_BUILD_EXAMPLES)
    add_subdirectory(examples)
endif()

# ─── Tests ─────────────────────────────────────────────────────────────────────
if(NBTCPP_BUILD_TESTS)
    enable_testing()
    # Add test subdirectory here when tests are implemented
endif()

# ─── Install ───────────────────────────────────────────────────────────────────
# zlib 为外部依赖 (vcpkg), 不随本库安装/导出。
option(NBTCPP_INSTALL "Generate install targets" OFF)
if(NBTCPP_INSTALL)
    install(TARGETS nbtcpp EXPORT nbtcpp-config
        ARCHIVE  DESTINATION lib
        LIBRARY  DESTINATION lib
        RUNTIME  DESTINATION bin
    )
    install(DIRECTORY include/ DESTINATION include)
    install(EXPORT nbtcpp-config DESTINATION share/nbtcpp/cmake)
endif()
