cmake_minimum_required(VERSION 3.20...4.5)
project(firmware LANGUAGES C)
include(FetchContent)
find_package(Dictator 0.6 REQUIRED)

# One project file, three stacks. Only the co_stack object dictionary goes
# into the firmware below; the other two show the same project generating
# C for current upstream CanFestival and for CANopenNode.

# co_stack, the CanFestival fork. Only its headers are used: include/ has no
# CMakeLists.txt, so the stack itself is not built.
FetchContent_Declare(co_stack
  URL https://github.com/RoboticsHardwareSolutions/co_stack/archive/0e1892cbd9dd17ce34a164c58b4c59458bface79.tar.gz
  URL_HASH SHA256=cd31212b9acef34e9fac10d7dc663c00ca430a9fbce45d1a0f85e51adcf16552
  SOURCE_SUBDIR include)
FetchContent_MakeAvailable(co_stack)
add_library(canfestival INTERFACE)
target_include_directories(canfestival INTERFACE "${co_stack_SOURCE_DIR}/include")

dictator_add_object_dictionary(od
  PROJECT  device.objdict
  STACK    co_stack
  LINK     canfestival
  EDS      device.eds
  CIA_DCF  device.dcf
  MARKDOWN device.md
  DOCS     docs/device.md   # committed; `od_update_docs` refreshes them
  README   README.md)

# Compiled, not linked: the object dictionary refers to the stack's
# functions, which this example doesn't build.
add_library(firmware OBJECT main.c)
target_link_libraries(firmware PRIVATE od)

# Current upstream CanFestival (beremiz/canfestival). Its headers include a
# canfestival_config.h that its own build generates; a small one stands in.
FetchContent_Declare(canfestival_upstream
  URL https://github.com/beremiz/canfestival/archive/c41b9cc7224398cc8f5a3b853f3743b395d02222.tar.gz
  URL_HASH SHA256=2a438b71075ca86106f08c46c330163a05fe50734f47b4870bfd20be51efd0b1
  SOURCE_SUBDIR include)
FetchContent_MakeAvailable(canfestival_upstream)
file(CONFIGURE OUTPUT "${CMAKE_CURRENT_BINARY_DIR}/canfestival_upstream/canfestival_config.h" CONTENT
"#define SDO_MAX_LENGTH_TRANSFER 32
#define SDO_BLOCK_SIZE 16
#define SDO_MAX_SIMULTANEOUS_TRANSFERS 1
#define NMT_MAX_NODE_ID 2
#define SDO_TIMEOUT_MS 3000
#define MAX_NB_TIMER 8
#define EMCY_MAX_ERRORS 1
#define LSS_TIMEOUT_MS 1000
#define LSS_FS_TIMEOUT_MS 100
#define REPEAT_SDO_MAX_SIMULTANEOUS_TRANSFERS_TIMES(repeat) repeat
#define REPEAT_NMT_MAX_NODE_ID_TIMES(repeat) repeat repeat
#define REPEAT_EMCY_MAX_ERRORS_TIMES(repeat) repeat
")
add_library(canfestival_upstream INTERFACE)
target_include_directories(canfestival_upstream INTERFACE
  "${canfestival_upstream_SOURCE_DIR}/include"
  "${canfestival_upstream_SOURCE_DIR}/include/unix"
  "${CMAKE_CURRENT_BINARY_DIR}/canfestival_upstream")
dictator_add_object_dictionary(od_upstream
  PROJECT device.objdict
  STACK   canfestival
  LINK    canfestival_upstream)

# CANopenNode v4. Its CANopen.c checks OD.h's counts with #error, so it is
# compiled against the generated OD.h (not linked). CO_driver_target.h comes
# from its example/ directory.
FetchContent_Declare(canopennode
  URL https://github.com/CANopenNode/CANopenNode/archive/9b8beed8367241e96ac03f916cd5a500bcb2cf23.tar.gz
  URL_HASH SHA256=2c4685768966ac61c958c9552c32ac405a35e8768af8a0764ba395d66a29f69d)
FetchContent_MakeAvailable(canopennode)
add_library(canopennode INTERFACE)
target_include_directories(canopennode INTERFACE
  "${canopennode_SOURCE_DIR}" "${canopennode_SOURCE_DIR}/example")
dictator_add_object_dictionary(od_canopennode
  PROJECT device.objdict
  STACK   canopennode
  LINK    canopennode)
add_library(canopennode_stack OBJECT "${canopennode_SOURCE_DIR}/CANopen.c")
target_link_libraries(canopennode_stack PRIVATE od_canopennode)
