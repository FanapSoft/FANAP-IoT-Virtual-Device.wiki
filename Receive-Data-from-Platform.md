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

For sending data to the platform, GUI mode can be used. Gui is enabled with `-gui` switch.

`python run_vdev.py -gui -d device.json -p platform.json`

![Example GUI](http://s8.picofile.com/file/8348361542/ReceiveDataFromPlatform.PNG)