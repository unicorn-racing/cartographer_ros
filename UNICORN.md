# UNICORN Racing fork

Branch `unicorn` = upstream `ros2/cartographer_ros` `ros2` at 7433452, plus the changes of the UNICORN racing stack
(HMCL-UNIST/unicorn-racing-stack, `state_estimation/cartographer_ros`): `abseil_compat.h` and gflags definitions moved to
`src/flags.cpp`, so it builds against the newer abseil / gflags of ROS 2 Jazzy / Ubuntu 24.04. Use with
`unicorn-racing/cartographer` branch `unicorn`.

Checked 2026-12-04: `colcon build` of cartographer + cartographer_ros (+ msgs, rviz) on ROS 2 Jazzy (Ubuntu 24.04 image with
libceres, libabsl, lua5.2, protobuf) builds; `cartographer_node`, `cartographer_occupancy_grid_node`, offline and
pbstream tools are installed. Not run on data.
