# Welcome to the UUV Simulator maintainers wiki!

This wiki page contains the information on the project's infrastructure aspects.

## Getting started

### ROS distributions supported

Currently, the `uuv_simulator` packages are supported for ROS 1 in the distributions

* [`kinetic`](https://wiki.ros.org/kinetic/Installation/Ubuntu)
* [`melodic`](https://wiki.ros.org/melodic/Installation/Ubuntu)

### Setting up the workspace

Follow the instructions to create a [catkin workspace](https://wiki.ros.org/catkin/Tutorials/create_a_workspace) and the copy this [`vcs` file](https://github.com/uuvsimulator/maintainers/blob/master/workspaces/uuv_simulator_full.repos) in `$HOME/catkin_ws/src` and run

```bash
vcs import < uuv_simulator_full.repos
```

This will clone all the repositories from the project in the workspace.

Remember to run `rosdep` to install all dependencies

```bash
rosdep install --from-paths src --ignore-src -r -y
```