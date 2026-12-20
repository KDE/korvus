
add_subdirectory(utility)

add_library(qhauk_client STATIC)
if (TARGET Qt6::QtOpenAPIGeneratorJar)
    file(REMOVE_RECURSE ${CMAKE_CURRENT_SOURCE_DIR}/api/generated)
    qt_add_openapi_client(qhauk_client
        SPEC_FILE
            ${CMAKE_CURRENT_SOURCE_DIR}/api/hauk.yaml
        OUTPUT_DIRECTORY
            ${CMAKE_CURRENT_BINARY_DIR}/api/generated
        ADDITIONAL_PROPERTIES
            cppNamespace=Hauk
    )
    # we currently can't use the generator on android, so we have to copy the generated code manually
    add_custom_command(TARGET qhauk_client POST_BUILD
        #COMMAND ${CMAKE_COMMAND} -E rm -rf ${CMAKE_CURRENT_SOURCE_DIR}/api/generated
        COMMAND ${CMAKE_COMMAND} -E copy_directory
            ${CMAKE_CURRENT_BINARY_DIR}/api/generated
            ${CMAKE_CURRENT_SOURCE_DIR}/api/generated
   )
else()
    message(STATUS "Using pregenerated openapi code")
    file(GLOB client_code
         "api/generated/client/*.cpp"
    )
    target_sources(qhauk_client PRIVATE ${client_code})
    target_include_directories(qhauk_client PUBLIC
        ${CMAKE_CURRENT_SOURCE_DIR}/api/generated
        ${CMAKE_CURRENT_SOURCE_DIR}/api/generated/client
    )
    target_link_libraries(qhauk_client PUBLIC Qt6::Core Qt6::OpenApiCommon)
endif()
target_compile_options(qhauk_client PRIVATE -UQT_NO_CAST_FROM_ASCII)

add_library(qhauk STATIC
    haukreply.cpp
    qhauk.cpp
    qhaukmockpositionsource.cpp
    qhaukpositionhistory.cpp
    qhauksession.cpp
)
if (IOS)
    set_source_files_properties(qhauksession.cpp PROPERTIES COMPILE_FLAGS "-x objective-c++")
    find_library(UIKIT_LIBRARY UIKit)
    target_link_libraries(qhauk PRIVATE ${UIKIT_LIBRARY})
endif()
target_link_libraries(qhauk PRIVATE utility qhauk_client PUBLIC Qt6::Core Qt6::Positioning Qt6::Quick Qt6::Location)
ecm_add_qml_module(qhauk
        URI org.kde.hauk
        VERSION 1.0
        GENERATE_PLUGIN_SOURCE
)


ecm_finalize_qml_module(qhauk DESTINATION ${KDE_INSTALL_QMLDIR})

qt_add_executable(korvus MACOSX_BUNDLE main.cpp)
if (IOS)
    set(asset_catalog ${PROJECT_SOURCE_DIR}/ios/Assets.xcassets)
    target_sources(korvus PRIVATE ${asset_catalog})
    set_source_files_properties(${asset_catalog} PROPERTIES MACOSX_PACKAGE_LOCATION Resources)
    set_target_properties(korvus PROPERTIES XCODE_ATTRIBUTE_ASSETCATALOG_COMPILER_APPICON_NAME AppIcon)
elseif (APPLE)
    set_property(DIRECTORY APPEND PROPERTY CMAKE_CONFIGURE_DEPENDS ${PROJECT_SOURCE_DIR}/logo.svg)
    file(READ ${PROJECT_SOURCE_DIR}/logo.svg logo_svg)
    string(REGEX REPLACE "^.*<svg[^>]*>(.*)</svg>.*$" "\\1" logo_svg_content "${logo_svg}")
    file(WRITE ${CMAKE_CURRENT_BINARY_DIR}/korvus.svg
        "<svg xmlns=\"http://www.w3.org/2000/svg\" xmlns:xlink=\"http://www.w3.org/1999/xlink\" width=\"1024\" height=\"1024\" viewBox=\"0 0 1024 1024\">\n"
        "<defs><mask id=\"squircle\"><rect x=\"100\" y=\"100\" width=\"824\" height=\"824\" rx=\"185\" ry=\"185\" fill=\"white\"/></mask></defs>\n"
        "<g mask=\"url(#squircle)\"><g transform=\"translate(100 100) scale(3.433333)\">\n"
        "${logo_svg_content}"
        "</g></g>\n</svg>\n")
    ecm_add_app_icon(korvus ICONS ${CMAKE_CURRENT_BINARY_DIR}/korvus.svg)
elseif (ANDROID)
    set_target_properties(korvus PROPERTIES
        QT_ANDROID_PACKAGE_SOURCE_DIR ${PROJECT_SOURCE_DIR}/android
        QT_ANDROID_APP_ICON "@drawable/ic_launcher"
    )
elseif (WIN32)
    ecm_add_app_icon(korvus ICONS
        ${PROJECT_SOURCE_DIR}/icons/16-apps-korvus.png
        ${PROJECT_SOURCE_DIR}/icons/32-apps-korvus.png
        ${PROJECT_SOURCE_DIR}/icons/48-apps-korvus.png
        ${PROJECT_SOURCE_DIR}/icons/256-apps-korvus.png
    )
else()
    install(FILES ${PROJECT_SOURCE_DIR}/logo.svg DESTINATION ${KDE_INSTALL_ICONDIR}/hicolor/scalable/apps RENAME org.kde.korvus.svg)
    install(FILES org.kde.korvus.desktop DESTINATION ${KDE_INSTALL_APPDIR})
endif()
target_link_libraries(korvus PRIVATE qhaukplugin utilityplugin Qt6::Quick Qt6::QuickControls2)
set_target_properties(korvus
        PROPERTIES
            MACOSX_BUNDLE_INFO_PLIST "${CMAKE_CURRENT_SOURCE_DIR}/Info.plist"
            MACOSX_BUNDLE_GUI_IDENTIFIER org.kde.korvus
            MACOSX_BUNDLE_BUNDLE_NAME Korvus
            OUTPUT_NAME Korvus
)

set_source_files_properties(AppSettings.qml PROPERTIES
        QT_QML_SINGLETON_TYPE TRUE
)

ecm_add_qml_module(korvus
        URI org.kde.korvus
        VERSION 1.0
        QML_FILES
        AppSettings.qml
        HaukMap.qml
        Main.qml
        SettingsView.qml
        TouchMapView.qml
)
ecm_finalize_qml_module(korvus DESTINATION ${KDE_INSTALL_QMLDIR})

install(TARGETS korvus DESTINATION ${CMAKE_INSTALL_BINDIR})
