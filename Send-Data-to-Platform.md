There are two ways to transfer data to the platform: via **command line** or **GUI**

## Command line

  **1. Single data transfer**

`python run_vdev.py NAME=VALUE NAME2=VALUE2`

You can send multiple pairs of NAME/VALUE in a single command. Use NAME=VALUE for updating field NAME with VALUE in the platform.

consider the following format for each data type:

- **String** `NAME=\"asdf\"` (Use \\" to prevent terminal replacement)
- **Enum** Same as string
- **Number** Use ordinary number values
- **Boolean** Use `true` or `false`

Example:

`python run_vdev.py string_field=\"value1\" number_field=-23.24 boolean_field=false enum_field=\"VALUE\"`

  **2. Periodic data transfer**

For sending periodic data `-txmodule` can be used. In this mode a python script is provided for generating periodic data.

    python run_vdev.py -txmodule test_scenario.py

```python
# test_scenario.py
import random

# Send incremental numeric value every 200 milliseconds
def gen_NAME2(dev_type_dic, user_data={}):
    cnt = 0
    while True:
        yield ({"f_num":cnt},  0.2)
        cnt += 1

# Toggle boolean field. Time interval is normal distribution (mean=2 deviation=1)
def gen_NAME1(dev_type_dic, user_data={}):
    while True:
        yield ({"f_bool":True},  random.normalvariate(2,1))
        yield ({"f_bool":False}, random.normalvariate(2,1))
        

# Randomly select enum value and send every 1.2 sec
def gen_NAME3(dev_type_dic, user_data={}):
    for i in range(10):
        yield ({"f_enum":random.choice(['enum1','enum2'])}, 1.2)
```

- Name of each stream starts with `gen_`
- Each stream function should use `yield` for data return
- Return should be tuple `(data_dict, delay_time_sec)`


## GUI 

Graphical User Interface(GUI) allows users to send data to the platform via graphical interface. This mode is enabled with `-gui` switch.

`python run_vdev.py -gui -d device.json -p platform.json`

![GUI-Mode](http://s8.picofile.com/file/8345930492/gui_mode.PNG)

As shown below, You can send a single attribute or all attributes together to the platform. 

![Sending data in gui mode](http://s8.picofile.com/file/8345931184/send_gui.PNG)


