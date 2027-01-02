# Copyright 2024 SSE4
# Distributed under the Boost Software License, Version 1.0.
# https://www.boost.org/LICENSE_1_0.txt

include(BoostTest OPTIONAL RESULT_VARIABLE HAVE_BOOST_TEST)

if(NOT HAVE_BOOST_TEST)
  return()
endif()

# The tests define init_unit_test_suite(), which needs a static Boost.Test.
if(BUILD_SHARED_LIBS)
  return()
endif()

if(BOOST_IOSTREAMS_ENABLE_BROTLI)
  boost_test(SOURCES brotli_test.cpp LINK_LIBRARIES Boost::iostreams Boost::unit_test_framework)
endif()
