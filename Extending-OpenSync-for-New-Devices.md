Extending OpenSync for new devices can be done using the following modifications in devices SDKs and adding them to OpenSync:

The example below shows how to extend OpenSync for g.tec Unicorn EEG device using its C++ SDK.
1. Import the LSL library inside the device SDK.
2. Define a stream with the number of stream channels (in this example there are 17 channels: 8 electrode channels + 6 channels for data validation and battery level + 3 channels for device gyroscope)
3. Define an array or a structure including an array to store streams.
4. Store the data streams in the array.
5. Push the stored array to LSL.
6. Save and build the modified SDK.
7. Add a function in OpenSync to run the modified SDK (here in "sensors" module).
![](https://github.com/moeinrazavi/OpenSync/blob/master/pics/protocol_1%2C2%2C3.png)
![](https://github.com/moeinrazavi/OpenSync/blob/master/pics/protocol_4%2C5.png)
![](https://github.com/moeinrazavi/OpenSync/blob/master/pics/protocol_7.png)