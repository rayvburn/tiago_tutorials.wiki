    sudo apt install ros-$ROS_DISTRO-humanoid-nav-msgs
    sudo apt install ros-$ROS_DISTRO-moveit-ros-planning-interface
    sudo apt install ros-$ROS_DISTRO-four-wheel-steering-msgs
    sudo apt install ros-$ROS_DISTRO-urdf-geometry-parser
    sudo apt install ros-$ROS_DISTRO-twist-mux
    sudo apt install ros-$ROS_DISTRO-range-sensor-layer

    rosdep install --from-paths src --ignore-src --rosdistro kinetic --skip-keys="opencv2 opencv2-nonfree pal_laser_filters speed_limit_node sensor_to_cloud hokuyo_node libdw-dev python-graphitesend-pip python-statsd pal_filters pal_vo_server pal_usb_utils pal_pcl pal_pcl_points_throttle_and_filter pal_karto pal_local_joint_control camera_calibration_files pal_startup_msgs pal-orbbec-openni2 dummy_actuators_manager pal_local_planner gravity_compensation_controller current_limit_controller dynamic_footprint dynamixel_cpp tf_lookup slam_toolbox"