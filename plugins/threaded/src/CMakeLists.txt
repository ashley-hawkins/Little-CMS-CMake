set(LCMS2_THREADED_SOURCES
    threaded_core.c
    threaded_main.c
    threaded_scheduler.c
    threaded_split.c
)

if(WIN32)
    configure_file(
        ${CMAKE_CURRENT_SOURCE_DIR}/lcms2_threaded.rc.in
        ${CMAKE_CURRENT_BINARY_DIR}/lcms2_threaded.rc
        @ONLY
    )
    enable_language(RC)
    list(APPEND LCMS2_THREADED_SOURCES ${CMAKE_CURRENT_BINARY_DIR}/lcms2_threaded.rc)
endif()

add_library(lcms2_threaded ${LCMS2_THREADED_SOURCES})

target_include_directories(lcms2_threaded
    PUBLIC
        ${CMAKE_CURRENT_SOURCE_DIR}/../include
        ${CMAKE_CURRENT_SOURCE_DIR}
)

target_link_libraries(lcms2_threaded
    PRIVATE lcms2 ${THREADS_DEP}
)

target_compile_options(lcms2_threaded PRIVATE ${CARGS})

set_target_properties(lcms2_threaded PROPERTIES
    VERSION ${LIBRARY_VERSION}
)

install(TARGETS lcms2_threaded
    EXPORT lcms2ThreadedTargets
    ARCHIVE DESTINATION lib
    LIBRARY DESTINATION lib
    RUNTIME DESTINATION bin
    INCLUDES DESTINATION include
)

set(EXTRA_LIBRARIES "${EXTRA_LIBRARIES}-llcms2_threaded " PARENT_SCOPE)
