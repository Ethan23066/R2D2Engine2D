cmake_minimum_required(VERSION 3.21)
project(R2D2Engine2D LANGUAGES C CXX)

set(CMAKE_C_STANDARD 23)
set(CMAKE_CXX_STANDARD 23)
set(CMAKE_POSITION_INDEPENDENT_CODE ON)

include(GNUInstallDirs)
include(CTest)
include(FetchContent)

# Catalogue des options disponibles pour les jeux
option(BUILD_PY_BINDINGS "Build Python bindings (Free-Threaded preferred, GIL fallback)" ON)
option(BUILD_DEMO        "Build demo executable when its source is available" ON)
option(BUILD_AUDIO       "Build native audio support via miniaudio" ON)
option(BUILD_ONNX        "Build AI inference support via ONNX Runtime" OFF)

find_package(PkgConfig REQUIRED)
pkg_check_modules(GLFW REQUIRED IMPORTED_TARGET glfw3)
find_package(OpenGL REQUIRED)
find_package(Threads REQUIRED)

FetchContent_Declare(
    stb
    GIT_REPOSITORY https://github.com/nothings/stb
    GIT_TAG        master
    GIT_SHALLOW    TRUE
)
FetchContent_MakeAvailable(stb)

file(GLOB_RECURSE ENGINE_CPP_SRCS CONFIGURE_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/engine/core/*.cpp")
file(GLOB_RECURSE ENGINE_C_SRCS CONFIGURE_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/engine/core/*.c")
list(REMOVE_DUPLICATES ENGINE_C_SRCS)

add_library(r2d2_core STATIC ${ENGINE_CPP_SRCS} ${ENGINE_C_SRCS})

target_include_directories(r2d2_core PUBLIC
    ${CMAKE_CURRENT_SOURCE_DIR}
    ${CMAKE_CURRENT_SOURCE_DIR}/engine/core
    ${CMAKE_CURRENT_SOURCE_DIR}/engine/core/backend/gl3
    ${CMAKE_CURRENT_SOURCE_DIR}/engine/core/backend/gl3/glad
    ${stb_SOURCE_DIR}
)

target_compile_features(r2d2_core PUBLIC cxx_std_23)
target_link_libraries(r2d2_core PUBLIC PkgConfig::GLFW OpenGL::GL Threads::Threads)

# --- Module optionnel : Audio (miniaudio) ---
if(BUILD_AUDIO)
    FetchContent_Declare(
        miniaudio
        GIT_REPOSITORY https://github.com/mackron/miniaudio
        GIT_TAG        0.11.26
        GIT_SHALLOW    TRUE
    )
    set(MINIAUDIO_NO_EXTRA_NODES ON CACHE BOOL "" FORCE)
    set(MINIAUDIO_BUILD_EXAMPLES OFF CACHE BOOL "" FORCE)
    FetchContent_MakeAvailable(miniaudio)

    target_include_directories(r2d2_core PUBLIC ${miniaudio_SOURCE_DIR})
    target_link_libraries(r2d2_core PUBLIC miniaudio)
    target_compile_definitions(r2d2_core PUBLIC R2D2_HAS_AUDIO)

    if(UNIX)
        target_link_libraries(r2d2_core PUBLIC m dl)
    endif()
endif()

# --- Module optionnel : IA (ONNX Runtime - Linux / Windows) ---
if(BUILD_ONNX)
    set(ONNXRUNTIME_VERSION "1.32.0")

    if(WIN32)
        if(CMAKE_SYSTEM_PROCESSOR MATCHES "ARM64|aarch64")
            set(ORT_ARCHIVE "onnxruntime-win-arm64-${ONNXRUNTIME_VERSION}.zip")
        else()
            set(ORT_ARCHIVE "onnxruntime-win-x64-${ONNXRUNTIME_VERSION}.zip")
        endif()
    elseif(UNIX)
        if(CMAKE_SYSTEM_PROCESSOR MATCHES "ARM64|aarch64")
            set(ORT_ARCHIVE "onnxruntime-linux-aarch64-${ONNXRUNTIME_VERSION}.tgz")
        else()
            set(ORT_ARCHIVE "onnxruntime-linux-x64-${ONNXRUNTIME_VERSION}.tgz")
        endif()
    else()
        message(FATAL_ERROR "ONNX Runtime n'est configuré que pour Linux et Windows.")
    endif()

    FetchContent_Declare(
        onnxruntime_bin
        URL "https://github.com/microsoft/onnxruntime/releases/download/v${ONNXRUNTIME_VERSION}/${ORT_ARCHIVE}"
        DOWNLOAD_EXTRACT_TIMESTAMP TRUE
    )
    FetchContent_MakeAvailable(onnxruntime_bin)

    add_library(onnxruntime SHARED IMPORTED)
    if(WIN32)
        set_target_properties(onnxruntime PROPERTIES
            IMPORTED_IMPLIB "${onnxruntime_bin_SOURCE_DIR}/lib/onnxruntime.lib"
            IMPORTED_LOCATION "${onnxruntime_bin_SOURCE_DIR}/lib/onnxruntime.dll"
            INTERFACE_INCLUDE_DIRECTORIES "${onnxruntime_bin_SOURCE_DIR}/include"
        )
    else()
        set_target_properties(onnxruntime PROPERTIES
            IMPORTED_LOCATION "${onnxruntime_bin_SOURCE_DIR}/lib/libonnxruntime.so"
            INTERFACE_INCLUDE_DIRECTORIES "${onnxruntime_bin_SOURCE_DIR}/include"
        )
    endif()

    target_link_libraries(r2d2_core PUBLIC onnxruntime)
    target_compile_definitions(r2d2_core PUBLIC R2D2_HAS_ONNX)
    set(R2D2_ONNX_LIB_DIR "${onnxruntime_bin_SOURCE_DIR}/lib")
endif()

# Helper pour déployer la DLL (Windows) ou le RPATH (Linux) sur les cibles finales
function(r2d2_setup_onnx_runtime TARGET_NAME)
    if(BUILD_ONNX)
        if(WIN32)
            add_custom_command(TARGET ${TARGET_NAME} POST_BUILD
                COMMAND ${CMAKE_COMMAND} -E copy_if_different
                    "${R2D2_ONNX_LIB_DIR}/onnxruntime.dll"
                    "$<TARGET_FILE_DIR:${TARGET_NAME}>"
                COMMENT "Copie de onnxruntime.dll vers ${TARGET_NAME}"
            )
        elseif(UNIX)
            set_target_properties(${TARGET_NAME} PROPERTIES
                BUILD_RPATH "${R2D2_ONNX_LIB_DIR}"
                INSTALL_RPATH "$ORIGIN"
            )
        endif()
    endif()
endfunction()

# --- Module optionnel : Bindings Python (Modding) ---
if(BUILD_PY_BINDINGS)
    set(Python_FIND_UNVERSIONED_NAMES FIRST)
    find_package(Python 3.12 REQUIRED COMPONENTS Interpreter Development.Module)

    execute_process(
        COMMAND "${Python_EXECUTABLE}" -c "import sysconfig; print(sysconfig.get_config_var('Py_GIL_DISABLED') or 0)"
        OUTPUT_VARIABLE R2D2_PY_GIL_DISABLED
        OUTPUT_STRIP_TRAILING_WHITESPACE
    )

    if(R2D2_PY_GIL_DISABLED STREQUAL "1")
        set(R2D2_PYTHON_FREE_THREADED ON)
    else()
        set(R2D2_PYTHON_FREE_THREADED OFF)
    endif()

    FetchContent_Declare(
        nanobind
        GIT_REPOSITORY https://github.com/wjakob/nanobind
        GIT_TAG        v3.1.0
        GIT_SHALLOW    TRUE
    )
    set(NB_TEST OFF CACHE BOOL "" FORCE)
    set(NB_CREATE_INSTALL_RULES OFF CACHE BOOL "" FORCE)
    FetchContent_MakeAvailable(nanobind)

    if(R2D2_PYTHON_FREE_THREADED)
        nanobind_add_module(_r2d2 NB_SHARED FREE_THREADED bindings/bindings.cpp)
    else()
        nanobind_add_module(_r2d2 NB_SHARED bindings/bindings.cpp)
    endif()

    target_link_libraries(_r2d2 PRIVATE r2d2_core)
    set_target_properties(_r2d2 PROPERTIES PREFIX "")
    r2d2_setup_onnx_runtime(_r2d2)

    install(TARGETS _r2d2 LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR} RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR})
    if(BUILD_ONNX)
        file(GLOB ORT_SHARED_LIBS "${R2D2_ONNX_LIB_DIR}/*.so*" "${R2D2_ONNX_LIB_DIR}/*.dll")
        install(FILES ${ORT_SHARED_LIBS} DESTINATION ${CMAKE_INSTALL_LIBDIR})
    endif()
endif()

if(BUILD_DEMO)
    set(DEMO_MAIN "${CMAKE_CURRENT_SOURCE_DIR}/examples/demo/main.cpp")
    if(EXISTS "${DEMO_MAIN}")
        add_executable(r2d2_demo "${DEMO_MAIN}")
        target_link_libraries(r2d2_demo PRIVATE r2d2_core)
        r2d2_setup_onnx_runtime(r2d2_demo)
    endif()
endif()

if(BUILD_TESTING)
    add_executable(r2d2_performance_test tests/performance_profile_test.cpp)
    target_link_libraries(r2d2_performance_test PRIVATE r2d2_core)
    r2d2_setup_onnx_runtime(r2d2_performance_test)
    add_test(NAME r2d2_performance_test COMMAND r2d2_performance_test)
endif()
