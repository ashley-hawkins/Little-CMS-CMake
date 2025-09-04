set(LCMS2_FAST_FLOAT_SOURCES
    fast_16_tethra.c
    fast_8_curves.c
    fast_8_matsh.c
    fast_8_matsh_sse.c
    fast_8_tethra.c
    fast_float_15bits.c
    fast_float_15mats.c
    fast_float_cmyk.c
    fast_float_curves.c
    fast_float_internal.h
    fast_float_lab.c
    fast_float_matsh.c
    fast_float_separate.c
    fast_float_sup.c
    fast_float_tethra.c
)

if(WIN32 AND BUILD_SHARED_LIBS)
    configure_file(
        ${CMAKE_CURRENT_SOURCE_DIR}/lcms2_fast_float.rc.in
        ${CMAKE_CURRENT_BINARY_DIR}/lcms2_fast_float.rc
        @ONLY
    )
    enable_language(RC)
    list(APPEND LCMS2_FAST_FLOAT_SOURCES ${CMAKE_CURRENT_BINARY_DIR}/lcms2_fast_float.rc)
endif()

add_library(lcms2_fast_float ${LCMS2_FAST_FLOAT_SOURCES})

if(NOT MSVC)
    set_target_properties(lcms2_fast_float PROPERTIES C_VISIBILITY_PRESET hidden)
endif()

target_include_directories(lcms2_fast_float
    PUBLIC
        ${CMAKE_CURRENT_SOURCE_DIR}/../include
        ${CMAKE_CURRENT_SOURCE_DIR}
)

target_link_libraries(lcms2_fast_float
    PRIVATE lcms2 ${M_DEP}
)

target_compile_options(lcms2_fast_float PRIVATE ${CARGS})

set_target_properties(lcms2_fast_float PROPERTIES
    VERSION ${LIBRARY_VERSION}
)

install(TARGETS lcms2_fast_float
    EXPORT lcms2FastFloatTargets
    ARCHIVE DESTINATION lib
    LIBRARY DESTINATION lib
    RUNTIME DESTINATION bin
    INCLUDES DESTINATION include
)

set(EXTRA_LIBRARIES "${EXTRA_LIBRARIES}-llcms2_fast_float " PARENT_SCOPE)
