set(LCMS2_SRCS
    cmsalpha.c
    cmscam02.c
    cmscgats.c
    cmscnvrt.c
    cmserr.c
    cmsgamma.c
    cmsgmt.c
    cmshalf.c
    cmsintrp.c
    cmsio0.c
    cmsio1.c
    cmslut.c
    cmsmd5.c
    cmsmtrx.c
    cmsnamed.c
    cmsopt.c
    cmspack.c
    cmspcs.c
    cmsplugin.c
    cmsps2.c
    cmssamp.c
    cmssm.c
    cmstypes.c
    cmsvirt.c
    cmswtpnt.c
    cmsxform.c
)

if(WIN32 AND BUILD_SHARED_LIBS)
    configure_file(
        ${CMAKE_CURRENT_SOURCE_DIR}/lcms2.rc.in
        ${CMAKE_CURRENT_BINARY_DIR}/lcms2.rc
        @ONLY
    )
    enable_language(RC)
    list(APPEND LCMS2_SRCS ${CMAKE_CURRENT_BINARY_DIR}/lcms2.rc)
    add_definitions(-DCMS_DLL_BUILD=1)
endif()

add_library(lcms2 ${LCMS2_SRCS})

if(NOT MSVC)
    set_target_properties(lcms2 PROPERTIES C_VISIBILITY_PRESET hidden)
endif()

target_include_directories(lcms2
    PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}>
        $<INSTALL_INTERFACE:include>
)

target_link_libraries(lcms2
    PRIVATE ${DEPS}
)

target_compile_options(lcms2 PRIVATE ${CARGS})

set_target_properties(lcms2 PROPERTIES
    VERSION ${LIBRARY_VERSION}
    SOVERSION ${LCMS2_VERSION_MAJOR}
)

install(TARGETS lcms2
    EXPORT lcms2Targets
    ARCHIVE DESTINATION lib
    LIBRARY DESTINATION lib
    RUNTIME DESTINATION bin
    INCLUDES DESTINATION include
)

install(EXPORT lcms2Targets
    FILE lcms2Targets.cmake
    NAMESPACE lcms2::
    DESTINATION lib/cmake/lcms2
)
