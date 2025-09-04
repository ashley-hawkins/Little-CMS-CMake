set(FAST_FLOAT_TESTBED_SRCS threaded_testbed.c)

add_executable(threaded_testbed ${FAST_FLOAT_TESTBED_SRCS})

target_link_libraries(threaded_testbed
    PRIVATE lcms2_threaded lcms2 ${M_DEP}
)

target_compile_options(threaded_testbed PRIVATE ${CARGS})
target_compile_definitions(threaded_testbed PRIVATE PROFILES_DIR="${PROFILES_DIR}/")

enable_testing()
add_test(NAME threaded_testbed COMMAND fast_float_testbed)
set_tests_properties(threaded_testbed PROPERTIES TIMEOUT 600)
