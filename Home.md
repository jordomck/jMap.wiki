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
