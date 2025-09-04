cmake_minimum_required(VERSION 3.16)
project(LittleCMS VERSION 2.17 LANGUAGES C)

include(GNUInstallDirs)

set(LCMS2_VERSION_MAJOR 2)
set(LCMS2_VERSION_MINOR 17)
set(LCMS2_VERSION_MICRO 0)
set(LCMS2_VERSION "${LCMS2_VERSION_MAJOR}.${LCMS2_VERSION_MINOR}.${LCMS2_VERSION_MICRO}")
set(LIBRARY_VERSION "${LCMS2_VERSION_MAJOR}.0.${LCMS2_VERSION_MINOR}")

option(JPEG "Enable libjpeg support" OFF)
option(TIFF "Enable libtiff support" OFF)
# TODO
# option(TESTS "Enable testbed" OFF)
option(UTILS "Enable utils" OFF)

include(CheckCCompilerFlag)
include(CheckCSourceCompiles)
include(CheckFunctionExists)
include(CheckSymbolExists)

set(CARGS "")

if (NOT MSVC)
    check_c_compiler_flag("-fvisibility=hidden" HAS_VISIBILITY_HIDDEN)
    if (HAS_VISIBILITY_HIDDEN)
        list(APPEND CARGS -DHAVE_FUNC_ATTRIBUTE_VISIBILITY=1)
    endif()
endif()

include(TestBigEndian)
test_big_endian(IS_BIG_ENDIAN)
if (IS_BIG_ENDIAN)
    list(APPEND CARGS -DWORDS_BIGENDIAN=1)
endif()

if (WIN32 AND NOT MSVC)
    list(APPEND CARGS -D_POSIX_C_SOURCE=199503L)
endif()

check_symbol_exists(gmtime_r "time.h" HAVE_GMTIME_R)
if (HAVE_GMTIME_R)
    list(APPEND CARGS -DHAVE_GMTIME_R=1)
else()
    check_symbol_exists(gmtime_s "time.h" HAVE_GMTIME_S)
    if (HAVE_GMTIME_S)
        check_c_source_compiles("
            #include <time.h>
            int main() {
                time_t t;
                struct tm m;
                gmtime_s(&m, &t);
                return 0;
            }
        " GMTIME_S_LINKS)
        if (GMTIME_S_LINKS)
            list(APPEND CARGS -DHAVE_GMTIME_S=1)
        endif()
    endif()
endif()

if(JPEG)
    find_package(JPEG REQUIRED)
endif()
if(TIFF)
    find_package(TIFF REQUIRED)
endif()

check_c_source_compiles("
    #include <emmintrin.h>
    int main() { __m128i n = _mm_set1_epi8(42); return 0; }
" HAS_SSE2)
if (NOT HAS_SSE2)
    list(APPEND CARGS -DCMS_DONT_USE_SSE2=1)
endif()

if (MSVC)
    set(M_DEP "")
    set(THREADS_DEP "")
    set(DEPS "")
else()
    find_library(M_DEP m)
    find_package(Threads REQUIRED)
    set(THREADS_DEP Threads::Threads)
    check_function_exists(pthread_mutex_lock HAVE_PTHREAD_MUTEX_LOCK)
    if (HAVE_PTHREAD_MUTEX_LOCK)
        list(APPEND CARGS -DHasTHREADS=1)
    else()
        list(APPEND CARGS -DHasTHREADS=0)
    endif()
    set(DEPS ${M_DEP} ${THREADS_DEP})
endif()

check_symbol_exists(timespec_get "time.h" HAVE_TIMESPEC_GET)
if (HAVE_TIMESPEC_GET)
    list(APPEND CARGS -DHAVE_TIMESPEC_GET=1)
endif()

add_subdirectory(src)
add_subdirectory(include)

if (TESTS)
    add_subdirectory(testbed)
endif()

if (UTILS)
    add_subdirectory(utils)
endif()

set(EXTRA_LIBRARIES "")
add_subdirectory(plugins)

include(CMakePackageConfigHelpers)
configure_file(
    "${CMAKE_CURRENT_SOURCE_DIR}/cmake_lcms2.pc.in"
    "${CMAKE_CURRENT_BINARY_DIR}/lcms2.pc"
    @ONLY
)
install(FILES "${CMAKE_CURRENT_BINARY_DIR}/lcms2.pc" DESTINATION lib/pkgconfig)
