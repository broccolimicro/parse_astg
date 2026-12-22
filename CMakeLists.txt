# This module is included by the Bok root build.
set(sources
    parse_astg/arc.cpp
    parse_astg/expression.cpp
    parse_astg/factory.cpp
    parse_astg/graph.cpp
    parse_astg/node.cpp
)
add_library(bok_parse_astg STATIC ${sources})
target_include_directories(bok_parse_astg PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}")
target_link_libraries(bok_parse_astg PUBLIC bok_parse_expression bok_parse bok_common)

if(BUILD_TESTING)
    set(test_sources)
    if(test_sources)
        add_executable(bok_parse_astg_test ${test_sources})
        target_include_directories(bok_parse_astg_test PRIVATE "${CMAKE_CURRENT_SOURCE_DIR}/tests")
        target_link_libraries(bok_parse_astg_test PRIVATE bok_parse_astg bok_parse_expression bok_parse bok_common GTest::gtest_main)
        add_test(NAME parse_astg COMMAND bok_parse_astg_test)
    endif()
endif()
