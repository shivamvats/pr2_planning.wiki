Welcome to the pr2_planning wiki!

This wiki is not only about the monolithic_pr2_planner but also documents the changes I made in its dependencies while migration.

I plan to do the migration in two steps:

1. Migrate from rosbuild (groovy) to catkin (groovy).

2. Migrate from catkin(groovy) to catkin(indigo).

I expect the step 1 to mostly involve boilerplate code, for which I am using [catkinize](https://github.com/ros-infrastructure/catkinize) package.

#### Note

1. Packages with minimal dependencies: leatherman, sbpl_geometry_utils, ikfast_pr2 (on orocos_kdl)

## 1. Rosbuild to Catkin (groovy)

#### Packages whose debian source are not available through apt-get:
deb http://us.archive.ubuntu.com/ubuntu vivid main universe
1. leatherman : groovy(catkin) version available in aurone's [account](https://github.com/aurone/leatherman/tree/groovy). He also has the indigo version.

2. sbpl_geometry_utils: groovy(catkin) version available at sbpl's [account](https://github.com/sbpl/sbpl_geometry_utils). It doesn't seem to have an indigo version. For `pr2_collision_checker`, I am using an older version of the master in `groovy_catkin`. I have basically removed a few commits that introduced API changes in sbpl_collision_checker`.

3. sbpl_manipulation_components: Only groovy(rosbuild) version available at [bcohen](https://github.com/bcohen/sbpl_manipulation/tree/groovy). It requires the library `distance_field` available as a package of the metapackage `moveit_core`. The [groovy_catkin branch](https://github.com/shivamvats/sbpl_manipulation/tree/groovy_catkin) works with `ros-groovy-moveit-core`. It is basically the catkinized version of the groovy branch.

4. pr2_arm_kinematics/pr2_kinematics: Depends on `arm_navigation` metapackage whose packages are now part of `Moveit`, including `kinematics_base`, `kinematics_msgs`, etc. Hence, I am using the [hydro version](https://github.com/shivamvats/pr2_kinematics/tree/hydro-devel), which has migrated to `Moveit`. Its hydro version also works for indigo. 

5. pviz: [pviz](https://github.com/shivamvats/pviz/tree/groovy_catkin) works on groovy_catkin.

6. pr2_collision_checker: Catkinized version [here](https://github.com/shivamvats/pr2_collision_checker/tree/groovy_catkin). Depends on `pr2_arm_navigation`. Doesn't have an indigo version. It doesn't work with hyrdo version of pr2_kinematics. **Should I migrate `pr2_collision_checker`'s API to hydro of `pr2_kinematics` or should I migrate groovy branch of `pr2_kinematics`  to `Moveit` from `navigation`?** 
**I migrated `pr2_collision_checker` to hydro of `pr2_kinematics`.

7. bfs3d: Part of `sbpl_manipulation`.

8. navigation/costmap_2d: Part of the `navigation` stack. All versions available including `catkinized` version of groovy in the git repo. groovy(catkin) is available [here](https://github.com/shivamvats/navigation/tree/groovy_catkin) as a reduced navigation metapackage. This is proving to be a pain in the indigo version. There has been an API change from groovy to hydro! **What to do? Try to make code work with groovy version or port code to indigo version of navigation?**


#### Dependencies available via apt-get:
1. geometric_shapes: All versions avaialble.

2. pr2_arm_kinematics: All versions available as part of pr2_kinematics stack/metapackage. However there is no groovy(catkin) version.

3. arm_navigation_msgs * : Package has been deprecated and is available as part of the [arm_navigation](http://wiki.ros.org/arm_navigation?distro=groovy) stack. Its replacement is the [Moveit](http://moveit.ros.org/) package. [Following](https://github.com/aurone/leatherman/commit/d3f35134b1878bd821f4073f16b61ea27814670c) is an example of porting to Moveit.
There has been a change in API in the moveit_msgs port of arm_navigation msgs, at least in `OrientedBoundedBox.h`. Better to use [arm_navigation_msgs](https://github.com/shivamvats/arm_navigation_msgs) and upgrade to [moveit_msgs](https://github.com/ros-planning/moveit_msgs) if need be.

4. orocos_kdl : It is the replacement of `kdl` package and all versions are available.

5. distance_field: It is available as part of the moveit_core package. The groovy version works.

6. kinematics_msgs: It is available as part of `moveit_msgs`. **Should I migrate to moveit or use a catkinized version?**

7. ompl: ros-groovy-ompl does not work with the code. Install a highter version via apt-get. **I had to comment out the 2nd argument used while constructing `PathLengthOptimization` function as ompl has only one argument version. Find out the use of the 2nd one**

8. octomap_mapping: Required at runtime. All versions available.

9. pcl_conversions: Being used in indigo instead of pcl/conversions.h.

*: Potential difficult issues.
