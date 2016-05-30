Welcome to the pr2_planning wiki!

This wiki is not only about the monolithic_pr2_planner but also documents the changes I made in its dependencies while migration.

I plan to do the migration in two steps:

1. Migrate from rosbuild (groovy) to catkin (groovy).

2. Migrate from catkin(groovy) to catkin(indigo).

I expect the step 1 to mostly involve boilerplate code, for which I am using [catkinize](https://github.com/ros-infrastructure/catkinize) package.

#### Note

1. Packages with minimal dependencies: leatherman, sbpl_geometry_utils, ikfast_pr2 (on orocos_kdl)

## 1. Rosbuild to Catkin (groovy)

Packages whose debian source are not available through apt-get:

1. leatherman : groovy(catkin) version available in aurone's [account](https://github.com/aurone/leatherman/tree/groovy). He also has the indigo version.
2. sbpl_geometry_utils: groovy(catkin) version available at sbpl's [account](https://github.com/sbpl/sbpl_geometry_utils). It doesn't seem to have an indigo version.
3. sbpl_manipulation_components: Only groovy(rosbuild) version available at [bcohen](https://github.com/bcohen/sbpl_manipulation/tree/groovy). It requires to be only linked with moveit_distance_field. Note that there is no library of this name as distance_field is a subfolder of moveit and I had to pass the absolute path to the library through find_library (which is the recommended way to do so).
Note: I figured this out. It is part of the moveit_core package. I am supposed to inlcude and link moveit_core. `distance_field` will be found out by CMake. However, `sbpl_manipulation_components` uses the feurte version of distance_field and API has changed in hydro/indigo.

Dependencies available via apt-get:

1. geometric_shapes: All versions avaialble.

2. pr2_arm_kinematics: All versions available as part of pr2_kinematics stack/metapackage. However there is no groovy(catkin) version.

3. arm_navigation_msgs * : Package has been deprecated and is available as part of the [arm_navigation](http://wiki.ros.org/arm_navigation?distro=groovy) stack. Its replacement is the [Moveit](http://moveit.ros.org/) package. [Following](https://github.com/aurone/leatherman/commit/d3f35134b1878bd821f4073f16b61ea27814670c) is an example of porting to Moveit.
There has been a change in API in the moveit_msgs port of arm_navigation msgs, at least in `OrientedBoundedBox.h`. Better to use [arm_navigation_msgs](https://github.com/shivamvats/arm_navigation_msgs) and upgrade to [moveit_msgs](https://github.com/ros-planning/moveit_msgs) if need be.

4. orocos_kdl : It is the replacement of `kdl` package and all versions are available.

5. distance_field: It is available as part of the moveit_core package.The only issue is that our code seems to be using a feurte version of it, and there has been some API change.


*: Potential difficult issues.
