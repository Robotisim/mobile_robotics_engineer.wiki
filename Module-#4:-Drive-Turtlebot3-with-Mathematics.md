### Module # 4 Overview :
- package : **drive_tb3**
- Package Turtlebot 3 is utilized to learn 3D gazebo based Simulation. Go to goal behaviour is solved through Ecludian distance and trignometery
    - Manupilating launch files
    - 3D Gazebo Simulation
    - Multi Robot Spawning
    - Mathematical Equation to Robot Motion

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
- Export TurtleBot model
    ```
    export TURTLEBOT3_MODEL=waffle_pi
    ```
- Run go to goal launch file (There are other step-wise created launch files as well)
    ```
     ros2 launch  drive_tb3_m4 m4_d_maths.launch.py 
    ```

