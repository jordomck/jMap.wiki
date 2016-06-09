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
