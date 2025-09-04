set(COMMON_SRCS vprf.c xgetopt.c)

add_library(utils_common ${COMMON_SRCS})
target_link_libraries(utils_common PUBLIC lcms2)
target_include_directories(utils_common PUBLIC ${CMAKE_CURRENT_SOURCE_DIR})
