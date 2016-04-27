### MQTTSwitch

```c++
MQTTSwitch(PubSubClient& client, const char* command_topic, const char* state_topic,
           MQTTSwitchOnStateChangeCallback callback);
```
A generic switch which calls a callback function whenever the switch state is changed. The callback receives a pointer the related MQTTSwitch instance as well as the new state. 
From this information it is possible for you to determine what to do next.

The callback must have the following prototype:
```c++
void callback(MQTTSwitch& mqttSwitch, bool new_state){}
```

### MQTTSimpleSwitch

```c++
MQTTSimpleSwitch(PubSubClient& client, const char* command_topic, const char* state_topic, uint8_t pin);
```
or
```c++
MQTTSimpleSwitch(PubSubClient& client, const char* command_topic, const char* state_topic, uint8_t pin, bool invert_logic);
```
This is a specific type of `MQTTSwitch` which directly support toggling the given digital output pin. For many projects, this is the easiest type to use.


#### Methods

#####
```c++
void init(bool initial_state = false)
```
Initialises the switch's state (OUTPUT and HIGH / LOW). It must be called in `setup()`;

***

#####
```c++
void turnOn()
```
Turn the switch on. This calls the callback with `new_state` set to `true`. It then updates the `state_topic` with the correct payload (default=ON)

***

#####
```c++
void turnOff()
```
Turn the switch off. This calls the callback with `new_state` set to `false`. It then updates the `state_topic` with the correct payload (default=OFF)

***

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

***

#####
```c++
bool is(MQTTSwitch& compareSwitch)
```
Used to detect if two variables relate to the same instance of `MQTTSwitch`. Especially useful in the callback to determine where the call came from. This allows one callback function to handle several `MQTTSwitch`s.

***

#####
```c++
void setStatePayload(const char* payloadOn, const char* payloadOff)
```
Sets the payloads that will be used to control the switch via the `command_topic`. Also sets the values that will be published to `state_topic` when the switch changes state.

***

#####
```c++
void setRetained(bool retained)
```
Sets whether the MQTT message should be retained. Default is `true`.

***

#####
```c++
void resubscribe()
```
Resubscribes the switch with the `PubSubClient`, informing it to alert the switch any time the `command_topic` is published to. This needs to be called each time the `PubSubClient` reconnects.

***

#####
```c++
void handleMQTTCallback(char* topic, byte* payload, unsigned int length)
```
Needs to be called within the `PubSubClient` handleMQTTCallback handler. This passes the received message onto the instance of `MQTTSwitch` and allows it to respond to the payload. No need to filter this, as it is all done automatically.

***

#####
```c++
void onStateChange(MQTTSwitchOnStateChangeCallback callback)
```
Specifies the callback function to be used when a suitable payload is received on the `command_topic`. Is unlikely to be used that often - any logic probably belongs in the handler itself.

