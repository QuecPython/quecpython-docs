# TiktokRTC - Volcengine Real-Time Conversational AI

Volcengine real-time conversational AI. In real-time audio and video scenarios, if you want to start an agent to provide voice chat services, you can implement it by calling this class.

> Supported module models: EC600M series, EC800M series, EG810M series.

## Constructor

### `TiktokRTC`

```python
class TiktokRTC(time, callback=None)
```

Initializes TiktokRTC and returns a Tiktok Volcengine LLM conversation object.

**Parameter**
- `time` - Timeout for automatically leaving the room when there is no conversation in the room.
- `callback` - Callback function, used to notify the change of the LLM connection status.

**Description of callback parameters:**

Tuple type, in the format (event, msg)

- `event` - Integer value.
    - `1` - The LLM is started.
    - `2` - The LLM is stopped.
    - `3` - TTS content, the text of the voice content to be played.
    - `4` - ASR content, returns the currently recognized text.
    - `5` - Exception event, returns the exception information.
- `msg` - Message content.


**Example**

```python
import TiktokRTC

tiktok = TiktokRTC(3000000)
```

## Methods

### `TiktokRTC.active([is_active])`

```python
tiktok.active()
```

Configures/queries the activation status of the LLM connection.

If a parameter is passed, the Volcengine LLM connection status is configured: pass True/False to enable/disable the Volcengine LLM.  
If no parameter is passed, the Volcengine LLM connection status is queried, and the return value True/False indicates that the Volcengine LLM is enabled/disabled.

**Optional parameter**

- `is_active` - Bool type. True means to start the Volcengine LLM, and False means to stop it. Returns 0 on success, and other values on failure.


### `TiktokRTC.config`

```python
TiktokRTC.config('param')
TiktokRTC.config(param=value)
```

Queries/configures Volcengine LLM parameters.

When only the parameter name is passed, the interface queries the parameter, and only one value can be queried at a time.
When values are assigned, the interface sets the parameters and returns True/False to indicate success/failure. Multiple values can be set at the same time.

**Optional parameter**

|  Parameter   | Type  | Description |
| ---- | ---- |---------- |
| `StartVoiceChat`    | `str` | URL for starting the agent |
| `UpdateVoiceChat`| `str` | URL for updating the agent |
| `StopVoiceChat`  | `str` | URL for stopping the agent |
| `BotId`  | `str` | Agent ID |
| `VoiceId` | `str` | Voice ID. Currently only system voices are supported.|
| `volume` | `int` | Volume, 0-11, default 5. |

**Example**  
Query configuration:
```python
# Query the volume
TiktokRTC.config('volume')
```
Set configuration:
```python
# Set the volume
TiktokRTC.config(volume=6)
```

### `TiktokRTC.interrupt()`

```python
tiktok.interrupt()
```

Interrupts the agent, that is, interrupts the agent while it is speaking.
