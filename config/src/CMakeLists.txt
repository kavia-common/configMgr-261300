cmake_minimum_required(VERSION 1.6.3)

PROJECT(configmgr)

set(RELEASE_TARGET "configmanager")
set(RELEASE_LIB "libconfigmanager.so")

IF("$ENV{XCAM_MODEL}" STREQUAL "XHB1" OR "$ENV{XCAM_MODEL}" STREQUAL "XHC3")
  set(SHADOW_ROOT_LIB_PATH "${STAGING_DIR_TARGET}/sdk/fsroot/src/vendor/img/fs/shadow_root/usr/lib")
ELSE()
  set(SHADOW_ROOT_LIB_PATH "${RDK_PROJECT_ROOT_PATH}/sdk/fsroot/src/vendor/img/fs/shadow_root/usr/lib")
  set(AMBA_DIR_PATH "${RDK_PROJECT_ROOT_PATH}/sdk/fsroot/src/amba")
ENDIF()

# ---------- Adding required definition flags ---------------------------------

IF("$ENV{XCAM_MODEL}" STREQUAL "XHB1")
  ADD_DEFINITIONS(-DXHB1)
ENDIF()

IF("$ENV{XCAM_MODEL}" STREQUAL "XHC3")
  ADD_DEFINITIONS(-DXHC3)
ENDIF()

IF("$ENV{XCAM_MODEL}" STREQUAL "SCHC2")
  ADD_DEFINITIONS(-DXCAM2)
ENDIF()

# ---------- Adding source files ---------------------------------------------------

FILE(GLOB_RECURSE SOURCES
        "rdkc_config_params.c"
        "rdkc_mutex_handle.c"
        "polling/polling_config.c"
     )

# ---------- Adding library & executables to be built ----------------------------------------

ADD_LIBRARY(${RELEASE_TARGET} SHARED ${SOURCES})

# ---------- Adding compiler flags -----------------------------------------------------

INCLUDE_DIRECTORIES( "../include"
                     "../../include"
                     ${INCLUDE_DIR_PATH}
#Legacy specific
                     ${INCLUDE_DIR_PATH}/../../../src/share/libsccomm/inc
                     ${INCLUDE_DIR_PATH}/../../../src/share/sc_config
                     ${INCLUDE_DIR_PATH}/../../../src/share/sc_config/include
                     ${AMBA_DIR_PATH}
                     ${AMBA_DIR_PATH}/include
                     ${AMBA_DIR_PATH}/include/arch_s3l
                     ${AMBA_DIR_PATH}/kernel/private/include
                     ${AMBA_DIR_PATH}/kernel/private/include/arch_s3l
                     ${AMBA_DIR_PATH}/prebuild/third-party/armv7-a-hf/alsa-lib/include
                   )

IF("$ENV{XCAM_MODEL}" STREQUAL "XHB1" OR "$ENV{XCAM_MODEL}" STREQUAL "XHC3")
  target_compile_options(${RELEASE_TARGET} PRIVATE -c -g -fPIC -Wall)
ELSE()
  target_compile_options(${RELEASE_TARGET} PRIVATE -c -g -fPIC -Wall -mthumb -mfloat-abi=hard -Wno-error=sizeof-pointer-memaccess -Wno-error=unused-but-set-variable -fno-aggressive-loop-optimizations -fno-strict-aliasing -march=armv7-a -mfpu=neon -mtune=cortex-a9 -ftree-vectorize -fopt-info-vec-optimized -Wa,-mimplicit-it=thumb)
ENDIF()

# ---------- JSON CONFIG ENABLE check ---------------------------------------------------

set(SOC_JSON_CONFIG_ENABLE $ENV{SOC_JSON_CONFIG_ENABLE})

IF(SOC_JSON_CONFIG_ENABLE)

  target_compile_definitions(${RELEASE_TARGET} PRIVATE SOC_JSON_CONFIG_ENABLE=true)

  set(LD9 "-L${CMAKE_CURRENT_SOURCE_DIR}/polling/soc")

  TARGET_LINK_LIBRARIES(${RELEASE_TARGET}
                        systemconfig
                       )
ENDIF()

# ---------- Adding linker flags ---------------------------------------------------------

set(LD1 "-L${LIB_PATH}")
set(LD2 "-Wl,-rpath-link=${LIB_PATH}")
set(LD3 "-L${SHADOW_ROOT_LIB_PATH}")
set(LD4 "-Wl,-rpath-link=${SHADOW_ROOT_LIB_PATH}")
#Legacy specific
set(LD5 "-L${AMBA_DIR_PATH}/prebuild/imgproc/img_lib/")
set(LD6 "-L${AMBA_DIR_PATH}/prebuild/third-party/armv7-a-hf/alsa-lib/usr/lib/")
set(LD7 "-L${AMBA_DIR_PATH}/../share/libsccomm/bin/")
set(LD8 "-s")

set(CMAKE_SHARED_LINKER_FLAGS "${CMAKE_SHARED_LINKER_FLAGS} ${LD1} ${LD2} ${LD3} ${LD4} ${LD5} ${LD6} ${LD7} ${LD8} ${LD9}")

TARGET_LINK_LIBRARIES(${RELEASE_TARGET}
                      rdkloggers
                      rfcconfig
                      pthread
                     )

IF(NOT("$ENV{XCAM_MODEL}" STREQUAL "XHB1" OR "$ENV{XCAM_MODEL}" STREQUAL "XHC3"))

  TARGET_LINK_LIBRARIES(${RELEASE_TARGET}
                        sccomm
                        resolv
                        rt
                        asound
                        dl
                        m
                        ssl
                        crypto
                        jansson
                        img_algo_s3l
                       )
ENDIF()

# ---------- Installing the targets ------------------------------------------------------------

INSTALL(TARGETS ${RELEASE_TARGET} LIBRARY DESTINATION lib)
