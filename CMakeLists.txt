cmake_minimum_required(VERSION 3.20)

project(FriedProjectManager LANGUAGES CXX)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

if(NOT CMAKE_BUILD_TYPE AND NOT CMAKE_CONFIGURATION_TYPES)
    set(CMAKE_BUILD_TYPE Release CACHE STRING "Build configuration" FORCE)
endif()

# What the tool shares with the Fried Editor. Added before Qt is set up, so AUTOMOC does not run over it.
add_subdirectory(third_party/fried_core)

find_package(Qt6 REQUIRED COMPONENTS Widgets)

# Turns on AUTOMOC, which Q_OBJECT needs, and sets the C++ standard.
qt_standard_project_setup()

qt_add_executable(fried_project_manager
    src/build.h
    src/build.cpp
    src/build_target.h
    src/asset_check.h
    src/asset_check.cpp
    src/asset_panel.h
    src/asset_panel.cpp
    src/build_bar.h
    src/build_bar.cpp
    src/command_dialog.h
    src/command_dialog.cpp
    src/core_bridge.h
    src/display_editor.h
    src/display_editor.cpp
    src/engine_version.h
    src/editor_install.cpp
    src/editor_install.h
    src/editor_launcher.cpp
    src/editor_launcher.h
    src/editor_version_dialog.cpp
    src/editor_version_dialog.h
    src/engine_version.cpp
    src/engine_version_dialog.h
    src/engine_version_dialog.cpp
    src/help_label.h
    src/home_page.h
    src/home_page.cpp
    src/icon.h
    src/icon.cpp
    src/icon_dialog.h
    src/icon_dialog.cpp
    src/image_conversion.h
    src/image_conversion.cpp
    src/image_file_editor.h
    src/image_file_editor.cpp
    src/live_area.h
    src/live_area.cpp
    src/live_area_template.h
    src/live_area_template.cpp
    src/live_area_template_editor.h
    src/live_area_template_editor.cpp
    src/main.cpp
    src/main_window.h
    src/main_window.cpp
    src/new_project_dialog.h
    src/new_project_dialog.cpp
    src/page_scroll_area.h
    src/page_scroll_area.cpp
    src/platform.h
    src/project.h
    src/project.cpp
    src/project_template.h
    src/project_template.cpp
    src/last_location.h
    src/last_location.cpp
    src/recent_projects.h
    src/recent_projects.cpp
    src/storage.h
    src/storage.cpp
    src/toolchain_panel.h
    src/toolchain_panel.cpp
    src/storage_dialog.h
    src/storage_dialog.cpp
    src/android_sdk.h
    src/android_sdk.cpp
    src/emscripten_sdk.h
    src/emscripten_sdk.cpp
    src/windows_toolchain.h
    src/windows_toolchain.cpp
)

# Without this the tool opens a console window beside itself on Windows
set_target_properties(fried_project_manager PROPERTIES WIN32_EXECUTABLE TRUE)

qt_add_resources(fried_project_manager "templates"
    PREFIX "/"
    FILES
        templates/project/.gitignore
        templates/project/.vscode/c_cpp_properties.json
        templates/project/.vscode/extensions.json
        templates/project/.vscode/host-cmake.sh
        templates/project/.vscode/host-haxe.sh
        templates/project/.vscode/host-run.sh
        templates/project/.vscode/launch.json
        templates/project/.vscode/settings.json
        templates/project/.vscode/tasks.json
        templates/project/3ds/icon.png
        templates/project/CMakeLists.txt
        templates/project/assets/icon.png
        templates/project/cg50/icon-sel.png
        templates/project/cg50/icon-uns.png
        templates/project/nds/icon.bmp
        templates/project/assets/white.png
        templates/project/build.hxml
        templates/project/editor.hxml
        templates/project/assets/scenes/main.scene.yaml
        templates/project/project.fried
        templates/project/sce_sys/icon0.png
        templates/project/sce_sys/pic0.png
        templates/project/sce_sys/livearea/contents/bg.png
        templates/project/sce_sys/livearea/contents/startup.png
        templates/project/sce_sys/livearea/contents/template.xml
        templates/project/src/components/Quit.hx
        templates/project/switch/icon.jpg
)

target_link_libraries(fried_project_manager PRIVATE Qt6::Widgets fried_core)
