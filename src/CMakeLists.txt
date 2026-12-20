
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
