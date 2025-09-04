set(TIFICC_SOURCES tificc.c)

add_executable(tificc ${TIFICC_SOURCES})
target_link_libraries(tificc PRIVATE lcms2 utils_common TIFF::TIFF)
install(TARGETS tificc RUNTIME DESTINATION bin)

set(TIFICC_MAN tificc.1)

install(FILES ${TIFICC_MAN} DESTINATION share/man/man1)

