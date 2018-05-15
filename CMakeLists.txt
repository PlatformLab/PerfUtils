cmake_minimum_required (VERSION 2.6)

project("PerfUtils")
set(PerfUtils_VERSION_MAJOR 0)
set(PerfUtils_VERSION_MINOR 1)
set(PerfUtils_VERSION_PATCH 0)
set(PerfUtils_VERSION_TWEAK 0)

# List Headers
set(PerfUtils_HEADERS src/Atomic.h
                      src/CacheTrace.h
                      src/Cycles.h
                      src/Initialize.h
                      src/mkdir.h
                      src/Stats.h
                      src/TimeTrace.h
                      src/Util.h
                      cwrapper/cycles_wrapper.h
                      cwrapper/timetrace_wrapper.h)

# List Source
set(PerfUtils_SOURCE src/CacheTrace.cc
                     src/Cycles.cc
                     src/mkdir.cc
                     src/Stats.cc
                     src/TimeTrace.cc
                     src/Util.cc
                     cwrapper/timetrace_wrapper.cc
                     cwrapper/cycles_wrapper.cc)


# Set Complier Flags
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -O3 -DNDEBUG -fPIC -std=c++0x")
set(CMAKE_CFLAGS "${CMAKE_C_FLAGS} -O3 -DNDEBUG -fPIC -std=gnu99")

# Define Library
add_library(PerfUtils STATIC ${PerfUtils_SOURCE})
include_directories(src cwrappers)

# Define Intallers
install(TARGETS PerfUtils DESTINATION lib)
install(FILES ${PerfUtils_HEADERS} DESTINATION include/PerfUtils)

# Test
enable_testing()

add_executable(TimeTraceTest src/TimeTraceTest.cc)
target_link_libraries(TimeTraceTest PerfUtils)
add_test(TimeTraceTest TimeTraceTest)

add_executable(timetrace_wrapper_test cwrapper/timetrace_wrapper_test.c)
target_link_libraries(timetrace_wrapper_test PerfUtils)
add_test(timetrace_wrapper_test timetrace_wrapper_test)

add_executable(cycles_wrapper_test cwrapper/cycles_wrapper_test.c)
target_link_libraries(cycles_wrapper_test PerfUtils)
add_test(cycles_wrapper_test cycles_wrapper_test)

# Check
add_custom_target(check
    COMMAND scripts/cpplint.py --filter=-runtime/threadsafe_fn,-readability/streams,-whitespace/blank_line,-whitespace/braces,-whitespace/comments,-runtime/arrays,-build/include_what_you_use,-whitespace/semicolon,-build/include ${PerfUtils_HEADERS} ${PerfUtils_SOURCE}
    COMMAND ! grep '.\\{81\\}' ${PerfUtils_HEADERS} ${PerfUtils_SOURCE}
    WORKING_DIRECTORY ${PROJECT_SOURCE_DIR}
)