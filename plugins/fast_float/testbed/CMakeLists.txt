set(FAST_FLOAT_TESTBED_SRCS fast_float_testbed.c)

add_executable(fast_float_testbed ${FAST_FLOAT_TESTBED_SRCS})

target_link_libraries(fast_float_testbed
    PRIVATE lcms2_fast_float lcms2 ${M_DEP}
)

target_compile_options(fast_float_testbed PRIVATE ${CARGS})
target_compile_definitions(fast_float_testbed PRIVATE PROFILES_DIR="${PROFILES_DIR}/")

enable_testing()
add_test(NAME fast_float_testbed COMMAND fast_float_testbed)
set_tests_properties(fast_float_testbed PROPERTIES TIMEOUT 600)
