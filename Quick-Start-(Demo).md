## Quick Start: Psychopy + Gazepoint (eye movement) + Gazepoint (biometrics) + OpenBCI (EEG) + Mouse movement demo
[Demo can be found here.](https://github.com/moeinrazavi/OpenSync/tree/master/Demo/PsychoPy)

Here we will show a simple arrow flanker task using Psychopy and integrate eye movement, heart rate, GSR (galvanic skin response), EEG, and mouse movement measures. For eye movement, GSR, and heart rate, we use Gazepoint (https://www.gazept.com/) and for EEG, we use OpenBCI (https://openbci.com/). This flanker task has only 4 trials (<<<<<, >>>>>, <<><<, >><>>).

To use Gazepoint Eye tracker and Gazepoint Biometrics (GSR, heart rate), Gazepoint Control should be installed [(Gazepoint Control)](https://www.gazept.com/downloads/) (https://www.gazept.com/downloads/). Download the software and check first if your Gazepoint Eye tracker and Gazepoint Biometrics are working properly.

Similarly, to use OpenBCI EEG, download [OpenBCIGUI](https://openbci.com/downloads)  first and check if your OpenBCI EEG system is working before starting this demo.

### Psychopy Arrow Flanker Task (download from "5. Demo")
Below is a screenshot of a simple arrow flanker task. This task has only 4 trials (one loop). The experiment has four segments: initialization, instructions, trial loop[fixation, stimulus], and finish experiment. Gazepoint Eye Tracker needs calibration. As you start the experiment, OpenSync automatically opens Gazepoint Control and allows calibration.

![](https://github.tamu.edu/CognitionLab/OpenSync/blob/master/pics/psychopy_initialize.png)

In the initialization routine, we initialize OpenSync objects: OpenSync.i_o.Mouse(), OpenSync.markers.marker(), OpenSync.sensors.EEG(), OpenSync.sensors.EyeTracking(). For EEG, we also specify the device we use. Here we select OpenBCI_Cytron(). For Gazepoint Biometrics, select biometrics = True; Eye_Tracking.Gazepoint(biometrics=True). From here on, all data are recorded and saved in OpenSync.record_data("OpenSyncTest.xdf"). 
![](https://github.tamu.edu/CognitionLab/OpenSync/blob/master/pics/psychopy_initialize2.png)

At the very end of the experiment, we stop recording. Don't forget to include OpenSync.stop_record(). If not, OpenSync keeps recording sensor data.

![](https://github.tamu.edu/CognitionLab/OpenSync/blob/master/pics/psychopy_initialize3.png)

stimulus_object.stream_marker(condition) is to record stimulus information (condition) specified in the stimulus file (Stimulus\trials.xlsx).

![](https://github.tamu.edu/CognitionLab/OpenSync/blob/master/pics/psychopy_initialize4.png)
