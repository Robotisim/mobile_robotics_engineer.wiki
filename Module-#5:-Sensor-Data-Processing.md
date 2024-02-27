### Module # 5 Overview :
- package : **drive_tb3**
- In this package we will learn how to write nodes to process sensor data from gazebo simulation and create Custom maze
    - Lidar for maze solving
    - Camera for line following
    - Custom World in Gazebo

### Dependencies
- Ubuntu 22.04 LTS
- Vscode
- ROS2 Humble
- Install Turtlebot 3 package
    ```
    sudo apt install ros-humble-gazebo-ros-pkgs
    sudo apt-get install ros-humble-turtlebot3-gazebo
    ```

### Running Project
- Create you own workspace ( if not done already )
    ```
    mkdir -p ~/ros2_my_ws/src
    cd ~/ros2_my_ws/src
    ```
- Clone repository ( if not done already )
    ```
    https://github.com/Robotisim/robotics_software_engineer.git
    ```
- Install dependencies( if not done already )
    ```
    vcs import < dependencies.repos
    rosdep install --from-paths src --ignore-src -r -y
    ```
- Install dependencies
    ```
    cd ~/ros2_my_ws/src/robotics_software_engineer
    vcs import < dependencies.repos
    cd ~/ros2_my_ws/
    rosdep install --from-paths src --ignore-src -r -y
    ```
- Export TurtleBot model
    ```
    export TURTLEBOT3_MODEL=waffle_pi
    ```
- Run robot maze solving using Lidar
    ```
     ros2 launch drive_tb3 ros2 launch  drive_tb3 p5_a_maze_solve.launch.py
    ```
- Run Line Following robot with Computer Vision
    ```
     ros2 launch drive_tb3 p5_b_line_following.launch.py

    ```

