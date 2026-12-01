cmake_minimum_required(VERSION 3.8)
project(rosidl_typesupport_xcdr_rclcpp_tests)

find_package(ament_cmake REQUIRED)

if(BUILD_TESTING)
  find_package(ament_cmake_gtest REQUIRED)
  find_package(ament_lint_auto REQUIRED)
  find_package(rcl REQUIRED)
  find_package(rosidl_runtime_c REQUIRED)

  ament_lint_auto_find_test_dependencies()
  get_target_property(runtime_c_includes rosidl_runtime_c::rosidl_runtime_c
    INTERFACE_INCLUDE_DIRECTORIES)
  find_file(runtime_constraints_header rosidl_runtime_c/constraints.h
    HINTS ${runtime_c_includes} NO_DEFAULT_PATH)
  if(runtime_constraints_header)
    find_package(rclcpp REQUIRED)
    find_package(rosidl_typesupport_xcdr_cpp_tests REQUIRED)
    ament_add_gtest(test_region_rclcpp test/test_region_rclcpp.cpp)
    target_compile_features(test_region_rclcpp PRIVATE cxx_std_20)
    target_link_libraries(test_region_rclcpp
      rclcpp::rclcpp
      rosidl_typesupport_xcdr_cpp_tests::rosidl_typesupport_xcdr_cpp_tests__rosidl_typesupport_cpp)
    find_package(rmw_zenoh_cpp QUIET)
    if(rmw_zenoh_cpp_FOUND)
      ament_add_gtest_test(test_region_rclcpp TEST_NAME test_region_zenoh
        ENV RMW_IMPLEMENTATION=rmw_zenoh_cpp ROS_DISABLE_LOANED_MESSAGES=0
        ZENOH_ROUTER_CHECK_ATTEMPTS=-1 "ZENOH_CONFIG_OVERRIDE=connect/endpoints=[]")
    endif()
    if(CMAKE_SYSTEM_NAME STREQUAL "Linux")
      add_library(no_endpoint_loans SHARED test/no_endpoint_loans.c)
      target_link_libraries(no_endpoint_loans rcl::rcl)
      ament_add_gtest_test(test_region_rclcpp TEST_NAME test_nonloaning_endpoint
        ENV RMW_IMPLEMENTATION=rmw_fastrtps_cpp ROS_DISABLE_LOANED_MESSAGES=0
        REGION_TEST_NO_ENDPOINT_LOANS=1 GTEST_FILTER=*nonloaning_endpoint*
        LD_PRELOAD=$<TARGET_FILE:no_endpoint_loans>)
    endif()
  endif()
endif()

ament_package()
