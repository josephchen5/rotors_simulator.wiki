Welcome to the rotors_simulator wiki!
* `sudo apt-get install ros-kinetic-desktop-full ros-kinetic-joy ros-kinetic-octomap-ros ros-kinetic-mavlink python-wstool python-catkin-tools protobuf-compiler libgoogle-glog-dev ros-kinetic-control-toolbox`


* ethz-asl/yaml_cpp_catkin
* `git clone https://github.com/ethz-asl/yaml_cpp_catkin.git`

git clone git@github.com:ethz-asl/yaml_cpp_catkin.git

* `sudo apt-get install ros-kinetic-rosflight`
Package for interfacing to the ROSflight autopilot firmware over MAVLink


Cannot build RotorS package #356
https://github.com/ethz-asl/rotors_simulator/issues/356


- git: {local-name: mav_comm, uri: 'https://github.com/ethz-asl/mav_comm.git'}
- git: {local-name: mavlink, uri: 'https://github.com/mavlink/mavlink-gbp-release.git', version: 'upstream'}
- git: {local-name: mavros, uri: 'https://github.com/ethz-asl/mavros.git'}
- git: {local-name: rotors_simulator, uri: 'https://github.com/ethz-asl/rotors_simulator.git'}