## Configuration

Virtual Device is a cross-platform software, which means it works on multiple operating systems such as Windows, Linux,...

There are two requirements to install Virtual Device:

**1. Python 3** (Python 3.7 has been tested)

**2. MQTT Client:** Use the following command

`pip install paho-mqtt`


While installing Python on Windows, notice to Add Python to the Windows Path.

 
***

Virtual device has two input files:  **device.json** and **platform.json**. After installing the requirements, you should set up parameters in these files. Here are the templates for them:

#### DEVICE JSON

This file includes specifications of a device. First, you should create a device in [Fanap Enterprise IoT Core Platform](http://doc.thingscloud.ir/v1.0.0.0/API/Introduction/1481/IOTPlatform) or using our [open-source IoT core platform] (https://github.com/FanapSoft/FANAP-IoT-Core-Platform). Now you have all the parameters needed in the device.json file. 

Example for device description:
```javascript
{
  "device_id": "ABCD",
  "enc_key": "123456", 
  "enc_enable": false,
  "description":"Optional description for device",
  "attributeTypes": [
    {"name":"f_bool", "type":"Boolean"},
    {"name":"f_num", "type":"Number"},
    {"name":"f_str", "type":"String"},
    {"name":"f_enum", "type":["enum1", "enum2"]}
  ]
}
```


#### PLATFORM JSON

This file identifies MQTT address. In other words, it shows virtual device target.(the platform address)

```javascript
{
  "mqtt" : {
    "host":"localhost",
    "port":1883,
    "user":"",
    "pass":""
  }
}
```


To find out more about Virtual Device functionalities, go to its directory and run the following command:

`python run_vdev.py -h`

![help command](http://s8.picofile.com/file/8345928234/_h_command_vdev.PNG)


