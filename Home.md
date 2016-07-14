# jMap

jMap is an unoptimized mapping program for a Fetch robot, implemented in Unity.

## Week of 5/23/16 - 5/27/16
* Achieved [connection](http://i.imgur.com/QP3tyki.png) with Fetch robot through Cookie network

* Adapted Listener python code to write the latest odometry and laser scans to [text files](http://pastebin.com/VR4yx2K6)

* Processed odometry and laser data in Unity to render the current [view](http://i.imgur.com/9stxrQR.png) of the robot.

* Changed the transformations to reflect the fact that the laser is near the front of the robot, increasing accuracy of perception.

* Refactored listener code, reducing rendering latency from 3 seconds to about one third of a second.

* Added feature that destroys outlier laser readings before they can be baked into the final map.

* Added line renderers to remember unobstructed sight lines. Produced a 360 [scan](http://i.imgur.com/YXdonFO.png) of the lab.

* Created [git repository](https://github.com/jordomck/jMap)

* Began work on git [wiki](https://github.com/jordomck/jMap/wiki/Home/_edit)

## Week of 5/29 - 6/3

* Produced several different rendering modes for data points

* Designed algorithm to render walls as single lines instead of point clusters

* Created blurry but otherwise consistent maps of the lab

* Added robust synchronization system that ensures data is rendered with its appropriate odometry

## Week of 6/6 - 6/10

* Tripled framerate of renderer

* Removed several severe memory leaks from renderer, which can now be run for arbitrary amounts of time without severe framerate loss

* Reduced rendering latency to less than 1/6th of a second, faster than the scans come in.

* Officially diagnosed Fetch18 with issues related to poor odometry.

* Research into ICP algorithm papers

* Added capability to take two separate snapshots to be pointmatched using ICP

* Allowed manual rotation of snapshots using the arrow keys

* Implemented and tested a magnitude sum heuristic for matching two snapshots. As rotations become more similar, the number goes down.


## Week of 6/13 to 6/17

* Work on applying ICP to a realtime scanner

* Early point alignment in realtime

* Several days of work on reducing performance cost of walls

## Week of 6/20 to 6/24
 
* Changed the nearest-neighbor algorithm to make it much more efficient

* Added a measure to allow downsampling of ICP pairings

* Added a parameter limiting the maximum length that pairings can be created

* Created a loop that waits until ICP converges before returning


## Week of 6/27 to 7/1

* Configured ICP to work better in realtime

* Implemented a new point matching algorithm that favors denser areas of the map ![Here](http://i.imgur.com/oK4myAm.png)

* Implemented a new point matching algorithm that favors closer scans 

* Extensive testing of parameter space to find the most effective ICP ![Here](http://i.imgur.com/eCW17Ta.png)

* Example scan of what this looked like: ![Here](http://i.imgur.com/gBF5t0R.png)


## Week of 7/5 to 7/8

* Literature review of loop closure papers by Ed Olson

* Found a serious bug with ICP that was causing its odometry corrections to get overwritten

* Implemented improved ICP slam that moves the robot in the xy plane according to scans

## Week of 7/11 to 7/15

* Implemented a new SLAM algorithm for the rotation of the robot

* Set up mesh radio

* Attempted several different methods of aligning the robot

* Resolved a major bug that caused some scans to come in with just a few points, which reduced the number of malformed scans

* Testing and parameter space search for most efficient performance

* Wide-ranging refactor of code for performance improvements

* Produced ICP SLAM scans of the outer hallways with the mesh radio. ![Scan 1](http://i.imgur.com/bcgd4QQ.png)
![scan 2](http://i.imgur.com/v9RN0rh.png)
