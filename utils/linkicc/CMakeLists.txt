set(LINKICC_SOURCES linkicc.c)

add_executable(linkicc ${LINKICC_SOURCES})
target_link_libraries(linkicc lcms2 utils_common)
install(TARGETS linkicc RUNTIME DESTINATION bin)

set(LINKICC_MAN linkicc.1)

install(FILES ${LINKICC_MAN} DESTINATION share/man/man1)

