## Subscribe Mode
In subscribe mode, VDev listens to messages from the platform.

`python run_vdev.py -d device.json -p platform.json`

```console
2018-10-01 19:10:00,923:vdev:INFO:Connect to localhost:1883
2018-10-01 19:10:00,923:vdev:INFO:Subscribe to XXXX/p2d
2018-10-01 19:10:26,641:vdev:INFO:Write "f_num"->"456"
2018-10-01 19:10:26,641:vdev:DEBUG:Send message to platform msg={"DATA": [{"f_num": 456}]}
...
...
```

You can send data to the virtual device via [Fanap Enterprise IoT Core Platform] (http://doc.thingscloud.ir/v1.0.0.0/API/Introduction/1481/IOTPlatform) and the device twin will be updated as soon as the data is received by the virtual device.
![Example GUI](http://s8.picofile.com/file/8348361542/ReceiveDataFromPlatform.PNG)