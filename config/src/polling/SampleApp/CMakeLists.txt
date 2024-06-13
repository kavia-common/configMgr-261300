cmake_minimum_required(VERSION 1.6.3)

PROJECT(polling_config)

set(RELEASE_TARGET "polling_config")

set(OpenCV_DIR "${RDK_PROJECT_ROOT_PATH}/opensource/src/opencv-3.1.0")
find_package(OpenCV REQUIRED)

set(SHADOW_ROOT_LIB_PATH "${RDK_PROJECT_ROOT_PATH}/sdk/fsroot/src/vendor/img/fs/shadow_root/usr/lib")
set(AMBA_DIR_PATH "${RDK_PROJECT_ROOT_PATH}/sdk/fsroot/src/amba")

# ---------- Adding source files ---------------------------------------------------

FILE(GLOB_RECURSE SOURCES
        "main.c"
     )

# ---------- Adding library & executables to be built ----------------------------------------

ADD_EXECUTABLE(${RELEASE_TARGET} ${SOURCES})

# ---------- Adding compiler flags -----------------------------------------------------

INCLUDE_DIRECTORIES( "../"
                     "../../..include"
                     "../../../../include"
                     ${INCLUDE_DIR_PATH}
                     ${OpenCV_INCLUDE_DIRS}
                   )

target_compile_options(${RELEASE_TARGET} PRIVATE -c -fPIC -Wall)

# ---------- Adding linker flags ---------------------------------------------------------

set(LD1 "-L${LIB_PATH}")
set(LD2 "-Wl,-rpath-link=${LIB_PATH}")
set(LD3 "-L${SHADOW_ROOT_LIB_PATH}")
set(LD4 "-Wl,-rpath-link=${SHADOW_ROOT_LIB_PATH}")
set(LD5 "-L${AMBA_DIR_PATH}/prebuild/imgproc/img_lib/")
set(LD6 "-L${AMBA_DIR_PATH}/prebuild/third-party/armv7-a-hf/alsa-lib/usr/lib/")
set(LD7 "-L${AMBA_DIR_PATH}/../share/libsccomm/bin/")
set(LD8 "-Wl,-unresolved-symbols=ignore-in-shared-libs")

set(CMAKE_EXE_LINKER_FLAGS "${CMAKE_EXE_LINKER_FLAGS} ${LD1} ${LD2} ${LD3} ${LD4} ${LD5} ${LD6} ${LD7} ${LD8}")

TARGET_LINK_LIBRARIES(${RELEASE_TARGET}
                      configmanager
                      pthread
                      rt
                      ${OpenCV_LIBS}
                     )

# ---------- Installing the targets ------------------------------------------------------------

INSTALL(TARGETS ${RELEASE_TARGET} RUNTIME DESTINATION bin)
