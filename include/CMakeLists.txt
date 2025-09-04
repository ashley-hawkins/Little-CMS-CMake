set(LCMS2_HEADERS
    lcms2.h
    lcms2_plugin.h
)

install(FILES ${LCMS2_HEADERS} DESTINATION include)

target_include_directories(lcms2 PUBLIC
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}>
    $<INSTALL_INTERFACE:include>)
