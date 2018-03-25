Welcome to the rotors_simulator wiki!
* `sudo apt-get install ros-kinetic-desktop-full ros-kinetic-joy ros-kinetic-octomap-ros ros-kinetic-mavlink python-wstool python-catkin-tools protobuf-compiler libgoogle-glog-dev ros-kinetic-control-toolbox`
* `sudo apt-get install ros-kinetic-rosflight` Package for interfacing to the ROSflight autopilot firmware over MAVLink
* 安裝ethz-asl/yaml_cpp_catkin
* `git clone https://github.com/ethz-asl/yaml_cpp_catkin.git`

* 安裝ethz-asl/mav_comm
* `git clone https://github.com/ethz-asl/mav_comm.git`
* 安裝ethz-asl/mav_comm 時會出現 CMake Warning ,CMakeLists.txt 的 find_package( Eigen ) 找不到,參考https://stackoverflow.com/questions/5922016/cmake-cant-find-eigen3 修改 CMakeLists.txt




Cannot build RotorS package #356
https://github.com/ethz-asl/rotors_simulator/issues/356


- git: {local-name: mav_comm, uri: 'https://github.com/ethz-asl/mav_comm.git'}
- git: {local-name: mavlink, uri: 'https://github.com/mavlink/mavlink-gbp-release.git', version: 'upstream'}
- git: {local-name: mavros, uri: 'https://github.com/ethz-asl/mavros.git'}
- git: {local-name: rotors_simulator, uri: 'https://github.com/ethz-asl/rotors_simulator.git'}

* 可能的解法 Cannot build RotorS package #356 https://github.com/ethz-asl/rotors_simulator/issues/356
