# SPDX-FileCopyrightText: 2006-2026 Istituto Italiano di Tecnologia (IIT)
# SPDX-License-Identifier: BSD-3-Clause

# Standalone Qt6 port of yarpmanager.
#
# This project is NOT part of the YARP build: it is configured on its own and
# finds an already installed YARP through find_package(YARP).
#
#   cmake -S yarpmanager-qt6 -B build-yarpmanager-qt6 \
#         -DYARP_DIR=<yarp install prefix>/lib/cmake/YARP -DQt6_DIR=<qt6>/lib/cmake/Qt6
#   cmake --build build-yarpmanager-qt6

cmake_minimum_required(VERSION 3.19)

project(yarpmanager-qt6
  LANGUAGES CXX
)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

include(GNUInstallDirs)

set(CMAKE_AUTOMOC ON)

# Keep YARP and Qt library paths in the installed executable
set(CMAKE_INSTALL_RPATH_USE_LINK_PATH ON)

# FIXME(yarpmanager-qt6): When YARP is built with Eigen, the static
# YARP_manager library links privately to YARP_math, but its package file does
# not look for it, so it must be found before "manager". It is not needed by
# this GUI, so it is optional. To be fixed in YARP.
find_package(YARP 4.0 QUIET OPTIONAL_COMPONENTS math)

find_package(YARP 4.0 REQUIRED
  COMPONENTS
    os
    # FIXME(yarpmanager-qt6): The static YARP_manager and YARP_profiler
    # libraries link privately to sig and companion, but their package files
    # do not look for them, so they must be found first. To be fixed in YARP.
    sig
    companion
    manager
    profiler
)
find_package(Qt6 6.2 REQUIRED
  COMPONENTS
    Core
    Gui
    Widgets
    # Almost all the icons are SVG: they are loaded at runtime through the
    # plugins of the Qt SVG module, so make sure that it is installed.
    Svg
)

# The name of the generated executable. It defaults to "yarpmanager-qt6" so
# that it does not clash with the Qt5 yarpmanager installed by YARP.
set(YARPMANAGER_QT6_OUTPUT_NAME "yarpmanager-qt6" CACHE STRING "Name of the yarpmanager Qt6 executable")

add_executable(yarpmanager-qt6 WIN32)

# Manager files
set(yarpmanager_manager_SRCS
  src-manager/aboutdlg.cpp
  src-manager/applicationviewwidget.cpp
  src-manager/clusterWidget.cpp
  src-manager/customtreewidget.cpp
  src-manager/entitiestreewidget.cpp
  src-manager/genericinfodlg.cpp
  src-manager/genericviewwidget.cpp
  src-manager/logwidget.cpp
  src-manager/main.cpp
  src-manager/mainwindow.cpp
  src-manager/moduleviewwidget.cpp
  src-manager/newapplicationwizard.cpp
  src-manager/resourceviewwidget.cpp
  src-manager/safe_manager.cpp
  src-manager/stdoutwindow.cpp
  src-manager/yscopewindow.cpp
)

set(yarpmanager_manager_HDRS
  src-manager/aboutdlg.h
  src-manager/applicationviewwidget.h
  src-manager/clusterWidget.h
  src-manager/customtreewidget.h
  src-manager/entitiestreewidget.h
  src-manager/genericinfodlg.h
  src-manager/genericviewwidget.h
  src-manager/logwidget.h
  src-manager/mainwindow.h
  src-manager/moduleviewwidget.h
  src-manager/newapplicationwizard.h
  src-manager/resourceviewwidget.h
  src-manager/safe_manager.h
  src-manager/stdoutwindow.h
  src-manager/template_res.h
  src-manager/yscopewindow.h
)

set(yarpmanager_manager_UI_FILES
  src-manager/aboutdlg.ui
  src-manager/applicationviewwidget.ui
  src-manager/clusterWidget.ui
  src-manager/genericinfodlg.ui
  src-manager/mainwindow.ui
  src-manager/moduleviewwidget.ui
  src-manager/resourceviewwidget.ui
  src-manager/stdoutwindow.ui
  src-manager/yscopewindow.ui
)


# Builder files
set(yarpmanager_builder_HDRS
  src-builder/applicationitem.h
  src-builder/arrow.h
  src-builder/builderitem.h
  src-builder/builderscene.h
  src-builder/builderwindow.h
  src-builder/commons.h
  src-builder/customtree.h
  src-builder/destinationportitem.h
  src-builder/itemsignalhandler.h
  src-builder/moduleitem.h
  src-builder/propertiestable.h
  src-builder/sourceportitem.h
  src-builder/yarpbuilderlib_global.h
  src-builder/yarpbuilderlib.h
)

set(yarpmanager_builder_SRCS
  src-builder/applicationitem.cpp
  src-builder/arrow.cpp
  src-builder/builderitem.cpp
  src-builder/builderscene.cpp
  src-builder/builderwindow.cpp
  src-builder/customtree.cpp
  src-builder/destinationportitem.cpp
  src-builder/itemsignalhandler.cpp
  src-builder/moduleitem.cpp
  src-builder/propertiestable.cpp
  src-builder/sourceportitem.cpp
  src-builder/yarpbuilderlib.cpp
)


# All files
set(yarpmanager_HDRS
  ${yarpmanager_manager_HDRS}
  ${yarpmanager_builder_HDRS}
)

set(yarpmanager_SRCS
  ${yarpmanager_manager_SRCS}
  ${yarpmanager_builder_SRCS}
)

set(yarpmanager_UI_FILES
  ${yarpmanager_manager_UI_FILES}
)


# Resource files
set(yarpmanager_QRC_FILES
  res.qrc
)
if(WIN32)
  set(yarpmanager_RC_FILES
    yarpmanager.rc
  )
endif()


# Generated files
qt6_add_resources(yarpmanager_QRC_GEN_SRCS ${yarpmanager_QRC_FILES})
qt6_wrap_ui(yarpmanager_UI_GEN_SRCS ${yarpmanager_UI_FILES})

source_group(
  TREE "${CMAKE_CURRENT_SOURCE_DIR}"
  PREFIX "Source Files"
  FILES
    ${yarpmanager_manager_SRCS}
    ${yarpmanager_builder_SRCS}
)
source_group(
  TREE "${CMAKE_CURRENT_SOURCE_DIR}"
  PREFIX "Header Files"
  FILES
    ${yarpmanager_manager_HDRS}
    ${yarpmanager_builder_HDRS}
)
source_group(
  "Resources Files"
    FILES
      ${yarpmanager_QRC_FILES}
      ${yarpmanager_RC_FILES}
)
source_group(
  "UI Files"
  FILES ${yarpmanager_UI_FILES}
)
source_group(
  "Generated Files"
  FILES
    ${yarpmanager_QRC_GEN_SRCS}
    ${yarpmanager_UI_GEN_SRCS}
)

target_sources(yarpmanager-qt6
  PRIVATE
    ${yarpmanager_SRCS}
    ${yarpmanager_HDRS}
    ${yarpmanager_QRC_FILES}
    ${yarpmanager_QRC_GEN_SRCS}
    ${yarpmanager_RC_FILES}
    ${yarpmanager_UI_GEN_SRCS}
    ${yarpmanager_UI_FILES}
)

target_include_directories(yarpmanager-qt6
  PRIVATE
    "${CMAKE_CURRENT_LIST_DIR}/src-builder"
    "${CMAKE_CURRENT_LIST_DIR}/src-manager"
    "${CMAKE_CURRENT_BINARY_DIR}"
)

if(MSVC)
  # MSVC does not ship dirent.h, use the bundled copy
  set(DIRENT_INCLUDE_DIR "${CMAKE_CURRENT_LIST_DIR}/extern/dirent" CACHE PATH "Path to the folder containing dirent.h")
  target_include_directories(yarpmanager-qt6 SYSTEM PRIVATE "${DIRENT_INCLUDE_DIR}")
endif()

target_link_libraries(yarpmanager-qt6
  PRIVATE
    YARP::YARP_os
    YARP::YARP_init
    YARP::YARP_manager
    YARP::YARP_profiler
    Qt6::Widgets
    Qt6::Gui
)

set_target_properties(yarpmanager-qt6
  PROPERTIES
    OUTPUT_NAME "${YARPMANAGER_QT6_OUTPUT_NAME}"
)

if(APPLE)
  option(YARPMANAGER_QT6_MACOS_BUNDLE "Build yarpmanager-qt6 as a macOS bundle" OFF)
  if(YARPMANAGER_QT6_MACOS_BUNDLE)
    set_source_files_properties(Resources/AppIcon.icns PROPERTIES MACOSX_PACKAGE_LOCATION "Resources")
    target_sources(yarpmanager-qt6 PRIVATE Resources/AppIcon.icns)
    set_target_properties(yarpmanager-qt6
      PROPERTIES
        MACOSX_BUNDLE TRUE
        MACOSX_BUNDLE_ICON_FILE AppIcon.icns
    )
  endif()
endif()

install(
  TARGETS yarpmanager-qt6
  RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
  BUNDLE DESTINATION ${CMAKE_INSTALL_BINDIR}
)
