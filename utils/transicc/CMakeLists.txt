set(TRANSICC_SOURCES transicc.c)

add_executable(transicc ${TRANSICC_SOURCES})
target_link_libraries(transicc lcms2 utils_common ${M_DEP})
install(TARGETS transicc RUNTIME DESTINATION bin)

set(TRANSICC_MAN transicc.1)

install(FILES ${TRANSICC_MAN} DESTINATION share/man/man1)
