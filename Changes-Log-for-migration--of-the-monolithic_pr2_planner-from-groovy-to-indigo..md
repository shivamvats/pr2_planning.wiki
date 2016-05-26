Welcome to the pr2_planning wiki!

This wiki is not only about the monolithic_pr2_planner but also documents the changes I made in its dependencies while migration.

I plan to do the migration in two steps:
1. Migrate from rosbuild (groovy) to catkin (groovy).
2. Migrate from catkin(groovy) to catkin(indigo).

I expect the step 1 to mostly involve boilerplate code, for which I am using [catkinize](https://github.com/ros-infrastructure/catkinize) package.

## 1. Rosbuild to Catkin (groovy)

Packages whose debian source are not available through apt-get:

1. leatherman : groovy(catkin) version available in aurone's [account](https://github.com/aurone/leatherman/tree/groovy). He also has the indigo version.
2. sbpl_geometry_utils: groovy(catkin) version available at sbpl's [account](https://github.com/sbpl/sbpl_geometry_utils). It doesn't seem to have an indigo version.

Dependencies available via apt-get:

1. geometric_shapes: All versions avaialble.

