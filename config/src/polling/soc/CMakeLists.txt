cmake_minimum_required(VERSION 1.6.3)

PROJECT(systemconfig)

set(RELEASE_TARGET "systemconfig")
set(RELEASE_LIB "libsystemconfig.so")

set(SHADOW_ROOT_LIB_PATH "${RDK_PROJECT_ROOT_PATH}/sdk/fsroot/src/vendor/img/fs/shadow_root/usr/lib")

# ---------- Adding source files ---------------------------------------------------

FILE(GLOB_RECURSE SOURCES
        "system_config_update.c"
     )

# ---------- Adding library & executables to be built ----------------------------------------

ADD_LIBRARY(${RELEASE_TARGET} SHARED ${SOURCES})

# ---------- Adding compiler flags -----------------------------------------------------

INCLUDE_DIRECTORIES( "../"
                     "../../../include"
                     "../../../../include"
                     "../../../configMgrSection"
                     ${INCLUDE_DIR_PATH}
                     ${INCLUDE_DIR_PATH}/../../../src/share/libsccomm/inc
                     ${INCLUDE_DIR_PATH}/../../../src/share/sc_config
                     ${INCLUDE_DIR_PATH}/../../../src/amba/include
                     ${INCLUDE_DIR_PATH}/../../../src/amba/prebuild/third-party/armv7-a-hf/alsa-lib/include
                     ${RDK_PROJECT_ROOT_PATH}/sysapps/apps/cgi/libcgicomm/inc
                     ${RDK_PROJECT_ROOT_PATH}/sysapps/apps/cgi/cgi
                     ${RDK_PROJECT_ROOT_PATH}/sysapps/apps/cgi/cgilib
                   )

target_compile_options(${RELEASE_TARGET} PRIVATE -c -fPIC -Wall)

# ---------- Adding linker flags ---------------------------------------------------------

set(LD1 "-L${LIB_PATH}")
set(LD2 "-Wl,-rpath-link=${LIB_PATH}")
set(LD3 "-L${SHADOW_ROOT_LIB_PATH}")
set(LD4 "-Wl,-rpath-link=${SHADOW_ROOT_LIB_PATH}")

set(CMAKE_SHARED_LINKER_FLAGS "${CMAKE_SHARED_LINKER_FLAGS} ${LD1} ${LD2} ${LD3} ${LD4}")

TARGET_LINK_LIBRARIES(${RELEASE_TARGET}
                      rfcconfig
                      pthread
                      secure_wrapper
                     )

# ---------- Installing the targets ------------------------------------------------------------

INSTALL(TARGETS ${RELEASE_TARGET} LIBRARY DESTINATION lib)
