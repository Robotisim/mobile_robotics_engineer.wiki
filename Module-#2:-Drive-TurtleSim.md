### Module # 2 Overview :
- package : **drive_turtle**
- Package turtlesim is utilized to learn ROS2 Communnication sytem containing
    - Messages
    - Topics
    - Nodes
    - Launch Files

### Dependencies
- Ubuntu 22.04 LTS
- Vscode
- ROS2 Humble

### Running Project
- Create you own workspace
    ```
    mkdir -p ~/ros2_my_ws/src
    cd ~/ros2_my_ws/src
    ```
- Clone repository
    ```
    https://github.com/Robotisim/robotics_software_engineer.git
    ```
- Install dependencies
    ```
    cd ~/ros2_my_ws/src/robotics_software_engineer
    vcs import < dependencies.repos
    cd ~/ros2_my_ws/
    rosdep install --from-paths src --ignore-src -r -y
    ```
- Build your workspace
    ```
    cd ~/ros2_my_ws/
    colcon build && source ~/ros2_my_ws/install/setup.bash
    ```
- Run final launch file (There are other step wise created launch files as well)
    ```
     ros2 launch  drive_turtle p1_d_run_multi_turtlesim_drive.launch.py
    ```

