### record_data(save_path)
Starts saving the data.

#### Parameters:

> save_path: str, name of the file where the output and markers will be saved.

#### Examples

`OpenSync.record_data("test.xdf")`



### stop_record()
Stops saving the data.

#### Parameters:


#### Examples

`OpenSync.stop_record()`

# Sensor module (sensors.py)

## EEG:

### OpenBCI_Cyton(self,port="COM3", daisy=False):

Initializes the OpenBCI recording. [see OpenBCI](https://docs.openbci.com/)

#### Parameters:

> port: str, name of communication port, default COM3

> daisy: boolean, True if using [Daisy](https://shop.openbci.com/products/cyton-daisy-biosensing-boards-16-channel?variant=38959256526) with Cyton (i.e., 16-channel version of the OpenBCI), default _False_.

#### Examples
`EEG = OpenSync.sensors.EEG()`

`EEG.OpenBCI_Cyton(port="COM3", daisy=False)`

### Unicorn(self):

Initializes the Unicorn EEG recording. [see unicorn](https://www.unicorn-bi.com/)

#### Examples
`EEG = OpenSync.sensors.EEG()`

`EEG.Unicorn()`

### LiveAmp(self, n_channels, sfreq):

Initializes the LiveAmp recording. [see LiveAmp](https://brainvision.com/products/liveamp-8-16-32/)

#### Parameters:

> n_channels: integer, number of channels to use with LiveAmp (16 / 32 / 64)

> sfreq: integer, the frequency at which to be recorded.

#### Examples
`EEG = OpenSync.sensors.EEG()`

`EEG.LiveAmp(n_channels = 16, sfreq = 60)`

### Muse(self):

Initializes the Muse recording. [see Muse](https://choosemuse.com/)

#### Examples

`EEG = OpenSync.sensors.EEG()`

`EEG.Muse()`

### Mindwave(self):

Initializes the Mindwave recording. [see Neurosky MindWave](https://store.neurosky.com/pages/mindwave)

#### Examples
`EEG = OpenSync.sensors.EEG()`

`EEG.Mindwave()`

## BodyMotion:

### KinectBodyBasics(self):

Initializes Kinect body motion recording: [see Kinect for Windows](https://docs.microsoft.com/en-us/previous-versions/windows/kinect/dn799271(v=ieb.10))

#### Examples

`Body_Motion = OpenSync.sensors.BodyMotion()`

`Body_Motion.KinectBodyBasics()`

## EyeTracking:

### Gazepoint(self, biometrics=False):

Initializes Gazepoint EyeTracking and biometric data recording.[see Gazepoint](https://www.gazept.com/)



#### Parameters:

> biometrics: boolean, default _False_. If set to _True_, biometrics data (galvanic skin response, heartbeat, and dial) will also be recorded.`

#### Examples

`Eye_Tracking = OpenSync.sensors.EyeTracking()`

`Eye_Tracking.Gazepoint(biometrics=False)`

# Marker module (markers.py, use lsl stream_marker function)

### stream_marker(self, _marker):

Initializes markers.

#### Parameters:

> marker: str or int, marker name.

#### Examples

`marker_obj = OpenSync.markers.marker('Task')`

`marker_obj.stream_marker('Flanker_task_begin')`

# I/O module (i_o.py)

## Keyboard (Name):
Initializes keyboard response.

#### Parameters

Name: name of the keyboard object

#### Examples

`keyboard = OpenSync.i_o.Keyboard(Name = 'key_resp_flanker')`

### stream_keypress(self, keyboard_obj):

Streams keyboard response.

#### Parameters


> keyboard_obj: str, name of the PsychoPy keyboard object.

#### Examples

`keyboard.stream_keypress(key_resp_flanker)`


## Mouse(Name, clickable_object = True, position = True, click_type = True):

Initializes the mouse object.

#### Parameters

> name: name of the mouse object

> clickable_object: boolean, default True. Sets whether to stream clickable objects (e.g., shapes on screen)

> position: boolean, default True. Sets whether to stream mouse cursor position indexes (in XY plane).

> click_type: boolean, default True. Sets whether to stream which mouse button was pressed (left, right, or middle).

#### Examples

`mouse = OpenSync.i_o.Mouse(Name = 'mouse_flanker', clickable_object=True, position=True, click_type=True)`


### stream_pos(self, mouse_obj):

Streams the XY coordinates of the mouse cursor. 

#### Parameters

> mouse_obj: psychopy Mouse object

#### Examples

`mouse.stream_pos(sst_mouse)`

### stream_click (self, mouse_obj):

Streams the name of the clicked object.


#### Parameters

> mouse_obj: psychopy Mouse object

#### Examples

`mouse.stream_click(sst_mouse)`

### stream_clicktype(self, mouse_obj):

Streams the clicked button (left, middle, right).

#### Parameters

> mouse_obj: psychopy Mouse  object


#### Examples

`mouse.stream_clicktype(sst_mouse)`

## Gamepad (name):

Initializes the gamepad object.

#### Parameters

> name: str, name of the mouse object

#### Examples

`gamepad1 = OpenSync.i_o.Gamepad('gonogo_gamepad')`

### stream_buttonpress(self, gamepad_obj):

Streams the pressed gamepad button 

#### Parameters

> gamepad_obj: Gamepad PsychoPy object


#### Examples

`gamepad1.stream_buttonpress(gamepad_resp)`

## Joystick (name, keypress = True, pos = True):
  
Initializes the joystick object

#### Parameters

> keypress: boolean, default _True_. Determines whether to stream button presses on the joystick

> pos: boolean, default _True_. Determines whether to stream the position of the joystick-controlled cursor.

#### Examples
`joystick = OpenSync.i_o.Joystick('joystick_resp', keypress=True, pos=True)`

### stream_keypress(self, joystick_obj):

Streams the button pressed on the joystick

#### Parameters

> joystick_obj: joystick object

#### Examples

`joystick.stream_keypress(joystick_ddt)`

### stream_pos(self, joystick_obj):

Streams the XY coordinates of the joystick-controlled cursor. 

#### Parameters

> joystick_obj: joystick object


#### Examples

`joystick.stream_keypress(joystick_ddt)`