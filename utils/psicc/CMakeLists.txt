set(PSICC_SOURCES psicc.c)

add_executable(psicc ${PSICC_SOURCES})
target_link_libraries(psicc lcms2 utils_common)
install(TARGETS psicc RUNTIME DESTINATION bin)

set(PSICC_MAN psicc.1)

install(FILES ${PSICC_MAN} DESTINATION share/man/man1)
