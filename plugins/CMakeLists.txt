add_subdirectory(test_profiles)

option(FASTFLOAT "Enable fast_float plugin" OFF)
option(THREADED "Enable threaded plugin" OFF)

if(FASTFLOAT)
    add_subdirectory(fast_float)
endif()

if(THREADED)
    add_subdirectory(threaded)
endif()

set(EXTRA_LIBRARIES "${EXTRA_LIBRARIES}" PARENT_SCOPE)
