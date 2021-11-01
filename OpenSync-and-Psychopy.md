# Using OpenSync within Psychopy

## Initializing OpenSync

1.  In the code component, *before experiment* tab,

`import OpenSync`

2.  To initialize OpenSync with GazePoint,

`eyetracking = OpenSync.sensors.eyetracking()`
`eyetracking.Gazepoint(biometrics = False)`

3.  If you want to record the biometrics information, change False to
    True; If you want biometrics information only, do not attach the eye
    tracker.

4.  To initialize markers, on the same tab:

`Task_marker = OpenSync.markers.marker(‘Task_marker’)`

‘Task_marker’ provides the name under which the information will be  stored in the resulting .xdf file.

5.  To begin saving data:

`OpenSync.record_data(“data.xdf”)`

6.  When during the experiment you want to stream a marker:

`Task_marker.stream_marker(“Task_begun”)`

Other functions:

![](https://github.tamu.edu/CognitionLab/OpenSync/blob/master/pics/opensync_and_psychopy1.png)