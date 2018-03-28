Welcome to the rotors_simulator wiki!

* sudo apt-get install python-pip
* sudo pip install future

* `sudo apt-get install ros-kinetic-desktop-full ros-kinetic-joy ros-kinetic-octomap-ros ros-kinetic-mavlink python-wstool python-catkin-tools protobuf-compiler libgoogle-glog-dev ros-kinetic-control-toolbox`
* `sudo apt-get install ros-kinetic-rosflight` Package for interfacing to the ROSflight autopilot firmware over MAVLink
## 安裝 ethz-asl/glog_catkin
* `git clone https://github.com/ethz-asl/glog_catkin.git`
* 出現錯誤修改CMakeLists.txt
* CONFIGURE_COMMAND cd ../glog_src/ && autoreconf -fi && ./configure --with-pic
* 修改為 CONFIGURE_COMMAND cd ../glog_src/ && ./configure --with-pic
## 安裝ethz-asl/yaml_cpp_catkin
* `git clone https://github.com/ethz-asl/yaml_cpp_catkin.git`
![1](https://github.com/josephchen5/rotors_simulator/blob/master/images/Screenshot%20from%202018-03-25%2012-56-54.png)
![2](https://github.com/josephchen5/rotors_simulator/blob/master/images/Screenshot%20from%202018-03-25%2013-00-51.png)
## 安裝ethz-asl/mav_comm
* `git clone https://github.com/ethz-asl/mav_comm.git`
* 安裝ethz-asl/mav_comm 時會出現 CMake Warning ,CMakeLists.txt 的 find_package( Eigen ) 找不到,參考https://stackoverflow.com/questions/5922016/cmake-cant-find-eigen3 修改 CMakeLists.txt
![4](https://github.com/josephchen5/rotors_simulator/blob/master/images/Screenshot%20from%202018-03-25%2018-19-28.png)
![3](https://github.com/josephchen5/rotors_simulator/blob/master/images/Screenshot%20from%202018-03-25%2013-21-29.png)
* 修改 ~/catkin_ws/src/mav_comm/mav_msgs/CMakeLists.txt
* 修改後 https://github.com/josephchen5/mav_comm/blob/master/mav_msgs/CMakeLists.txt
* 修改 ~/catkin_ws/src/mav_comm/planning_msgs/CMakeLists.txt
* 修改後 https://github.com/josephchen5/mav_comm/blob/master/planning_msgs/CMakeLists.txt
* 修改後安裝結果
![5](https://github.com/josephchen5/rotors_simulator/blob/master/images/Screenshot%20from%202018-03-25%2018-04-05.png)
## 安裝ethz-asl/rotors_simulator
* `git clone https://github.com/ethz-asl/rotors_simulator.git`
* 一樣會出現 CMake Warning ,CMakeLists.txt 的 find_package( Eigen ) 找不到,跟上面一樣
* 修改 ~/catkin_ws/src/rotors_simulator/rotors_control/CMakeLists.txt
* 修改後 https://github.com/josephchen5/rotors_simulator/blob/master/rotors_control/CMakeLists.txt
* 修改 ~/catkin_ws/src/rotors_simulator/rotors_gazebo_plugins/CMakeLists.txt
* 修改後 https://github.com/josephchen5/rotors_simulator/blob/master/rotors_gazebo_plugins/CMakeLists.txt
* 修改 ~/catkin_ws/src/rotors_simulator/rotors_hil_interface/CMakeLists.txt
* 修改後 https://github.com/josephchen5/rotors_simulator/blob/master/rotors_hil_interface/CMakeLists.txt
* 目前出現的問題
![6](https://github.com/josephchen5/rotors_simulator/blob/master/images/Screenshot%20from%202018-03-25%2022-00-20.png)
* 可能的解法 Cannot build RotorS package #356 https://github.com/ethz-asl/rotors_simulator/issues/356


- git: {local-name: mav_comm, uri: 'https://github.com/ethz-asl/mav_comm.git'}
- git: {local-name: mavlink, uri: 'https://github.com/mavlink/mavlink-gbp-release.git', version: 'upstream'}
- git: {local-name: mavros, uri: 'https://github.com/ethz-asl/mavros.git'}
- git: {local-name: rotors_simulator, uri: 'https://github.com/ethz-asl/rotors_simulator.git'}
# ROS_quadrotor_simulator
* 出現錯誤[ROS_quadrotor_simulator/action_controller/CMakeFiles/action_controller.dir/src/actionController.cpp.o] Error 1
* 參考解法 https://github.com/wilselby/ROS_quadrotor_simulator/issues/16
* `catkin_make clean`
* `catkin_make --pkg action_controller`