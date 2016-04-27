### MQTTSwitch

```c++
MQTTSwitch(PubSubClient& client, const char* command_topic, const char* state_topic, MQTTSwitchOnStateChangeCallback callback);
```
A generic switch which calls a callback function whenever the switch state is changed. The callback receives a pointer the related MQTTSwitch instance as well as the new state. 
From this information it is possible for you to determine what to do next.

The callback must have the following prototype:
```c++
void callback(MQTTSwitch& mqttSwitch, bool new_state){}
```
#### Methods

#####
```c++
void init(bool initial_state = false)
```
Initialises the switch's state (OUTPUT and HIGH / LOW). It must be called in `setup()`;

#####
```c++
void turnOn()
```
Turn the switch on. This calls the callback with `new_state` set to `true`. It then updates the `state_topic` with the correct payload (default=ON)

#####
```c++
void turnOff()
```
Turn the switch off. This calls the callback with `new_state` set to `false`. It then updates the `state_topic` with the correct payload (default=OFF)

#####
```c++
void toggle()
```
Toggle the state of the switch, calling the callback with the correct `new_state` and then updating the `state_topic`.

#####
```c++
bool isOn()
```
Returns whether or not the switch is currently on.

#####
```c++
bool is(MQTTSwitch& compareSwitch)
```
Used to detect if two variables relate to the same instance of `MQTTSwitch`. Especially useful in the callback to determine where the call came from. This allows one callback function to handle several `MQTTSwitch`s.

#####
```c++
void setStatePayload(const char* payloadOn, const char* payloadOff)
```
Sets the payloads that will be used to control the switch via the `command_topic`. Also sets the values that will be published to `state_topic` when the switch changes state.

#####
```c++
void setRetained(bool retained)
```
Sets whether the MQTT message should be retained. Default is `true`.

#####
```c++
void resubscribe()
```
Resubscribes the switch with the `PubSubClient`, informing it to alert the switch any time the `command_topic` is published to. This needs to be called each time the `PubSubClient` reconnects.

#####
```c++
void handleMQTTCallback(char* topic, byte* payload, unsigned int length)
```
Needs to be called within the `PubSubClient` handleMQTTCallback handler. This passes the received message onto the instance of `MQTTSwitch` and allows it to respond to the payload. No need to filter this, as it is all done automatically.

#####
```c++
void onStateChange(MQTTSwitchOnStateChangeCallback callback)
```
Specifies the callback function to be used when a suitable payload is received on the `command_topic`. Is unlikely to be used that often - any logic probably belongs in the handler itself.

### MQTTSimpleSwitch

```c++
MQTTSimpleSwitch(PubSubClient& client, const char* command_topic, const char* state_topic, uint8_t pin);
```
or
```c++
MQTTSimpleSwitch(PubSubClient& client, const char* command_topic, const char* state_topic, uint8_t pin, bool invert_logic);
```
This is a specific type of `MQTTSwitch` which directly support toggling the given digital output pin. For many projects, this is the easiest type to use.


### MQTTLight

```c++
MQTTLight(PubSubClient& client, const char* command_topic, const char* state_topic, MQTTSwitchOnStateChangeCallback callback);
```
This is a specific type of `MQTTSwitch` which provides additional methods for controlling lights, such as the brightness or the specific colour. 

These additional features do not have to be used for the `MQTTLight` to work.

#####
```c++
void setBrightnessCallback(const char* brightness_command_topic, const char* brightness_state_topic, MQTTLightOnBrightnessChangeCallback brightness_change_callback);
```

Set the topic over which brightness control of a light will be published. Topics must be in the format `0-100`. Once a message has been seen and parsed, `brightness_change_callback` will be called. This must have the following prototype:

```c++
void brightness_callback(MQTTLight& light, uint8_t brightness){}
```

The callback is only called if there is a change in the brightness value sent.

Also set the topic over which any changes to brightness values will be published. Again, this will be in the format `0-100`.

#####
```c++
void setRGBCallback(const char* rgb_command_topic, const char* rgb_state_topic, MQTTLightOnRGBChangeCallback rgb_change_callback);
```

Set the topic over which RGB control of a light will be published. Topics must be in the format `rrr,ggg,bbb`. Once a message has been seen and parsed, `rgb_change_callback` will be called. This must have the following prototype:

```c++
void rgb_callback(MQTTLight& light, uint8_t red, uint8_t green, uint8_t blue){}
```

The callback is only called if there is a change in the colour values sent.

Also set the topic over which any changes to RGB values will be published. Again, this will be in the format `rrr,ggg,bbb`.


#####
```c++
void setBrightness(uint8_t new_brightness);
```

Set the brightness from code. If `setBrightnessCallback` has been called previously, `brightness_state_topic` will be updated.

#####
```c++
void setRGB(uint8_t red, uint8_t green, uint8_t blue);
```

Set the RGB colour from code. If `setRGBCallback` has been called previously, `rgb_state_topic` will be updated.