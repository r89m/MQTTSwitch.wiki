### MQTTLight

```c++
MQTTLight(PubSubClient& client, const char* command_topic, const char* state_topic, 
          MQTTSwitchOnStateChangeCallback callback);
```
This is a specific type of `MQTTSwitch` which provides all the methods of `MQTTSwitch` as well as some additional methods for controlling lights, such as the brightness or the specific colour. 

These additional features do not have to be used for the `MQTTLight` to work.

#### Methods


#####
```c++
void setBrightnessCallback(const char* brightness_command_topic, const char* brightness_state_topic, 
                           MQTTLightOnBrightnessChangeCallback brightness_change_callback);
```

Set the topic over which brightness control of a light will be published. Topics must be in the format `0-100`. Once a message has been seen and parsed, `brightness_change_callback` will be called. This must have the following prototype:

```c++
void brightness_callback(MQTTLight& light, uint8_t brightness){}
```

The callback is only called if there is a change in the brightness value sent.

Also set the topic over which any changes to brightness values will be published. Again, this will be in the format `0-100`.
***
#####
```c++
void setRGBCallback(const char* rgb_command_topic, const char* rgb_state_topic,
                    MQTTLightOnRGBChangeCallback rgb_change_callback);
```

Set the topic over which RGB control of a light will be published. Topics must be in the format `rrr,ggg,bbb`. Once a message has been seen and parsed, `rgb_change_callback` will be called. This must have the following prototype:

```c++
void rgb_callback(MQTTLight& light, uint8_t red, uint8_t green, uint8_t blue){}
```

The callback is only called if there is a change in the colour values sent.

Also set the topic over which any changes to RGB values will be published. Again, this will be in the format `rrr,ggg,bbb`.
***
#####
```c++
void setBrightness(uint8_t new_brightness);
```

Set the brightness from code. If `setBrightnessCallback` has been called previously, `brightness_state_topic` will be updated.
***
#####
```c++
void setRGB(uint8_t red, uint8_t green, uint8_t blue);
```

Set the RGB colour from code. If `setRGBCallback` has been called previously, `rgb_state_topic` will be updated.