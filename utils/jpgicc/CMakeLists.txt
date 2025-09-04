set(JPGICC_SOURCES iccjpeg.c jpgicc.c)

add_executable(jpgicc ${JPGICC_SOURCES})
target_link_libraries(jpgicc lcms2 JPEG::JPEG utils_common ${M_DEP})
install(TARGETS jpgicc RUNTIME DESTINATION bin)

set(JPGICC_MAN jpgicc.1)

install(FILES ${JPGICC_MAN} DESTINATION share/man/man1)

