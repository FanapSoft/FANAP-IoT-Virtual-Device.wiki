Virtual device has two input files:  **device.json** and **platform.json**. These two files are a template and You have to set your parameters there.
### DEVICE JSON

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

- `device_id` can be replaced by `-D` argument from command line
- `enc_key` can be replaced by `-k` argument from command line
- Encryption key `enc_key` should be 8 byte string


###PLATFORM JSON

This file identifies MQTT address and in other words, shows the platform to us. It shows where is the device target.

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

