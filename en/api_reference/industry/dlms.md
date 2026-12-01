# Python DLMS

This library is developed based on the open-source C-DLMS library and supports both Client and Server modes.

The module models that support DLMS are as follows:

| Series   | Model                                                        |
| :----- | :----------------------------------------------------------- |
| EC200U | EC200UCN_AA_DLMS |

> 💡 **Tips**
> - This library supports Client/Server mode and is suitable for IoT devices such as smart meters.
> - For commercial applications, please follow the business process.
 
## DLMS `COSEM` Objects

### Common Attributes and Methods of `COSEM` Objects
#### `Event hooks`
Each object in the dlms module is an instance of a certain subclass, and the following functions are added to each object:
Six attributes (CosemObject, the base class)
`on_before_read`, `on_after_read`, `on_before_write`, `on_after_write`, `on_before_action`, `on_after_action`, each of which can be set to a callback function.

```python
import dlms
# Take the clock object + on_before_read as an example
#on_after_read, on_before_write, on_after_write, on_before_action, on_after_action work in a similar way
clock = dlms.Clock("0.0.1.0.0.255")

def on_before_read_clock(self, event):
    if event.index == 2:  # attr 2 = time
        print("[DLMS] Client is reading clock.time")
        # Return True or None → allow reading (the C layer has already refreshed the time from the RTC)
        return True
        
    elif event.index == 3:  # attr 3 = time_zone
        print("[DLMS] Client is reading clock.time_zone")
        return True
    
    return True  # Allowed by default

# The handler is triggered only in client/server communication after being bound
clock.on_before_read = on_before_read_clock
```

#### `Per-instance access control`
`access_dict` accepts an access dictionary in the same format as the `access` constructor parameter, and it overrides the class-level default of that specific object instance.

Each object has a default access dictionary, which is set by the set_default_access function.
```python
import dlms
# Take the Clock object as an example. Since every object can have the access_dict attribute set, a different access dictionary can be set for each object
# Class level: all Clock instances are read-only for clients by default
dlms.set_default_access(dlms.Clock, {
    2: (dlms.AccessMode.READ, dlms.Authentication.NONE),   # time is read-only
    3: (dlms.AccessMode.READ, dlms.Authentication.NONE),   # time_zone is read-only
})

# Two Clock objects
clk_a = dlms.Clock("0.0.1.0.0.255")  # Read-only access for clients is allowed
clk_b = dlms.Clock("0.0.2.0.0.255")  # Read-only access for clients is allowed

# But clk_b needs to allow HLS clients to synchronize time → instance-level override
clk_b.access_dict = {
    2: (dlms.AccessMode.READ_WRITE, dlms.Authentication.HIGH),  # time is writable
}
```
#### `obj.idx(name)+obj.attr_name(index)`
Both methods are available for every object
```python
import dlms
#Take the Clock object with obj.idx and obj.attr_name as an example. Every object can be handled in the same way
# 1. Create a Clock object
clock = dlms.Clock("0.0.1.0.0.255", time_zone=8, deviation=0)
print("=== COSEM Objects ===")
print(clock)
print()
# 2. idx(name) — Python name → DLMS number
print("clock.idx('time')        = {}".format(clock.idx('time')))         # 2
print("clock.idx('time_zone')   = {}".format(clock.idx('time_zone')))    # 3
print("clock.idx('status')      = {}".format(clock.idx('status')))       # 4
print("clock.idx('begin')       = {}".format(clock.idx('begin')))        # 5
print("clock.idx('end')         = {}".format(clock.idx('end')))          # 6
print("clock.idx('deviation')   = {}".format(clock.idx('deviation')))    # 7
print("clock.idx('enabled')     = {}".format(clock.idx('enabled')))      # 8
print("clock.idx('base')        = {}".format(clock.idx('base')))         # 9
# Verify: a non-existent name throws an exception
print()
try:
    clock.idx('foobar')
except Exception as e:
    print("clock.idx('foobar') throw exception: {}".format(type(e).__name__, e))

# 3. attr_name(index) — DLMS number → Python name
print()
print("=== clock.attr_name() — DLMS Number → Python attr ===")
for i in range(2, 10):
    print("clock.attr_name({}) = '{}'".format(i, clock.attr_name(i)))

# 4. attrs() — persistent attribute list (VOLATILE attributes are skipped)
print()
print("=== clock.attrs() — Persistent attribute list ===")
attrs_list = clock.attrs()
print("backup {} attributes:".format(len(attrs_list)))
for index, name in attrs_list:
    print("clock.attr_name({}) = '{}'".format(index, name))

print()
print("note: (2, 'time') had been skipped, because it's DLMS_ATTR_VOLATILE")

# 5. Real usage: use idx() together with client.read()
print()
print("=== real situation ===")
print("example client.read(clock, 2):")
print("  client.read(clock, clock.idx('time'))")
print("  client.read(clock, clock.idx('time_zone'))")
print("This way, the code becomes more readable and there is no need to remember the Blue Book numbers.")
```

`obj.idx(name)+obj.attr_name(index) in real use`

Using these methods in event handlers and client code avoids hard-coded magic numbers, so there is no need to consult the Blue Book for decoding. For example, clock.idx('time') returns 2, so client.read(clock, clock.idx('time')) is equivalent to client.read(clock, 2) but is self-documenting. obj.attrs() returns a list of all complex attributes as (attr_index, attr_name) tuples, which are saved by BinarySerializer. Transient attributes (such as Clock.time and ProfileGeneric.buffer) are not included. This list is especially useful when building a custom serializer.
```python
import dlms #This example is incomplete and is only for illustration
# × Without idx(): you must remember the Blue Book number of every attribute
client.read(clock, 2)       # What is 2? time? time_zone?
client.write(clock, 7, 60)  # What is 7? deviation? enabled?

# √ With idx(): use the Python attribute name, which is self-documenting
client.read(clock, clock.idx('time'))
client.write(clock, clock.idx('deviation'), 60)
```
---
### `Data`
The most general data container in DLMS. It can store **any type** (integers, strings, bytes, booleans, null values, and even references to attributes of other objects). Its **COSEM ID=1**.

`Blue Book attributes`

| No. | Name | Type | Description |
|------|------|------|------|
| 1 | `logical_name` | octet-string(6) | OBIS code, read-only |
| 2 | `value` | CHOICE (any type) | The actual data stored |

`Constructor`

```python
Data(logical_name: str, nocopy: bool = False, access: dict = None)
```
| Parameter | Type | Default | Description |
|------|------|--------|------|
| `logical_name` | `str` | Required | OBIS code string, such as `"1.0.1.8.0.255"` |
| `nocopy` | `bool` | `False` | If `True`, `value` can be set to an `(obj, attr_index)` tuple to reference another attribute |
| `access` | `dict` | `None` | Instance-level permissions, in the format `{attr_index: (AccessMode, Authentication)}` |


`Supported value types`

```python
import dlms
#Initialize the Data object
data = dlms.Data("1.0.1.8.0.255",nocopy=False,access={2: (dlms.AccessMode.READ_WRITE, dlms.Authentication.HIGH)})
#The Data object has the logical_name and value attributes
print(data.logical_name)  #Outputs "1.0.1.8.0.255"
print(data.value)         #Outputs None

#Another way to output the attributes of the Data object
print(data)  # <Data ln='1.0.1.8.0.255', value=None>

#Set the value attribute of the Data object
data.value = 42           # Integer
print(data.value)         # Outputs 42

data.value = b"\x01\x02"  # Byte string
print(data.value)         # Outputs b'\x01\x02'

data.value = "hello"      # String
print(data.value)         # Outputs "hello"

data.value = True         # Boolean
print(data.value)         # Outputs True

data.value = None         # Set to None
print(data.value)         # Outputs None

```
**Real-time reference (BYREF) mode (`nocopy=True`)**

Construct a `Data` object with `nocopy=True` and assign an `(target_object, attribute_index)` tuple to `value` to enable real-time reference mode. Afterwards, when a client reads this `Data` object, the server transparently fetches the **current value** of the referenced attribute from the target object at the moment of reading, without any copy. The most common use of this mode is to expose the invocation counter located inside a `SecuritySetup` object.

```python
import dlms
data = dlms.Data("1.0.1.8.0.255",nocopy=True,access={2: (dlms.AccessMode.READ_WRITE, dlms.Authentication.HIGH)})
sec = dlms.SecuritySetup("0.0.43.0.2.255")
data.value = (sec, 6)       # Get access to the in_invocation_counter of the SecuritySetup object
print(data.value)           # Outputs the value of sec.min_invocation_counter; it is 0 before being assigned

sec.min_invocation_counter = 100
print(data.value)           # Outputs the value of sec.min_invocation_counter, which is now 100
```
on_before_write — validation before writing

`Python attributes at a glance`

| Attribute | Type | Writable | Description |
|------|------|:--:|------|
| `logical_name` | `bytes` | × | OBIS code (6 bytes) |
| `value` | `int \| bytes \| str \| bool \| None \| tuple` | √ | Data value, reference mode supported |
| `on_before_read` | `Callable` | √ | Pre-read hook (inherited from CosemObject) |
| `on_after_read` | `Callable` | √ | Post-read hook (inherited from CosemObject) |
| `on_before_write` | `Callable` | √ | Pre-write hook (inherited from CosemObject) |
| `on_after_write` | `Callable` | √ | Post-write hook (inherited from CosemObject) |
| `on_before_action` | `Callable` | √ | Pre-action hook (inherited from CosemObject) |
| `on_after_action` | `Callable` | √ | Post-action hook (inherited from CosemObject) |
| `access_dict` | `dict` | √ | Instance-level access control |


`Access control`

```python
import dlms

# Specify it in the constructor
data = dlms.Data("1.0.1.8.0.255",access={2: (dlms.AccessMode.READ_WRITE, dlms.Authentication.HIGH)})
# Outputs {2: (AccessMode.READ_WRITE, Authentication.HIGH)}. For the return value of the security mode, see the Security chapter
print(data.access_dict)
# Or modify it afterwards
data.access_dict = {2: (dlms.AccessMode.READ, dlms.Authentication.HIGH)}
 # Outputs {2: (AccessMode.READ_WRITE, Authentication.HIGH)}  For the return value of the security mode, see the Security chapter
print(data.access_dict) 

```
`Typical use cases`

| Scenario | Example |
|------|------|
| Store the meter serial number | `data.value = 12345678` |
| Store the firmware version string | `data.value = "v1.2.3"` |
| Store a custom status flag | `data.value = True` |
| Message carrier of event notifications | `data.value = "Tamper detected"` |
| BYREF linked read and write | `data.value = (other_obj, 2)` |

---
### `Register`
The standard object in DLMS that represents **a single physical measurement**. It is used for energy readings, instantaneous power, voltage, current and similar measurements. The built-in `scaler` (scaling factor) converts raw integer values into physical quantities, and the `unit` is automatically derived from the OBIS code. Its **COSEM ID=3**.

`Blue Book attributes`

| Python attribute | Type | DLMS attribute number | Description |
|------------|------|-------------|------|
| `logical_name` | str | 1 | OBIS code, read-only |
| `value` | int | 2 | Raw integer value, to which scaler has not yet been applied |
| `scaler` | int | 3 (part) | Power-of-10 exponent.|
| `unit` | int (read-only) | 3 (part) | Physical unit, a `Unit` enum value. Automatically derived from the OBIS code at construction and cannot be modified |

```python
import dlms
reg = dlms.Register(
    "1.0.1.8.0.255",
    0, 
    scaler=-3,
    access={2: (dlms.AccessMode.READ_WRITE, dlms.Authentication.HIGH)})
print(reg)               #Outputs <Register ln='1.0.1.8.0.255', value=0, scaler=-3, unit=Unit.ACTIVE_ENERGY>
#Attributes that can or cannot be modified
print(reg.logical_name)  #Outputs "1.0.1.8.0.255"; reg.logical_name cannot be modified after initialization
reg.value = 12345678
print(reg.value)         # Outputs 12345678
reg.scaler = -5
print(reg.scaler)        # Outputs -5
print(reg.unit)          # Outputs Unit.ACTIVE_ENERGY; the OBIS code is derived automatically at construction and cannot be modified
```
`Constructor`

```python
Register(logical_name: str, default_value: int, scaler: int = 1, access: dict = None)
```
| Parameter | Type | Default | Description |
|------|------|--------|------|
| `logical_name` | `str` | Required | OBIS code string, such as `"1.0.1.8.0.255"` |
| `default_value` | `int` | Required | Initial value, which is also the target value restored by `reset()` |
| `scaler` | `int` | `1` | Power-of-10 exponent. `-3` means the raw value is divided by 1000 |
| `access` | `dict` | `None` | Instance-level permissions, in the format `{attr_index: (AccessMode, Authentication)}` |

`Physical quantity conversion formula`

```python
physical_value = raw_value * (10 ** scaler)
```

| scaler | Meaning | Example |
|--------|------|------|
| `0` | The raw value is the physical value | `value=100` → `100 kWh` |
| `-3` | The raw value is divided by 1000 | `value=12345678` → `12345.678 kWh` |
| `3` | The raw value is multiplied by 1000 | `value=12` → `12000 kWh` |

`unit` (read-only) is automatically derived from the OBIS code — for example, `1.0.1.8.0.255` is automatically mapped to `Unit.ACTIVE_ENERGY`, with no manual setting required.

```python
import dlms
reg = dlms.Register(
    "1.0.1.8.0.255", 
    0, 
    scaler=-3,
    access={2: (dlms.AccessMode.READ_WRITE, dlms.Authentication.HIGH)})
reg.value = 1234789
raw_value = reg.value * (10 ** reg.scaler) # 1234.789
```
| Method | COSEM method | Description |
|------|-----------|------|
| `reset()` | 1 | Resets `value` to the `default_value` specified at construction |

If the hardware state must be cleared in sync when `reset()` is called, intercept it with `on_before_action`:

```python
# Default behavior: the C layer directly restores value → 0
# reg.reset() is not exported to the Python library; during communication it triggers the before_reset callback to perform the reset
# If it successfully returns true, the C layer's reset method is called; otherwise it is not called
import dlms
def before_reset(self, event):
    if event.index == 1:  # method 1 = reset
        # The external counter can be cleared here through the hardware API
        pass
    return True  # Allow execution

reg.on_before_action = before_reset
```

`Python attributes at a glance`

| Attribute | Type | Writable | Description |
|------|------|:--:|------|
| `logical_name` | `bytes` | × | OBIS code (6 bytes) |
| `value` | `int` | √ | Current measured value (raw integer, scaler not applied) |
| `scaler` | `int` | √ | Power-of-10 exponent, used to calculate the physical quantity |
| `unit` | `int` | × | Physical unit (`Unit` enum), automatically derived from the OBIS code and not modifiable |
| `on_before_read` | `Callable` | √ | Pre-read hook (inherited from CosemObject) |
| `on_after_read` | `Callable` | √ | Post-read hook (inherited from CosemObject) |
| `on_before_write` | `Callable` | √ | Pre-write hook (inherited from CosemObject) |
| `on_after_write` | `Callable` | √ | Post-write hook (inherited from CosemObject) |
| `on_before_action` | `Callable` | √ | Pre-action hook (inherited from CosemObject) |
| `on_after_action` | `Callable` | √ | Post-action hook (inherited from CosemObject) |
| `access_dict` | `dict` | √ | Instance-level access control |

`Access control`

```python
import dlms
# Specify it in the constructor
reg = dlms.Register("1.0.1.8.0.255", 0, scaler=-3,
    access={2: (dlms.AccessMode.READ_WRITE, dlms.Authentication.HIGH)})

# Or modify it afterwards
reg.access_dict = {2: (dlms.AccessMode.READ_WRITE, dlms.Authentication.HIGH)}
```

`Typical use cases`

| Scenario | Example |
|------|------|
| Total forward active energy, scaler=-3 converted to kWh | `Register("1.0.1.8.0.255", 0, scaler=-3)` |
| Single-phase instantaneous voltage, scaler=-1 converted to V | `Register("1.0.32.7.0.255", 0, scaler=-1)` |
| Single-phase instantaneous current, scaler=-2 converted to A | `Register("1.0.31.7.0.255", 0, scaler=-2)` |
| Single-phase active power | `Register("1.0.21.7.0.255", 0, scaler=0)` |


### `ExtendedRegister`
An extended version of `Register`. In addition to `value`, `scaler` and `unit`, it adds two attributes, `status` (status code) and `capture_time` (capture timestamp), which record the context in which the measured value was produced. Its **COSEM ID=4**.

`Blue Book attributes`

| No. | Name | Type | Description |
|------|------|------|------|
| 1 | `logical_name` | octet-string(6) | OBIS code, read-only |
| 2 | `value` | CHOICE | Current measured value (supports multiple numeric types) |
| 3 | `scaler` |  int |  Power-of-10 exponent.|
| 4 | `unit` | int |  Physical unit, a `Unit` enum value. Automatically derived from the OBIS code at construction and not modifiable |
| 5 | `status` | int | Application-defined status code, `0`=OK, `None`=not recorded |
| 6 | `capture_time` | octet-string | Timestamp when the value was captured |

`unit` (read-only) is automatically derived from the OBIS code, with exactly the same logic as `Register`.
```python
import dlms
ext_reg = dlms.ExtendedRegister(
        "1.0.2.8.0.255",
        value=0,
        scaler=-3,
        status=0,
        capture_time=(2025, 1, 1, 0, 0, 0),
        access={2: (dlms.AccessMode.READ_WRITE, dlms.Authentication.HIGH)}
)
print(ext_reg) 
# Outputs <ExtendedRegister ln='1.0.2.8.0.255', value=0, scaler=-3, unit=Unit.ACTIVE_ENERGY, status=0, capture_time=(2025, 1, 1, 0, 0, 0)>
#It can also be printed individually: ext_reg.logical_name...
#Some attributes can be modified, for example:
print(ext_reg.capture_time) #Outputs (2025, 1, 1, 0, 0, 0)
ext_reg.capture_time = (2026, 1, 1, 0, 0, 0) #Changed to (2026, 1, 1, 0, 0, 0)
#Some attributes cannot be modified, for example:
print(ext_reg.logical_name) #Outputs "1.0.2.8.0.255"; ext_reg.logical_name cannot be modified after initialization


```
`Constructor`

```python
ExtendedRegister(logical_name: str, value: int | float | str = 0, scaler: int = 0,
                 status: int | None = None, capture_time: tuple | None = None,
                 access: dict = None)
```


| Parameter | Type | Default | Description |
|------|------|--------|------|
| `logical_name` | `str` | Required | OBIS code string, such as `"1.0.2.8.0.255"` |
| `value` | `int \| float \| str` | `0` | Initial measured value |
| `scaler` | `int` | `0` | Power-of-10 exponent. `-3` means the raw value is divided by 1000 |
| `status` | `int \| None` | `None` | Status code, `0`=OK, `None`=status not recorded |
| `capture_time` | `tuple \| None` | `None` | Capture timestamp `(year, month, day, hour, min, sec)` |
| `access` | `dict` | `None` | Instance-level permissions, in the format `{attr_index: (AccessMode, Authentication)}` |

`Physical quantity conversion formula (same as Register)`

```python
physical_value = raw_value * (10 ** scaler)
```

```python
import dlms
ext_reg = dlms.ExtendedRegister(
        "1.0.2.8.0.255",
        value=0,
        scaler=-3,
        status=0,
        capture_time=(2025, 1, 1, 0, 0, 0),
        access={2: (dlms.AccessMode.READ_WRITE, dlms.Authentication.HIGH)}
)
ext_reg.value = 1234789
raw_value = ext_reg.value * (10 ** ext_reg.scaler) # 1234.789
```

| Method | COSEM method | Description |
|------|-----------|------|
| `reset()` | 1 | Resets `value` to the default value specified at construction; the behavior is the same as `Register` |

```python
# Default behavior: the C layer directly restores value → 0
# reext_regg.reset() is not exported to the Python library; during communication, the reset can also be performed through a callback
# If it successfully returns true, the C layer's reset method is called; otherwise it is not called
import dlms
def before_reset(self, event):
    if event.index == 1:  # method 1 = reset
        # The external counter can be cleared here through the hardware API
        pass
    return True  # Allow execution

ext_reg.on_before_action = before_reset
```

`Python attributes at a glance`

| Attribute | Type | Writable | Description |
|------|------|:--:|------|
| `logical_name` | `bytes` | × | OBIS code (6 bytes) |
| `value` | `int \| float \| str` | √ | Current measured value (raw value, scaler not applied) |
| `scaler` | `int` | √ | Power-of-10 exponent, used to calculate the physical quantity |
| `unit` | `int` | × | Physical unit (`Unit` enum), automatically derived from the OBIS code |
| `status` | `int \| None` | √ | Status code, `0`=OK, `None`=not recorded |
| `capture_time` | `tuple \| None` | √ | Capture timestamp `(year, month, day, hour, min, sec)` |
| `on_before_read` | `Callable` | √ | Pre-read hook (inherited from CosemObject) |
| `on_after_read` | `Callable` | √ | Post-read hook (inherited from CosemObject) |
| `on_before_write` | `Callable` | √ | Pre-write hook (inherited from CosemObject) |
| `on_after_write` | `Callable` | √ | Post-write hook (inherited from CosemObject) |
| `on_before_action` | `Callable` | √ | Pre-action hook (inherited from CosemObject) |
| `on_after_action` | `Callable` | √ | Post-action hook (inherited from CosemObject) |
| `access_dict` | `dict` | √ | Instance-level access control |

`Compared with Register`

| Feature | Register | ExtendedRegister |
|------|----------|-----------------|
| `value` type | `int` | `int \| float \| str` |
| `status` | None | √ |
| `capture_time` | None | √ |
| `reset()` | √ | √ |

`Access control`

```python
import dlms
# Specify it in the constructor
ext_reg = dlms.ExtendedRegister("1.0.2.8.0.255", value=0, scaler=-3,
    access={2: (dlms.AccessMode.READ_WRITE, dlms.Authentication.HIGH)})

# Or modify it afterwards
ext_reg.access_dict = {2: (dlms.AccessMode.READ_WRITE, dlms.Authentication.HIGH)}
```

`Typical use cases`

| Scenario | Example |
|------|------|
| Total reverse active energy, with status and capture time | `ExtendedRegister("1.0.2.8.0.255", value=0, scaler=-3, status=0, capture_time=(2025, 1, 15, 10, 30, 0))` |
| Instantaneous power, with a floating status code | `ExtendedRegister("1.0.21.7.0.255", value=0, scaler=0, status=None)` |

---

### `ProfileGeneric`
A standard DLMS object used for **historical data storage** (load profiles, event logs, billing records). It internally maintains an ordered row buffer, and each row is a snapshot of several capture objects at a certain moment. Its **COSEM ID=7**.

| | **RAM Buffer** (managed on the C side| **External storage** (managed by Python)|
|--|------------|---------|
| Data storage | `gxProfileGeneric.buffer` (heap memory)| flash / JSONL / EEPROM / user-defined|
| Automatic capture | `cosem_invoke` → written to the RAM buffer | `on_before_action` → your flash write function |
| Client read|`cosem_getValue` → serialized from the RAM buffer| `on_before_read` → you return `list[list]`  |
| Sorting (FIFO etc.) | The C side automatically removes the oldest rows       | Protocol reporting only; **the actual sorting is implemented in Python**   |
| Persistence   | Lost on power failure   |  Controlled by you|
| BinarySerializer | N/A   | Skipped automatically (buffer is marked as COMPLEX)         |
| Applicable scenarios  | Development and debugging, small-capacity testing               | **Production environments — must be used**                  |


`Blue Book attributes`

| No. | Name | DLMS type | Python interface | Description |
|----|------|-----------|-------------|------|
| 1 | `logical_name` | octet-string(6) | `logical_name` | OBIS code, read-only |
| 2 | `buffer` | ARRAY of STRUCTURE | Provided by `on_before_read` | Historical data rows; cannot be read or written directly on the Python side (use `buffer_size` to check the row count)|
| 3 | `capture_objects` | ARRAY of STRUCTURE | `capture_objects` | Defines the objects, attributes and data indexes captured in each row |
| 4 | `capture_period` | uint32 | `capture_period` | Automatic capture period (seconds), `0` means disabled |
| 5 | `sort_method` | enum | `sort_method` | FIFO, LIFO, LARGEST or SMALLEST |
| 6 | `sort_object` | STRUCTURE | See the three Python attributes below | Sorting reference for LARGEST/SMALLEST |
| 7 | `entries_in_use` | uint32 | `entries_in_use` | Current number of historical records |
| 8 | `profile_entries` | uint32 | `profile_entries` | Maximum number of historical records |

The standard attributes are only 1 to 8. `sort_object_attribute_index` and `sort_object_data_index` are not attributes 7 and 8, but components of the standard attribute 6 `sort_object`:

| Python attribute | Corresponding C field | Default value |
|-------------|------------|:------:|
| `sort_object` | `sortObject` | `None` |
| `sort_object_attribute_index` | `sortObjectAttributeIndex` | `2` |
| `sort_object_data_index` | `sortObjectDataIndex` | `0` |

`Sorting constants`

| Constant | Value | Description |
|------|----|------|
| `ProfileGeneric.FIFO` | `1` | First in, first out (most commonly used) |
| `ProfileGeneric.LIFO` | `2` | Last in, first out |
| `ProfileGeneric.LARGEST` | `3` | Sorted by `sort_object`, keeping the largest value |
| `ProfileGeneric.SMALLEST` | `4` | Sorted by `sort_object`, keeping the smallest value |

```python
#Use the DLMS RAM Buffer mode
import dlms
clock = dlms.Clock("0.0.1.0.0.255", time_zone=480)
reg = dlms.Register("1.0.1.8.0.255", 0, scaler=-3)

# Create an empty shell first
profile = dlms.ProfileGeneric("1.0.99.1.0.255")
print(profile.logical_name)                 # Outputs "1.0.99.1.0.255"
print(profile.buffer_size)                  #Outputs 0; when it equals profile_entries, the buffer is full
# DLMS attribute 7, the current number of rows. It increases by 1 for each capture, up to profile_entries.
# Normally read-only; do not change it manually.
print(profile.entries_in_use)   

# Then fill in the attributes step by step
profile.capture_objects = [clock, reg]       #  Plain object form
profile.capture_period = 900                 # Updates the values of the capture_objects objects every 15 minutes
profile.sort_method = dlms.ProfileGeneric.FIFO
profile.profile_entries = 5                  # 5 rows

# capture_period must be set for LARGEST and SMALLEST to take effect; otherwise it does not
profile.sort_object = reg                    
profile.sort_object_attribute_index = 2      # The default is 2 and can be changed
profile.sort_object_data_index = 0           # The default is 0 and can be changed
```
```
# Buffer changes (FIFO, profile_entries=5):
# T0 (12:00):  [(2025,8,2,12, 0,0),  100]   ← Row 1
# T1 (12:15):  [(2025,8,2,12,15,0),  110]   ← Row 2
# T2 (12:30):  [(2025,8,2,12,30,0),  105]   ← Row 3
# T3 (12:45):  [(2025,8,2,12,45,0),   98]   ← Row 4
# T4 (13:00):  [(2025,8,2,13, 0,0),  130]   ← Row 5, the buffer is full
#──────────────────────────────────────────
# T5 (13:15):  [(2025,8,2,13,15,0),  125]   ← T0 is evicted and T5 is appended at the end
# T6 (13:30):  [(2025,8,2,13,30,0),  115]   ← T1 is evicted and T6 is appended at the end

```
```python
#Use the DLMS RAM Buffer mode
import dlms
clock = dlms.Clock("0.0.1.0.0.255", time_zone=480)
reg = dlms.Register("1.0.1.8.0.255", 0, scaler=-3)

# Create an empty shell first
profile = dlms.ProfileGeneric("1.0.99.1.0.255")
# Then fill in the attributes step by step
profile.capture_objects = [clock, reg]       #  Plain object form
profile.capture_period = 900                 # Updates the values of all objects in capture_objects every 15 minutes
profile.sort_method = dlms.ProfileGeneric.LARGEST
profile.profile_entries = 5                  # 3 rows

# capture_period must be set for LARGEST and SMALLEST to take effect; otherwise it does not
profile.sort_object = reg                    # Compare by the value of reg
profile.sort_object_attribute_index = 2      # Attribute 2 of reg = value (default)
profile.sort_object_data_index = 0           # Take the whole value (default; reg is an integer and needs no sub-index)


# How to use sort_object_attribute_index and sort_object_data_index
# Compare by the time of Clock, using only the "hour" field
# profile.sort_object = clock
# profile.sort_object_attribute_index = 2      # Attribute 2 of Clock = datetime value
# profile.sort_object_data_index = 3           # datetime=(year,month,day,hour,minute,second), index 3 = hour
```
```
Buffer evolution (LARGEST, profile_entries=3):
T0 (12:00):  [(12, 0,0),  100]                                   reg value: 100
T1 (12:15):  [(12,15,0),  110]                                   reg values: 100, 110
T2 (12:30):  [(12,30,0),  105]                                   reg values: 100, 110, 105 → full!
─────────────────────────────────────────────────────────────────
T3 (12:45):  [(12,45,0),   98]  ← reg=110 is the largest → T1's row is evicted
             Result: [(12,0,0),100]  [(12,30,0),105]  [(12,45,0),98]


#How to use sort_object_attribute_index and sort_object_data_index
#sort_method = LARGEST, sort_object = clock, data_index = 3 (compare by "hour")
#T0 (12:00):  [(12, 0,0),  100]   hour=12
#T1 (14:00):  [(14, 0,0),  105]   hour=14
#T2 (12:30):  [(12,30,0),  110]   hour=12  → full!
#─────────────────────────────────────
#T3 (16:00):  [(16, 0,0),   98]   ← hour=14 is the largest → T1 is evicted
#            Result: [(12,0,0),100]  [(12,30,0),110]  [(16,0,0),98]
```
`Constructor`

```python
ProfileGeneric(logical_name: str, capture_objects: list = None,
               capture_period: int = None, sort_method: int = None,
               sort_object: object = None, profile_entries: int = None,
               entries_in_use: int = None, access: dict = None)
```

| Parameter | Type | Default | Description |
|------|------|--------|------|
| `logical_name` | `str` | Required | OBIS code string, such as `"1.0.99.1.0.255"` |
| `capture_objects` | `list` | `None` | Content captured in each row, supporting three formats (see below) |
| `capture_period` | `int` | `0` | Automatic capture interval (seconds), `0` disables it, a common value is `900` (15 minutes) |
| `sort_method` | `int` | `0` (invalid) | Sorting method (see the constant table below). **The default `0` is not a valid value**, so always pass a constant explicitly, such as `ProfileGeneric.FIFO` |
| `sort_object` | `object` | `None` | Sorting reference object, required only for `LARGEST`/`SMALLEST` |
| `profile_entries` | `int` | `0` | Maximum buffer capacity, such as `8928` (93 days × 15 minutes) |
| `entries_in_use` | `int` | `0` | Current number of rows |
| `access` | `dict` | `None` | Instance-level permissions (**keyword-only argument**), in the format `{attr_index: (AccessMode, Authentication)}` |

`Important notes`

- `buffer` (attribute 2) carries the `AttributeFlag.COMPLEX` flag, so **`BinarySerializer` does not persist it automatically**. The buffer must be serialized separately.
- `capture_objects` and `sort_object` are also marked as COMPLEX and are likewise skipped by the serializer.
- An `on_before_read` handler **must** be set to provide historical data; otherwise the client reads an empty buffer:
```python
#Use the DLMS custom storage mode
import dlms

clock = dlms.Clock("0.0.1.0.0.255")
reg   = dlms.Register("1.0.1.8.0.255", 0, scaler=-3)

profile = dlms.ProfileGeneric(
    "1.0.99.1.0.255",
    capture_objects=[clock, reg],             # Plain objects → default attr=2, data=0
    capture_period=900,                       # Automatic capture every 15 minutes
    sort_method=dlms.ProfileGeneric.FIFO,
    profile_entries=8928,                     # 93 days × 96 rows/day
    access={
        2: (dlms.AccessMode.READ, dlms.Authentication.NONE)
    }
)

# ===== Write: automatic or manually triggered → stored externally =====
def on_capture(self, event):
    if event.action != 1:                    # action=1 = capture
        return True
    row = [clock.time, reg.value]            # Take a snapshot
    append_row_to_flash(row)                 # Implement the append_row_to_flash write operation
    return True

# ===== Read: the client requests the buffer → fetch it from external storage =====
def on_read_buffer(self, event):
    if event.index != self.idx('buffer'):    # Non-buffer attributes use the default
        return True
    return load_rows_from_flash()            # Implement the append_row_to_flash read operation

profile.on_before_action = on_capture
profile.on_before_read   = on_read_buffer


```

`Python attributes at a glance`

| Attribute | Type | Writable | Description |
|------|------|:--:|------|
| `logical_name` | `bytes` | × | OBIS code (6 bytes) |
| `capture_objects` | `list` | √ | List of `(obj, attr_index, data_index)` tuples captured in each row |
| `capture_period` | `int` | √ | Automatic capture interval (seconds) |
| `sort_method` | `int` | √ | Sorting method |
| `sort_object` | `object` | √ | Sorting reference object |
| `sort_object_attribute_index` | `int` | √ | Sorting reference attribute index |
| `sort_object_data_index` | `int` | √ | Sorting reference data index |
| `profile_entries` | `int` | √ | Maximum buffer capacity |
| `entries_in_use` | `int` | √ | Current number of rows |
| `buffer_size` | `int` | × | Number of bytes of buffer data (read-only) |
| `on_before_read` | `Callable` | √ | Pre-read hook (inherited from CosemObject) |
| `on_after_read` | `Callable` | √ | Post-read hook (inherited from CosemObject) |
| `on_before_write` | `Callable` | √ | Pre-write hook (inherited from CosemObject) |
| `on_after_write` | `Callable` | √ | Post-write hook (inherited from CosemObject) |
| `on_before_action` | `Callable` | √ | Pre-action hook (inherited from CosemObject) |
| `on_after_action` | `Callable` | √ | Post-action hook (inherited from CosemObject) |
| `access_dict` | `dict` | √ | Instance-level access control |

`Methods`

| Method | Description |
|------|------|
| `deinit()` | Releases C-side resources; call it before removing the object |


`Access control`

```python
import dlms
# Specify it in the constructor
profile = dlms.ProfileGeneric("1.0.99.1.0.255",
    access={
        2: (dlms.AccessMode.READ, dlms.Authentication.LOW),
        1: (dlms.AccessMode.AUTHENTICATED_WRITE, dlms.Authentication.HIGH),
    })

# Or modify it afterwards
profile.access_dict = {2: (dlms.AccessMode.READ, dlms.Authentication.LOW)}
```


### `Clock`
The real-time clock object of the device, with the typical OBIS code `0.0.1.0.0.255`. It includes time zone offset and daylight saving time (DST) configuration. The C layer automatically synchronizes with the hardware RTC each time the `time` attribute is read or written, so basic time management works without any extra handler. Its **COSEM ID=8**.

`Blue Book attributes`

| No. | Name | Type | Description |
|------|------|------|------|
| 1 | `logical_name` | octet-string(6) | OBIS code, read-only |
| 2 | `time` | octet-string | Current date and time (⏩ VOLATILE, refreshed from the RTC on every read) |
| 3 | `time_zone` | int16 | UTC offset (minutes) |
| 4 | `status` | int8 | Clock status flags (manual modification is not recommended) |
| 5 | `begin` | octet-string | DST start time |
| 6 | `end` | octet-string | DST end time |
| 7 | `deviation` | int8 | Offset (minutes) in effect during DST |
| 8 | `enabled` | bool | Whether DST adjustment is enabled |
| 9 | `base` | enum | Clock source |

`Default DST configuration:`

| Parameter | Default value | Meaning |
|------|--------|------|
| `begin` | `(-1, 3, -1, 2, 0, 0, 0, 0)` | 2:00 on the last Sunday of March |
| `end` | `(-1, 10, -1, 3, 0, 0, 0, 0)` | 3:00 on the last Sunday of October |

> In a time tuple, `-1` means "unspecified" (wildcard), for example `(-1, -1, -1, 8, 0, 0)` means "8:00 every day".

`Clock source constants (the `base` parameter)`

| Constant | Value | Description |
|------|----|------|
| `Clock.BASE_NONE` | `0` | Unspecified |
| `Clock.BASE_CRYSTAL` | `1` | Crystal oscillator |
| `Clock.BASE_FREQUENCY_50` | `2` | 50 Hz  |
| `Clock.BASE_FREQUENCY_60` | `3` | 60 Hz  |
| `Clock.BASE_GPS` | `4` | GPS time |
| `Clock.BASE_RADIO` | `5` | Radio time |

```python
import dlms
# Manual setting (automatically synchronized to the hardware RTC after writing)
clock.time = (2025, 8, 3, 14, 30, 0)     # year,month,day,hour,minute,second

# Client GET → refreshed from the hardware RTC before replying
# Every read by the client returns an accurate real-time value
# Direct Python read → reads the C struct cache, which may be an old value
print(clock.time)   # If it was set half an hour ago, it still shows the value from half an hour ago

# This value does not change automatically. The hardware RTC does not store the time zone, so it must be filled in manually
clock.time_zone = 480    # UTC+8 (East Eighth Zone), unit: minutes
clock.time_zone = -300   # UTC-5 (US Eastern)

# bit5 is set/cleared automatically by the DST logic; manual modification of this bit is not recommended
clock.status = 0         # Clock OK
clock.status = 4         # doubtful_value = the time is not trustworthy
clock.status = 1         # clock_ok (both 0 and 1 mean OK)

# Tuple: (year, month, day, hour, minute, second, millisecond, weekday), -1 means wildcard
# The 9th element is the extra_info flag (optional)
# Default values: begin=2:00 on the last day of February, end=3:00 on the last day of October
clock.begin = (-1, 3, -1, 2, 0, 0, 0, 0)    # DST start 2:00 on the last Sunday of March
clock.end   = (-1, 10, -1, 3, 0, 0, 0, 0)   # DST end 3:00 on the last Sunday of October

clock.deviation = 60       # Offset by 60 minutes during DST (default)
clock.deviation = 30       # Some regions offset by only 30 minutes

clock.enabled = True       # Enable automatic DST adjustment
clock.enabled = False      # Disable

# Only tells the client the clock source; no synchronization is performed
clock.base = dlms.Clock.BASE_FREQUENCY_50  # Clock source: 50 Hz power line frequency
clock.base = dlms.Clock.BASE_FREQUENCY_60  # Clock source: 60 Hz power line frequency
clock.base = dlms.Clock.BASE_GPS           # Clock source: GPS time
clock.base = dlms.Clock.BASE_RADIO         # Clock source: radio time
```
`Constructor`

```python
Clock(logical_name: str, begin: tuple = ..., end: tuple = ..., time_zone: int = 0,
      deviation: int = 60, base: int = BASE_FREQUENCY_50, access: dict = None)
```

| Parameter | Type | Default | Description |
|------|------|--------|------|
| `logical_name` | `str` | Required | OBIS code string, usually `"0.0.1.0.0.255"` |
| `begin` | `tuple` | See below | DST start time, default 2:00 on the last Sunday of March |
| `end` | `tuple` | See below | DST end time, default 3:00 on the last Sunday of October |
| `time_zone` | `int` | `0` | UTC offset (minutes), `-480`=UTC−8 (PST), `480`=UTC+8 |
| `deviation` | `int` | `60` | DST offset (minutes), usually 60 |
| `base` | `int` | `BASE_FREQUENCY_50` | Clock source, one of `BASE_CRYSTAL` / `BASE_FREQUENCY_50` / `BASE_FREQUENCY_60` / `BASE_GPS` / `BASE_RADIO` |
| `access` | `dict` | `None` | Instance-level permissions, in the format `{attr_index: (AccessMode, Authentication)}` |


`Methods (COSEM actions)`

| Method | COSEM method | Description |
|------|-----------|------|
| `adjust_to_quarter()` | 1 | Rounds to the nearest 15 minutes |
| `adjust_to_minute()` | 3 | Rounds to the nearest whole minute |
| `adjust_to_preset_time()` | 4 | Applies the prestored target time |
| `preset_adjusting_time(tuple)` | 5 | Stores the target time for `adjust_to_preset_time()` |
| `shift_time(seconds)` | 6 | Shifts by seconds (positive moves forward, negative moves backward) |

> The C layer automatically synchronizes with the hardware RTC in both directions each time the `time` attribute is read or written, so no handler is needed. Event hooks can be used for extra purposes such as audit logs.

```python
import dlms
# ============================================================
# 1. Initialization (including DST configuration)
# ============================================================
clock = dlms.Clock(
    "0.0.1.0.0.255",
    time_zone=480,                       # UTC+8 (East Eighth Zone), unit: minutes
    deviation=60,                        # Offset by 60 minutes during DST
    begin=(-1, 3, -1, 2, 0, 0, 0, 0),   # DST start: 2:00 on the last Sunday of March every year
    end=(-1, 10, -1, 3, 0, 0, 0, 0),    # DST end:   3:00 on the last Sunday of October every year
    base=dlms.Clock.BASE_CRYSTAL,        # Tells the client: internal crystal oscillator
    access={
        2: (dlms.AccessMode.READ, dlms.Authentication.LOW),
        1: (dlms.AccessMode.AUTHENTICATED_WRITE, dlms.Authentication.HIGH),
    }
)
# —— China has no DST, but the code is kept for reference ——
clock.enabled = False

# Synchronize the correct time to the hardware RTC once
import utime
rtc = utime.localtime()
clock.time = (rtc[0], rtc[1], rtc[2], rtc[3], rtc[4], rtc[5])
```
```python 
# Another device acts as the client to operate this meter remotely; this example is for understanding only
client = dlms.Client(client_address=0x10, server_address=0x01, ...)
client.connect(...)
objs = client.get_objects()
clock = [o for o in objs if type(o).__name__ == "Clock"][0]

# Standard time adjustment in two steps:
client.method(clock, 5, (2026, 8, 3, 14, 30, 0))  # Preset the time first
client.method(clock, 4, None)                      # Then activate it

# Or align directly to a quarter of an hour, a minute, or an offset:
client.method(clock, 1, None)   # adjust_to_quarter
client.method(clock, 3, None)   # adjust_to_minute
client.method(clock, 6, 3600)   # shift_time advances by 1 hour
```
`Python attributes at a glance`

| Attribute | Type | Writable | Description |
|------|------|:--:|------|
| `logical_name` | `bytes` | × | OBIS code (6 bytes) |
| `time` | `tuple` | √ | Current date and time `(year, month, day, hour, minute, sec)`, refreshed from the RTC on every read |
| `time_zone` | `int` | √ | UTC offset (minutes) |
| `status` | `int` | √ | Clock status flags |
| `begin` | `tuple` | √ | DST start time |
| `end` | `tuple` | √ | DST end time |
| `deviation` | `int` | √ | DST offset (minutes) |
| `enabled` | `bool` | √ | Whether DST is enabled |
| `base` | `int` | √ | Clock source (see the constant table above) |
| `on_before_read` | `Callable` | √ | Pre-read hook (inherited from CosemObject) |
| `on_after_read` | `Callable` | √ | Post-read hook (inherited from CosemObject) |
| `on_before_write` | `Callable` | √ | Pre-write hook (inherited from CosemObject) |
| `on_after_write` | `Callable` | √ | Post-write hook (inherited from CosemObject) |
| `on_before_action` | `Callable` | √ | Pre-action hook (inherited from CosemObject) |
| `on_after_action` | `Callable` | √ | Post-action hook (inherited from CosemObject) |
| `access_dict` | `dict` | √ | Instance-level access control |

`Access control`

```python
import dlms
# Specify it in the constructor
clock = dlms.Clock("0.0.1.0.0.255",
    access={2: (dlms.AccessMode.READ_WRITE, dlms.Authentication.HIGH)})

# Or modify it afterwards
clock.access_dict = {2: (dlms.AccessMode.READ_WRITE, dlms.Authentication.HIGH)}
```

`Typical use cases`

| Scenario | Example |
|------|------|
| UTC+8 time zone, no DST | `Clock("0.0.1.0.0.255", time_zone=480, deviation=0)` |
| UTC−8 (PST), US DST | `Clock("0.0.1.0.0.255", time_zone=-480, deviation=60)` |
| GPS time | `Clock("0.0.1.0.0.255", base=Clock.BASE_GPS)` |

---
### `CompactData`
A template-driven compact encoding object. It encodes the attribute values of several capture objects into one compact binary buffer, **omitting the type tag of each value**, which significantly reduces the number of bytes transmitted over narrowband links (such as PLC and SMS). Its **COSEM ID=62**.

`template_description` (attribute 5) is maintained automatically by Gurux and describes the type template, according to which the client decodes the buffer. `capture_objects` uses the same triple format as `ProfileGeneric`.

`Blue Book attributes`

| No. | Name | Type | Description |
|------|------|------|------|
| 1 | `logical_name` | octet-string(6) | OBIS code, read-only |
| 2 | `buffer` | octet-string | Raw bytes after compact encoding (a pre-encoded payload can be written manually) |
| 3 | `capture_objects` | ARRAY of STRUCT | Defines which attributes of which objects are captured, in the same format as `ProfileGeneric` |
| 4 | `template_id` | uint8 | Template identifier (0–255) |
| 5 | `template_description` | octet-string | Type template description (read-only, maintained automatically) |
| 6 | `capture_method` | enum | Capture mode |

`Capture modes (`capture_method`)`

| Constant | Value | Description |
|------|----|------|
| `CaptureMethod.IMPLICIT` | `0` | The encoding is refreshed automatically every time attribute 2 (buffer) is read |
| `CaptureMethod.INVOKE` | `1` | The encoding is refreshed only when the client invokes method 2 |

```python 
#The example uses only the clock and register objects for demonstration
import dlms
clock = dlms.Clock("0.0.1.0.0.255", time_zone=480)
reg = dlms.Register("1.0.1.8.0.255", 0, scaler=-3)
cd = dlms.CompactData("0.0.96.60.0.255")

print(cd)                    #<CompactData ln='0.0.96.60.0.255', objs=2, buf=4, method=IMPLICIT>
cd.buffer = b'123456'
print(cd.buffer)             #b'123456'
cd.capture_objects = [(clock, 2, 0), (reg, 2, 0)]
print(cd.capture_objects)    #[(None, 2, 0), (None, 2, 0)]
cd.template_id=1
print(cd.template_id)        #1
cd.capture_method=dlms.CaptureMethod.IMPLICIT
print(cd.capture_method)     #IMPLICIT
```

`Constructor`

```python
CompactData(logical_name: str, capture_objects: list = None, template_id: int = 0,
            capture_method: int = CaptureMethod.IMPLICIT, access: dict = None)
```
| Parameter | Type | Default | Description |
|------|------|--------|------|
| `logical_name` | `str` | Required | OBIS code string, such as `"0.0.96.60.0.255"` |
| `capture_objects` | `list` | `None` | Capture list, each element being an `(obj, attr_idx, data_idx)` triple |
| `template_id` | `int` | `0` | Template identifier (0–255) |
| `capture_method` | `int` | `CaptureMethod.IMPLICIT` | `IMPLICIT`=automatic encoding on read, `INVOKE`=triggered by a client method |
| `access` | `dict` | `None` | Instance-level permissions, in the format `{attr_index: (AccessMode, Authentication)}` |

```python
import dlms
cd = dlms.CompactData(
    "0.0.96.60.0.255",
    capture_objects=[(clock, 2, 0), (reg, 2, 0)],
    template_id=1,
    capture_method=dlms.CaptureMethod.IMPLICIT,
    access={2: (dlms.AccessMode.READ_WRITE, dlms.Authentication.HIGH)}
)
```
`Python attributes at a glance`

| Attribute | Type | Writable | Description |
|------|------|:--:|------|
| `logical_name` | `bytes` | × | OBIS code (6 bytes) |
| `buffer` | `bytes` | √ | Raw bytes after compact encoding (a pre-encoded payload can also be written manually) |
| `capture_objects` | `list` | √ | List of `(obj, attr_idx, data_idx)` triples |
| `template_id` | `int` | √ | Template identifier (0–255) |
| `template_description` | `bytes` | × | Type template description (maintained automatically) |
| `capture_method` | `int` | √ | Capture mode (`IMPLICIT`/`INVOKE`) |
| `on_before_read` | `Callable` | √ | Pre-read hook (inherited from CosemObject) |
| `on_after_read` | `Callable` | √ | Post-read hook (inherited from CosemObject) |
| `on_before_write` | `Callable` | √ | Pre-write hook (inherited from CosemObject) |
| `on_after_write` | `Callable` | √ | Post-write hook (inherited from CosemObject) |
| `on_before_action` | `Callable` | √ | Pre-action hook (inherited from CosemObject) |
| `on_after_action` | `Callable` | √ | Post-action hook (inherited from CosemObject) |
| `access_dict` | `dict` | √ | Instance-level access control |

`Methods`

| Method | Description |
|------|------|
| `capture(server)` | **Manually triggers a capture** (outside a request context). Encodes the current values of the capture objects into the buffer and refreshes `template_description`. Pass a running `Server` instance. |
| `idx(name)` | Returns the Blue Book attribute number corresponding to a Python attribute name (inherited from CosemObject) |

> **⚠️ Important:** `on_before_read` / `on_before_action` handlers **must not set `event.handled = True`**. After the handler returns, Gurux must continue with the compact encoding.

` IMPLICIT mode + `on_before_read` (recommended)`

```python
import dlms

cd = dlms.CompactData(
    "0.0.96.60.0.255",
    capture_objects=[(clock, 2, 0), (reg, 2, 0)],
    template_id=1,
    capture_method=dlms.CaptureMethod.IMPLICIT,
)

# Update the values of the capture objects before encoding (for example, read from a sensor)
def refresh(self, event):
    if event.index == self.idx('buffer'):
        reg.value = read_sensor()   # Refresh the hardware reading before encoding
        # Do not return False — the encoding must continue

cd.on_before_read = refresh
```

`Manual capture: prefill the buffer at startup`

```python
# Manually trigger a capture once before server.run()
reg.value = 12345678
cd.capture(server)  # Encode the current values into the buffer and update template_description
```

`Access control`

```python
# Specify it in the constructor
cd = dlms.CompactData("0.0.96.60.0.255",
    access={2: (dlms.AccessMode.READ, dlms.Authentication.NONE)})

# Or modify it afterwards
cd.access_dict = {2: (dlms.AccessMode.READ, dlms.Authentication.NONE)}
```

`Typical use cases`

| Scenario | Example |
|------|------|
| Narrowband PLC reporting of energy and time | `CompactData("0.0.96.60.0.255", capture_objects=[(clock, 2, 0), (reg, 2, 0)], template_id=1)` |
| Compact encoding pushed by SMS | `CompactData("0.0.96.60.0.255", capture_objects=[(reg_a, 2, 0), (reg_b, 2, 0)], capture_method=CaptureMethod.INVOKE)` |

---
### `DisconnectControl`
A controllable power supply switch relay. It is used to disconnect/connect loads remotely (such as power cutoff for arrears and remote asset management). By default, the C layer only updates `output_state` and `control_state` in memory. To drive a real hardware relay, intercept with `on_before_action`. Its **COSEM ID=70**.

`Blue Book attributes`

| No. | Name | Type | Description |
|------|------|------|------|
| 1 | `logical_name` | octet-string(6) | OBIS code, read-only |
| 2 | `output_state` | bool | `True`=load connected, `False`=load disconnected |
| 3 | `control_state` | enum | `0`=disconnected, `1`=connected, `2`=ready for reconnection |
| 4 | `control_mode` | uint8 | Operation mode (0–6, see the Blue Book) |

```python 
import dlms
disconnect_ctl = dlms.DisconnectControl("0.0.96.3.10.255")
print(disconnect_ctl.logical_name)     #Outputs 0.0.96.3.10.255
disconnect_ctl.output_state = True     
print(disconnect_ctl.output_state)     #Outputs True
disconnect_ctl.control_mode = 1 
print(disconnect_ctl.control_mode)     #Outputs 1
```

`Constructor`

```python
DisconnectControl(logical_name: str, output_state: bool = False,
                  control_state: int = 0, control_mode: int = 0,
                  access: dict = None)
```

| Parameter | Type | Default | Description |
|------|------|--------|------|
| `logical_name` | `str` | Required | OBIS code string, such as `"0.0.96.3.10.255"` |
| `output_state` | `bool` | `False` | Initial relay state, `True`=connected, `False`=disconnected |
| `control_state` | `int` | `0` | Control state code, `0`=disconnected, `1`=connected, `2`=ready for reconnection |
| `control_mode` | `int` | `0` | Operation mode (0–6), which determines which manual/remote operations are allowed |
| `access` | `dict` | `None` | Instance-level permissions, in the format `{attr_index: (AccessMode, Authentication)}` |

`Control state codes`

| Value | Name | Description |
|----|------|------|
| `0` | DISCONNECTED | Disconnected |
| `1` | CONNECTED | Connected |
| `2` | READY_FOR_RECONNECTION | Ready for reconnection |
```python
import dlms
disconnect_ctl = dlms.DisconnectControl(
    "0.0.96.3.10.255",
    output_state=True,
    control_state=1,
    control_mode=1,
    access={
        2: (dlms.AccessMode.READ, dlms.Authentication.NONE),           
        4: (dlms.AccessMode.AUTHENTICATED_WRITE, dlms.Authentication.HIGH),
    }
    )

```
`Methods (COSEM actions)`

| Method | COSEM method | Description |
|------|-----------|------|
| `remote_disconnect()` | 1 | Remotely disconnects the load; by default updates `output_state=False` and `control_state=0` |
| `remote_reconnect()` | 2 | Remotely connects the load; by default updates `output_state=True` and `control_state=1` |

> The default behavior only updates the C structure in memory. To drive a real hardware GPIO, intercept with `on_before_action`.

Hardware linkage: `on_before_action`

```python
import dlms
from machine import Pin
# Assume a GPIO pin controls the relay
gpio_relay = Pin(Pin.GPIO1, Pin.OUT, Pin.PULL_DISABLE, 1)

def relay_handler(self, event):
    if event.index == 1:
        gpio_relay.write(0)   # remote_disconnect → disconnect the hardware
    elif event.index == 2:
        gpio_relay.write(1)   # remote_reconnect → connect the hardware
    return True               # Allow the C layer to continue updating the in-memory state

disconnect_ctl = dlms.DisconnectControl(
    "0.0.96.3.10.255",
    output_state=True,
    control_state=1,
    control_mode=1,
    )
disconnect_ctl.on_before_action = relay_handler
```

`Python attributes at a glance`

| Attribute | Type | Writable | Description |
|------|------|:--:|------|
| `logical_name` | `bytes` | × | OBIS code (6 bytes) |
| `output_state` | `bool` | √ | Relay state, `True`=connected, `False`=disconnected |
| `control_state` | `int` | √ | Control state, `0`=disconnected, `1`=connected, `2`=ready for reconnection |
| `control_mode` | `int` | √ | Operation mode (0–6) |
| `on_before_read` | `Callable` | √ | Pre-read hook (inherited from CosemObject) |
| `on_after_read` | `Callable` | √ | Post-read hook (inherited from CosemObject) |
| `on_before_write` | `Callable` | √ | Pre-write hook (inherited from CosemObject) |
| `on_after_write` | `Callable` | √ | Post-write hook (inherited from CosemObject) |
| `on_before_action` | `Callable` | √ | Pre-action hook (inherited from CosemObject) |
| `on_after_action` | `Callable` | √ | Post-action hook (inherited from CosemObject) |
| `access_dict` | `dict` | √ | Instance-level access control |

`Access control`

```python
import dlms
# Specify in the constructor: normal telemetry is readable, remote connection/disconnection requires HIGH authentication
disconnect_ctl = dlms.DisconnectControl("0.0.96.3.10.255",
    output_state=True,
    control_state=1,
    control_mode=1,
    access={
        2: (dlms.AccessMode.READ, dlms.Authentication.NONE),           # output_state is readable
        4: (dlms.AccessMode.AUTHENTICATED_WRITE, dlms.Authentication.HIGH),  # control_mode requires HIGH authentication
    })

# Or modify it afterwards
disconnect_ctl.access_dict = {4: (dlms.AccessMode.AUTHENTICATED_WRITE, dlms.Authentication.HIGH)}
```
`Typical use cases`

| Scenario | Example |
|------|------|
| Power cutoff for arrears, connected by default | `DisconnectControl("0.0.96.3.10.255", output_state=True, control_state=1, control_mode=1)` |
| Initially disconnected, waiting for remote connection | `DisconnectControl("0.0.96.3.10.255", output_state=False, control_state=0, control_mode=1)` |

---
### `ScriptTable`
> COSEM Class ID = 9. It packages "a group of operations on DLMS objects" into a **script**,
> so that remote clients can trigger the script with the `Execute` method in one call, enabling automation scenarios such as disconnection/reconnection, tariff switching and load limiting.

---

```
ScriptTable
├── Script #1 (id=1)          ← added by add_script()
│   ├── ScriptAction (Write)   → writes the target object attribute
│   └── ScriptAction (Execute) → invokes the target object method
├── Script #2 (id=2)
└── ...
```

`Constructor`

**ScriptTable：**

```python
ScriptTable(logical_name: str, access: dict = None)
```


| Parameter | Type | Default | Description |
|------|------|--------|------|
| `logical_name` | `str` | Required | OBIS code string, such as `"0.0.10.0.106.255"` |
| `access` | `dict` | `None` | Instance-level permissions, in the format `{attr_index: (AccessMode, Authentication)}` |

```python
import dlms
script_table = dlms.ScriptTable(
    "0.0.10.0.106.255",
    access={1:(dlms.AccessMode.AUTHENTICATED_WRITE,dlms.Authentication.HIGH),
    })
```


**ScriptAction：**

```python
ScriptAction(type: int, target: object, method: int = None,
             attribute: int = None, parameter: int | bool = None)
```

| Parameter | Type | Default | Description |
|------|------|--------|------|
| `type` | `int` | Required | Action type, which determines what the action does: `ScriptAction.Write`(1) = write the **attribute** of the target object; `ScriptAction.Execute`(2) = invoke the **method** of the target object. See "Two action types" below |
| `target` | `object` | Required | The **target DLMS object instance** the action operates on (`Register`, `DisconnectControl`, `Clock`, etc.). It must be an already created object; the C layer sends a `SET` (Write) or `ACTION` (Execute) request to it during execution. Passing a non-DLMS object raises `TypeError` |
| `method` | `int` | `None` | **Used only when `type=Execute`** (required, and cannot be 0). The **number of the target object method**, for example `1`=remote_disconnect (disconnect) and `2`=remote_reconnect (restore) in DisconnectControl. The exact meaning of the number depends on the target object class |
| `attribute` | `int` | `None` | **Used only when `type=Write`** (required, and cannot be 0). The **attribute number of the target object**, for example `2`=value (current value) in Register. During execution, the value of `parameter` is written into this attribute |
| `parameter` | `int \| bool` | `None` | Data carried by the action: for **Write** it is the new value to be written into the attribute; for **Execute** it is the parameter passed to the method call. Optional; if not passed, the action carries no data. Only `int` (automatically converted to int8/int16/int32 according to the value) and `bool` are supported; other types raise `TypeError` |

` ScriptAction types`

| Type | Value | Description |
|------|----|------|
| `ScriptAction.Write` | `1` | Set the specified attribute of the target object to the given value |
| `ScriptAction.Execute` | `2` | Invoke the specified method of the target object |


```python
import dlms

tariff_reg  = dlms.Register("1.0.1.8.0.255", default_value=0)
tariff_reg1  = dlms.Register("1.0.1.8.0.255", default_value=0)
disconnect  = dlms.DisconnectControl("0.0.2.0.0.255")
disconnect1  = dlms.DisconnectControl("0.0.2.0.0.255")

script_table = dlms.ScriptTable("0.0.10.0.106.255")

action_a = dlms.ScriptAction(
    type=dlms.ScriptAction.Write,
    target=tariff_reg,
    attribute=2,
    parameter=2,          
)
action_b = dlms.ScriptAction(
    type=dlms.ScriptAction.Write,
    target=tariff_reg1,
    attribute=2,
    parameter=2,          
)

action_c = dlms.ScriptAction(
    type=dlms.ScriptAction.Execute,
    target=disconnect,
    method=2,
    parameter=0,
)

action_d = dlms.ScriptAction(
    type=dlms.ScriptAction.Execute,
    target=disconnect1,
    method=2,
    parameter=0,
)

script_table.add_script(id=3, actions=[action_a,action_c]) #Association group: ID 3 corresponds to action_a, action_c
script_table.add_script(id=2, actions=action_b)          #Association group: ID 2 corresponds to action_b
script_table.add_script(id=4, actions=action_d)          #Association group: ID 2 corresponds to action_b
print(script_table.get_scripts())                        # [3，2,4]
script_table.remove_script(3)                            #Remove association group: 3
print(script_table.get_scripts())                        # [2,4]

#Setting id 2 fails because 2 is not set to Execute, while 4 succeeds
script_table.execute_script(4)                           #True
```

`Python attributes at a glance`

| Attribute | Type | Writable | Description |
|------|------|:--:|------|
| `logical_name` | `bytes` | × | OBIS code (6 bytes) |
| `on_before_read` | `Callable` | √ | Pre-read hook (inherited from CosemObject) |
| `on_after_read` | `Callable` | √ | Post-read hook (inherited from CosemObject) |
| `on_before_write` | `Callable` | √ | Pre-write hook (inherited from CosemObject) |
| `on_after_write` | `Callable` | √ | Post-write hook (inherited from CosemObject) |
| `on_before_action` | `Callable` | √ | Pre-action hook (inherited from CosemObject) |
| `on_after_action` | `Callable` | √ | Post-action hook (inherited from CosemObject) |
| `access_dict` | `dict` | √ | Instance-level access control |

| Method | Description |
|------|------|
| `add_script(id, actions)` | Adds a script. `actions` can be a single `ScriptAction` or a list of `ScriptAction` |
| `get_scripts()` | Returns the list of configured script IDs |
| `remove_script(id)` | Deletes a script by ID; returns `True` on success |
| `execute_script(id)` | This interface must be executed within a callback; local calls are for testing only |
| `deinit()` | Releases C-side resources |

> `on_before_action` is triggered before a script is executed. Returning `False` prevents the entire script from executing; after returning `True`, the C layer iterates through all actions in order.
```python
import dlms
#This server example is for reference only and cannot run normally when a server and a client communicate and execute is triggered
script_table = dlms.ScriptTable("0.0.10.0.106.255")
# ... Add scripts 1, 2 and 99 ...

def handle_script_execute(self, event):
    script_id = event.parameters
    print("[ScriptTable] Python handler: Execute script ID {}".format(script_id))

    # Scenario 1: script 1 — log/validate and then hand it over to C for execution
    if script_id == 1:
        print("[ScriptTable] Preparing to close disconnect control...")
        return True          # Let it through; the C layer executes the actions in order

    # Scenario 2: script 99 — implemented purely in Python, not passed to C
    elif script_id == 99:
        print("[ScriptTable] Custom Python-only script")
        return False         # Prevent C from executing

    # Scenario 3: other scripts — allowed by default
    return True

script_table.on_before_action = handle_script_execute

#Client example
import dlms
client = dlms.Client(
    client_address=0x41,
    server_address=1,
    authentication=dlms.Authentication.HIGH,
    password=b"your_password",
)
client.connect(serial)

# Get the ScriptTable object
objs = client.get_objects()
st = next(o for o in objs if type(o).__name__ == "ScriptTable")

# Trigger script_id=1: send an Action-Request with method number 1 and parameter script_id
result = client.method(st, 1, 1)   # (object, method number=1 fixed, script_id)

```

---

### `ActivityCalendar`
A tiered tariff schedule table. It organizes scheduled script execution in a three-level "season → week → day" structure (its **COSEM ID=20**):

```
Season
 └── Week Profile
      └── Day Profile
           └── Timed action list: ((hour, min, sec), script_table, script_id)
```

The calendar uses a **dual active/passive** design: `active` (visible to clients) and `passive` (prebuilt in the background). Call `activate_passive_calendar()` to promote the passive version to active.

`Blue Book attributes`

| No. | Name | Type | Description |
|------|------|------|------|
| 1 | `logical_name` | octet-string(6) | OBIS code, read-only |
| 2 | `calendar_name_active` | visible-string | Name of the active calendar |
| 3–5 | (season / week / day template, active) | complex | COSEM complex structures, operated through Python methods |
| 6 | `calendar_name_passive` | visible-string | Name of the passive calendar |
| 7–9 | (season / week / day template, passive) | complex | COSEM complex structures, operated through Python methods |
| 10 | `activate_passive_calendar_time` | octet-string | Time when passive → active is triggered |

| Method | Description |
|------|------|
| `add_season_profile(season_name, start_time, week_name, passive=False)` | Adds a season. `start_time` is a `(month, day, hour)` triple |
| `add_week_profile(name, monday, tuesday, ..., sunday, passive=False)` | Adds a week profile, mapping each day to a `day_id` |
| `add_day_profile(day_id, actions, passive=False)` | Adds a day profile. `actions` is a list of `((hour, min, sec), script_table, script_id)` tuples |
| `get_season_profiles(passive=False)` | Gets the season list |
| `get_week_profiles(passive=False)` | Gets the week profile list |
| `get_day_profiles(passive=False)` | Gets the day profile list |
| `clear_profiles(passive=False)` | Clears all profiles |
| `copy_active_to_passive()` | Copies the active calendar to the passive one |
| `activate_passive_calendar()` | **Action 1**: promotes passive to active |
| `deinit()` | Releases C-side resources |

> All build methods modify the `passive` calendar by default (`passive=True`). After building, call `activate_passive_calendar()` to make it take effect.

```python
import dlms
from dlms import AccessMode, Authentication
st = dlms.ScriptTable("0.0.10.0.0.255")
st = dlms.ScriptTable("0.0.10.0.0.255")   # Prepare a ScriptTable for the timed actions to reference
r = dlms.Register("1.1.1.8.0.255",default_value=0)        # Target register to be written

st.add_script(id=1, actions=[dlms.ScriptAction(
    type=dlms.ScriptAction.Write, target=r, attribute=2, parameter=150
)])
st.add_script(id=2, actions=[dlms.ScriptAction(
    type=dlms.ScriptAction.Write, target=r, attribute=2, parameter=80
)])
cal = dlms.ActivityCalendar("0.0.13.0.0.255",
    access={2: (AccessMode.READ_WRITE, Authentication.LOW)})

# ── Attribute 1: logical_name ──
print(cal.logical_name)  # b'\x00\x00\r\x00\x00\xff'
# ── Attribute 2: calendar_name_active ──
cal.calendar_name_active = "Summer2026"
print(cal.calendar_name_active)         # "Summer2024"
# ── Attributes 3–5: season / week / day (active side)──
# Operate the active side directly through the add_* methods with passive=False
cal.add_day_profile(1, [((8, 0, 0), st, 1)], passive=False)
cal.add_week_profile("WorkWeek", monday=1, tuesday=1, wednesday=1,
                     thursday=1, friday=1, saturday=1, sunday=1,
                     passive=False)
cal.add_season_profile("Summer", (6, 1, 0), "WorkWeek", passive=False)

# Read the complete data of the active side
for s in cal.get_season_profiles(passive=False):
    print(s["name"], s["start_time"])   # Summer, (6, 1, ...)
for w in cal.get_week_profiles(passive=False):
    print(w["name"], w["monday"])       # WorkWeek, 1

# ── Attribute 6: calendar_name_passive ──
cal.calendar_name_passive = "Winter2026"
print(cal.calendar_name_passive)  # "Winter2024"

# ── Attributes 7–9: season / week / day (passive side)──
# passive=True is the default value and can be omitted
cal.add_day_profile(1, [((6, 0, 0), st, 1), ((22, 0, 0), st, 2)])
cal.add_week_profile("AllWeek", monday=1, tuesday=1, wednesday=1,
                     thursday=1, friday=1, saturday=1, sunday=1)
cal.add_season_profile("Winter", (1, 1, 0), "AllWeek")
# Traverse the passive profiles (passive=True by default)
for d in cal.get_day_profiles():
    for a in d["actions"]:
        print(a["time"], a["selector"])  # (6,0,0) 1  /  (22,0,0) 2

# ── Attribute 10: activate_passive_calendar ─
cal.activate_passive_calendar()       # passive → active
```

`Constructor`

```python
ActivityCalendar(logical_name: str, calendar_name_active: str = "",
                 calendar_name_passive: str = "", access: dict = None)
```

| Parameter | Type | Default | Description |
|------|------|--------|------|
| `logical_name` | `str` | Required | OBIS code string, such as `"0.0.13.0.0.255"` |
| `calendar_name_active` | `str` | `""` | Name of the active calendar |
| `calendar_name_passive` | `str` | `""` | Name of the passive calendar |
| `access` | `dict` | `None` | Instance-level permissions, in the format `{attr_index: (AccessMode, Authentication)}` |

`Wildcard`

| Constant | Value | Description |
|------|----|------|
| `dlms.ANY` | `-1` | Means "any" in time fields, for example `(ANY, ANY, ANY, 8, 0, 0)` means "8:00 every day" |

```python
import dlms
from dlms import AccessMode, Authentication

cal = dlms.ActivityCalendar("0.0.13.0.0.255",
    calendar_name_active="SummerRates",
    calendar_name_passive="WinterRates",
    access={2: (AccessMode.READ, Authentication.NONE)})

```
`Python attributes at a glance`

| Attribute | Type | Writable | Description |
|------|------|:--:|------|
| `logical_name` | `bytes` | × | OBIS code (6 bytes) |
| `calendar_name_active` | `str` | √ | Name of the active calendar |
| `calendar_name_passive` | `str` | √ | Name of the passive calendar |
| `on_before_read` | `Callable` | √ | Pre-read hook (inherited from CosemObject) |
| `on_after_read` | `Callable` | √ | Post-read hook (inherited from CosemObject) |
| `on_before_write` | `Callable` | √ | Pre-write hook (inherited from CosemObject) |
| `on_after_write` | `Callable` | √ | Post-write hook (inherited from CosemObject) |
| `on_before_action` | `Callable` | √ | Pre-action hook (inherited from CosemObject) |
| `on_after_action` | `Callable` | √ | Post-action hook (inherited from CosemObject) |
| `access_dict` | `dict` | √ | Instance-level access control |

`Access control`

```python
import dlms
cal = dlms.ActivityCalendar("0.0.13.0.0.255",
    calendar_name_active="SummerRates",
    calendar_name_passive="WinterRates",
    access={2: (dlms.AccessMode.READ, dlms.Authentication.NONE)})

# Or modify it afterwards
cal.access_dict = {2: (dlms.AccessMode.READ_WRITE, dlms.Authentication.HIGH)}
```

`Typical use cases`

| Scenario | Example |
|------|------|
| Tiered tariff | Peak/off-peak time-of-use and seasonal switching |


---
### `SingleActionSchedule`
A one-shot timed script scheduler (its **COSEM ID=22**). It triggers the execution of a certain script in a `ScriptTable` at the specified date/time combination. The wildcard `dlms.ANY` is supported; the C layer automatically matches the current time against the `execution_times` list and, on a match, calls the corresponding `(ScriptTable, selector)`.

`Blue Book attributes`

| No. | Name | Type | Description |
|------|------|------|------|
| 1 | `logical_name` | octet-string(6) | OBIS code, read-only |
| 2 | `executed_script` | STRUCT | The `(ScriptTable, selector)` tuple to be executed; on **read**: a `("A.B.C.D.E.F", int)` tuple |
| 3 | `execution_type` | enum | Execution type, currently fixed to `1` (Type 1: matched by date/time expression) |
| 4 | `execution_times` | ARRAY of STRUCT | Readable and writable; a list of time tuples (6- or 7-tuples; reads always return 7-tuples) |

`Constructor`

```python
SingleActionSchedule(logical_name: str, executed_script: tuple = None,
                     execution_type: int = 1, execution_times: list = None,
                     access: dict = None)
```

| Parameter | Type | Default | Description |
|------|------|--------|------|
| `logical_name` | `str` | Required | OBIS code string, such as `"0.0.15.0.1.255"` |
| `executed_script` | `tuple` | `None` | `(script_table_instance, script_id)` pair |
| `execution_type` | `int` | `1` | Execution type, default `1` (Type 1: date/time expression) |
| `execution_times` | `list` | `None` | List of time expressions, each a 6- or 7-tuple; `-1` means wildcard |
| `access` | `dict` | `None` | Instance-level permissions, in the format `{attr_index: (AccessMode, Authentication)}` |

`Execution time expression`

```python
(year, month, day, hour, minute, second[, day_of_week])
```

| Position | Field | Range | Description |
|------|------|------|------|
| 0 | `year` | Any integer / `ANY` | Year |
| 1 | `month` | 1–12 / `ANY` | Month |
| 2 | `day` | 1–31 / `ANY` | Day |
| 3 | `hour` | 0–23 / `ANY` | Hour |
| 4 | `minute` | 0–59 / `ANY` | Minute |
| 5 | `second` | 0–59 / `ANY` | Second |
| 6 | `day_of_week` | 0–7 / `ANY` | 1 is Monday and 7 is Sunday; ANY (-1) means any weekday |

> Use `dlms.ANY` (value `-1`) in any position to mean a wildcard, for example `(ANY, ANY, ANY, 2, 0, 0, ANY)` = 02:00:00 every day. A 6-tuple (with `day_of_week` omitted) is equivalent to a 7-tuple with `-1` appended at the end. `dlms.ANY` = `-1`.
```python
import dlms
from dlms import AccessMode, Authentication

A = dlms.ANY

# Prepare the script
st = dlms.ScriptTable("0.0.10.0.0.255")
r1 = dlms.Register("1.1.1.8.0.255",0)
r2 = dlms.Register("1.1.2.8.0.255",0)
st.add_script(id=1, actions=[dlms.ScriptAction(
    type=dlms.ScriptAction.Write, target=r1, attribute=2, parameter=150
)])
st.add_script(id=2, actions=[dlms.ScriptAction(
    type=dlms.ScriptAction.Write, target=r2, attribute=2, parameter=80
)])

#Form 1:
# sas = dlms.SingleActionSchedule("0.0.15.0.1.255",
#     executed_script=(st, 1),
#     execution_times=[(dlms.ANY, dlms.ANY, dlms.ANY, 2, 0, 0, dlms.ANY)],
#     access={2: (AccessMode.READ_WRITE, Authentication.HIGH)})

#Form 2 (mainly introduces the attributes):
# ── Attribute 1: logical_name ──
sas = dlms.SingleActionSchedule("0.0.15.0.0.255")
# Read-only; returns the 6-byte OBIS code
print(sas.logical_name)  # b'\x00\x00\x0f\x00\x00\xff'

# ── Attribute 2: executed_script ──
# Write: (ScriptTable, selector=script_id)
sas.executed_script = (st, 1)
# Read: returns (string, int) — note that it is not (object, int)!
print(sas.executed_script)  # ("0.0.10.0.0.255", 1)

# ── Attribute 3: execution_type ──
print(sas.execution_type)  # 1（TYPE1）
sas.execution_type = 1     # writable

# ── Attribute 4: execution_times ──
# Write: supports multiple 6-tuples (dow omitted, automatically filled with -1) or 7-tuples
sas.execution_times = [
    (A, A, A, 2, 0, 0),           # 6-tuple: 02:00:00 every day
    (A, A, A, 12, 0, 0, -1),      # 7-tuple: 12:00:00 every day, weekday ignored
    (2026, 1, 1, 0, 0, 0, -1),    # One-off: 2026-01-01 00:00:00
    (A, A, A, 8, 0, 0, 1),        # 08:00:00 every Monday
]

# Read: always returns 7-tuples
for t in sas.execution_times:
    print(t)  # (2020, 1, 1, 2, 0, 0, -1), ...

# Append a time (read → modify the list → write back)
times = sas.execution_times
times.append((A, A, A, 18, 0, 0))  # Append 18:00 every day
sas.execution_times = times

# ── Hooks (inherited from CosemObject)──
def on_before_write(sender, attr_index, value, context):
    print(f"Write to attr {attr_index}: {value}")
    return dlms.DLMSEvent.ALLOW

sas.on_before_write = on_before_write

```
`Python attributes at a glance`

| Attribute | Type | Writable | Description |
|------|------|:--:|------|
| `logical_name` | `bytes` | × | OBIS code (6 bytes) |
| `executed_script` | `tuple` | √ | `(script_table, script_id)` script to be executed |
| `execution_type` | `int` | √ | Execution type, fixed to `1` |
| `execution_times` | `list` | √ | List of execution time expressions |
| `on_before_read` | `Callable` | √ | Pre-read hook (inherited from CosemObject) |
| `on_after_read` | `Callable` | √ | Post-read hook (inherited from CosemObject) |
| `on_before_write` | `Callable` | √ | Pre-write hook (inherited from CosemObject) |
| `on_after_write` | `Callable` | √ | Post-write hook (inherited from CosemObject) |
| `on_before_action` | `Callable` | √ | Pre-action hook (inherited from CosemObject) |
| `on_after_action` | `Callable` | √ | Post-action hook (inherited from CosemObject) |
| `access_dict` | `dict` | √ | Instance-level access control |

`Methods`

| Method | Description |
|------|------|
| `deinit()` | Releases C-side resources |

`Access control`

```python
import dlms
schedule = dlms.SingleActionSchedule("0.0.15.0.1.255",
    executed_script=(script_table, 1),
    execution_times=[(dlms.ANY, dlms.ANY, dlms.ANY, 2, 0, 0, dlms.ANY)],
    access={2: (dlms.AccessMode.READ_WRITE, dlms.Authentication.HIGH)})

# Or modify it afterwards
schedule.access_dict = {2: (dlms.AccessMode.READ_WRITE, dlms.Authentication.HIGH)}
```

`Typical use cases`

| Scenario | Example |
|------|------|
| Execute the meter reading script at 2:00 every day | `execution_times=[(ANY, ANY, ANY, 2, 0, 0, ANY)]` |
| Execute the settlement script at 0:00 on the 1st of every month | `execution_times=[(ANY, 1, 1, 0, 0, 0, ANY)]` |
| Report the weekly report at 8:00 every Monday | `execution_times=[(ANY, ANY, ANY, 8, 0, 0, 1)]` |
---

### `RegisterMonitor`
A threshold monitor (its **COSEM ID=21**). It monitors the value of a certain attribute of a DLMS object and automatically triggers a `ScriptTable` script when the value crosses a preset threshold. A background thread in the C layer polls once per second; call `server.monitor()` to check immediately.

`Blue Book attributes`

| No. | Name | Type | Description |
|------|------|------|------|
| 1 | `logical_name` | octet-string(6) | OBIS code, read-only |
| 2 | `thresholds` | ARRAY of int | Threshold list, sorted from low to high |
| 3 | `monitored_value` | STRUCT | The monitored `(dlms_object, attribute_index)` |
| 4 | `actions` | ARRAY of STRUCT | One "up"/"down" action script pair for each threshold|

> **RegisterMonitor has no COSEM action methods** and does not trigger `on_before_action` / `on_after_action`.

`Constructor`

```python
RegisterMonitor(logical_name: str, access: dict = None)
```

| Parameter | Type | Default | Description |
|------|------|--------|------|
| `logical_name` | `str` | Required | OBIS code string, such as `"0.0.16.1.0.255"` |
| `access` | `dict` | `None` | Instance-level permissions, in the format `{attr_index: (AccessMode, Authentication)}` |
```python
import dlms
from dlms import AccessMode, Authentication

reg = dlms.Register("1.0.1.8.0.255",0)
st = dlms.ScriptTable("0.0.10.0.0.255")
r_relay = dlms.Register("1.1.1.8.0.255",0)

st.add_script(id=1, actions=[dlms.ScriptAction(
    type=dlms.ScriptAction.Write, target=r_relay, attribute=2, parameter=1
)])
st.add_script(id=2, actions=[dlms.ScriptAction(
    type=dlms.ScriptAction.Write, target=r_relay, attribute=2, parameter=0
)])

rm = dlms.RegisterMonitor(
    "0.0.16.1.0.255",
    access={2: (AccessMode.READ_WRITE, Authentication.HIGH)})

# ── Attribute 2: thresholds ──
# Writing automatically synchronizes lastValues (an internal array); int and float are supported
rm.thresholds = [1000, 5000, 10000]
print(rm.thresholds)  # [1000, 5000, 10000]
# ── Attribute 3: monitored_value ──
rm.monitored_value = (reg, reg.idx('value')) 
print(rm.monitored_value)      # (<Register ...>, 2)

# ── Attribute 4: actions ──
# The length must match thresholds; down can be set to None
rm.thresholds = [1000, 5000]
rm.actions = [
    {"up": (st, 1), "down": (st, 2)},   # Threshold 1000: bidirectional actions
    {"up": (st, 1), "down": None},      # Threshold 5000: up action only
]
# Key step: only after being registered to a server can find_python_object_by_c_ptr work
# Without server registration, the return values are (None, 1), (None, 2), (None, 1), (None, 0)
for a in rm.actions:
    print(a["up"], a["down"])  # (<ScriptTable...>, 1) , (<ScriptTable...>, 2)

# ── Hooks ──
def on_before_read(sender, attr_index, context):
    if attr_index == 3:
        print("About to read monitored_value")
    return dlms.DLMSEvent.ALLOW

rm.on_before_read = on_before_read

```
`Python attributes at a glance`

| Attribute | Type | Writable | Description |
|------|------|:--:|------|
| `logical_name` | `bytes` | × | OBIS code (6 bytes) |
| `thresholds` | `list[int \| float]` | √ | Threshold list, sorted from low to high |
| `monitored_value` | `tuple \| None` | √ | The monitored target `(dlms_object, attribute_index)` |
| `actions` | `list[dict]` | √ | One entry per threshold; the `"up"`/`"down"` keys correspond to `(ScriptTable, selector)` or `None` |
| `on_before_read` | `Callable` | √ | Pre-read hook (inherited from CosemObject) |
| `on_after_read` | `Callable` | √ | Post-read hook (inherited from CosemObject) |
| `on_before_write` | `Callable` | √ | Pre-write hook (inherited from CosemObject) |
| `on_after_write` | `Callable` | √ | Post-write hook (inherited from CosemObject) |
| `access_dict` | `dict` | √ | Instance-level access control |

`Methods`

| Method | Description |
|------|------|
| `deinit()` | Releases C-side resources |

`How it works`

```
After server.run() starts, a background thread polls once per second:
  monitored_value → current value = reg.value
  compare with the thresholds list → find the interval it falls in
  if a threshold is crossed → trigger the corresponding "up" or "down" script

server.monitor()  → trigger a check immediately (without waiting for the next second)
```

`actions format`

```python
#For explanation only; the program is incomplete
rm.actions = [
    {"up": (script_table, 1), "down": (script_table, 2)},   # Actions for threshold 1
    {"up": (script_table, 3), "down": None},                 # Threshold 2 has only an up action
]
# "up"   → triggered when the value crosses this threshold from below
# "down" → triggered when the value crosses this threshold from above
# None   → no action is triggered in this direction
```

`Access control`

```python
import dlms
rm = dlms.RegisterMonitor("0.0.16.1.0.255",
    access={2: (dlms.AccessMode.READ_WRITE, dlms.Authentication.HIGH)})

# Or modify it afterwards
rm.access_dict = {2: (dlms.AccessMode.READ_WRITE, dlms.Authentication.HIGH)}
```

`Typical use cases`

| Scenario | Example |
|------|------|
| Low-battery alarm + overload power cutoff | `thresholds = [1000, 50000]`, alarm below 1000 / power cutoff above 50000 |
| Arrears trip (single threshold) | `thresholds = [0]`, disconnect when the balance crosses 0 downward |
| Multi-level tariff switching | `thresholds = [1000, 5000, 10000]`, each threshold triggers a different tariff script |
---
### `PushSetup`
A data push controller (its **COSEM ID=40**). It defines "what data to push, to which address, and within which time window". The C layer serializes the current values of all objects in `objectList` into a DLMS `DATA-NOTIFICATION` PDU; on the Python side, `generate_pdu()` obtains the bytes and you choose how to transmit them.

`Blue Book attributes`

| No. | Name | Type | Description |
|------|------|------|------|
| 1 | `logical_name` | octet-string(6) | OBIS code, read-only |
| 2 | `objectList` | ARRAY of STRUCT | List of data items to be pushed |
| 3 | `destination` | visible-string | Target address, in the `"ip:port"` format |
| 4 | `communicationWindow` | ARRAY of STRUCT | List of push time windows |
| 5 | `randomisationStartInterval` | uint16 | Random delay interval (seconds), preventing multiple devices from pushing at the same time |
| 6 | `retries` | uint8 | Number of retries |
| 7 | `retryDelay` | uint32 | Retry interval (seconds) |

```python
import dlms
from dlms import AccessMode, Authentication
A = dlms.ANY

# ── Prepare the objects ──
reg = dlms.Register("1.0.1.8.0.255", 12345)
clock = dlms.Clock("0.0.1.0.0.255")

ps = dlms.PushSetup("0.0.25.9.0.255")

# ── Attribute 1: logical_name ──
print(ps.logical_name)  # b'\x00\x00\x19\t\x00\xff'

# ── Attribute 2: objectList ──
ps.objectList = [reg, (clock, 2, 0)]  # Mixed format
# It must be registered to a server before it outputs (<Register...>, 2, 0), (<Clock...>, 2, 0)
# Otherwise it outputs (None, 2, 0), (None, 2, 0)
# Without a server, py_obj is None (C→Python reverse lookup requires a registry),
# but attr_idx/data_idx are always correct, which does not affect C-layer data. This example only shows how the attributes are used
for item in ps.objectList:
    print(item) 

# ── Attribute 3: destination ──
ps.destination = "10.0.0.1:4059"
print(ps.destination)  # "10.0.0.1:4059"

# ── Attribute 4: communicationWindow ──
ps.communicationWindow = [
    [(-1, -1, -1,  8, 0, 0), (-1, -1, -1, 20, 0, 0)],
]

# ── Attributes 5/6/7 ──
# Scenario 1: relaxed (poor signal, long retries allowed)
ps.randomisationStartInterval = 10   # Random delay of at most 10s
ps.retries = 5                        # Retry at most 5 times
ps.retryDelay = 120                   # 2 minutes between retries
# Total upper bound ≈ 10 + 5×(120+send_time) ≈ 10 minutes

# Scenario 2: compact (good signal, give up quickly on failure)
ps.randomisationStartInterval = 1    # Delay of at most 1s
ps.retries = 1                        # Retry only once
ps.retryDelay = 10                    # Retry after 10s
# Total upper bound ≈ 1 + 1×(10+send_time) ≈ 11 seconds

# Scenario 3: no retry (the data does not matter and can be lost)
ps.retries = 0                        # No retry
# randomisationStartInterval still takes effect

# ── generate_pdu() ──
# Serialize all object values after triggering the on_before_read hook
def on_before_read(sender, attr_index, context):
    print("PushSetup reading attr {}".format(attr_index))
    return dlms.DLMSEvent.ALLOW

ps.on_before_read = on_before_read
# pdu = ps.generate_pdu()  # Returns bytes, which can be sent with socket.send(pdu)

# ── Push action hooks ──
def on_push_action(sender, event):
    if event.index == 1:
        pdu = sender.generate_pdu()
        # mobile_conn.send(pdu)  ← Transmission on the Python side
        print("Pushed {} bytes".format(len(pdu)))
        return True

ps.on_before_action = on_push_action

# ── Cleanup ──
ps.deinit(ps)   # dest[1] bug; self must be passed manually
reg.deinit(reg)
clock.deinit(clock)
```

`Constructor`

```python
PushSetup(logical_name: str, objectList: list = None, destination: str = None,
          retries: int = 3, retryDelay: int = 60,
          randomisationStartInterval: int = 0,
          communicationWindow: list = None)
```
```python
import dlms
A = dlms.ANY

# Prepare the objects to be pushed
reg = dlms.Register("1.0.1.8.0.255", 0)
clock = dlms.Clock("0.0.1.0.0.255")

# Create PushSetup
ps = dlms.PushSetup(
    "0.0.25.9.0.255",
    objectList=[(reg, 2, 0), (clock, 2, 0)],
    destination="192.168.1.100:4059",
    retries=3,
    retryDelay=60,
    randomisationStartInterval=5,
)
# Set the communication window
ps.communicationWindow = [
    [(-1, -1, -1,  9, 0, 0), (-1, -1, -1, 12, 0, 0)],
    [(-1, -1, -1, 14, 0, 0), (-1, -1, -1, 17, 0, 0)],
]
```

| Parameter | Type | Default | Description |
|------|------|--------|------|
| `logical_name` | `str` | Required | OBIS code string, such as `"0.0.25.9.0.255"` |
| `objectList` | `list` | `None` | Data items to be pushed, each an `(obj, attr_idx, data_idx)` triple |
| `destination` | `str` | `None` | Target address, in the `"ip:port"` format |
| `retries` | `int` | `3` | Number of retries after a failed push |
| `retryDelay` | `int` | `60` | Retry interval (seconds) |
| `randomisationStartInterval` | `int` | `0` | Random delay interval (seconds), avoiding concentrated pushes from multiple devices |
| `communicationWindow` | `list` | `None` | Allowed push time windows, `[[start_tuple, end_tuple], ...]` |

`Python attributes at a glance`

| Attribute | Type | Writable | Description |
|------|------|:--:|------|
| `logical_name` | `bytes` | × | OBIS code (6 bytes) |
| `objectList` | `list` | √ | List of `(obj, attr_idx, data_idx)` triples |
| `destination` | `str` | √ | Target `"ip:port"` address |
| `retries` | `int` | √ | Number of retries |
| `retryDelay` | `int` | √ | Retry interval (seconds) |
| `randomisationStartInterval` | `int` | √ | Random delay interval (seconds) |
| `communicationWindow` | `list` | √ | Push time windows `[[start, end], ...]` |
| `on_before_read` | `Callable` | √ | Pre-read hook (inherited from CosemObject) |
| `on_after_read` | `Callable` | √ | Post-read hook (inherited from CosemObject) |
| `on_before_write` | `Callable` | √ | Pre-write hook (inherited from CosemObject) |
| `on_after_write` | `Callable` | √ | Post-write hook (inherited from CosemObject) |
| `on_before_action` | `Callable` | √ | Pre-action hook (inherited from CosemObject) |
| `on_after_action` | `Callable` | √ | Post-action hook (inherited from CosemObject) |
| `access_dict` | `dict` | √ | Instance-level access control |

`Methods`

| Method | Description |
|------|------|
| `generate_pdu()` | Encodes the current attribute values into a DLMS DATA-NOTIFICATION PDU and returns `bytes` |
| `deinit()` | Releases C-side resources |

`Push generation flow`

```
The client invokes COSEM method 1 (push)
        │
        ▼
on_before_action(self, event)  ← your handler
        │
        ├── self.generate_pdu() →  bytes（DATA-NOTIFICATION PDU）
        │
        └── mobile_conn.send(pdu) → sent out through relay UDP
```

**`generate_pdu()` does 3 things:**
1. Read the current attribute values of all objects in `objectList`
2. Serialize them in the DLMS structure format
3. Wrap them into a DATA-NOTIFICATION command and return `bytes`

**Your handler is only responsible for transmission:** call `generate_pdu()` to get the data → `mobile_conn.send(pdu)` to send it out.
`Access control`

```python
# ⚠️ The access parameter is not supported at construction
ps = dlms.PushSetup("0.0.25.9.0.255",
    objectList=[(reg, 2, 0)],
    destination="192.168.1.100:4059")

# Global default access control (recommended)
dlms.set_default_access(dlms.PushSetup, {
    dlms.Authentication.NONE: {
        2: dlms.AccessMode.READ,
        3: dlms.AccessMode.READ,
        4: dlms.AccessMode.READ,
    },
})
```
`Typical use cases`

| Scenario | Example |
|------|------|
| Periodically report energy and time | `objectList=[(reg, 2, 0), (clock, 2, 0)]`, `destination="203.0.113.1:4060"` |
| Push only during the daytime | `communicationWindow=[[(-1,-1,-1,6,0,0), (-1,-1,-1,22,0,0)]]` |
| Proactive alarm push | `objectList=[(event_code, 2, 0)]`, `retries=5` |
---

### `GsmDiagnostic`
A cellular network real-time diagnostic object. DLMS clients can remotely read the device connection status. Call `update()` to refresh all fields from the QuecPython `net` module; together with `on_before_read`, fields can be refreshed automatically before every client read. Its **COSEM ID=47, OBIS 0.0.25.6.0.255**.

`Blue Book attributes`

| No. | Name | Type | Description |
|------|------|------|------|
| 1 | `logical_name` | octet-string(6) | OBIS code, read-only |
| 2 | `operator_name` | visible-string | Operator name, such as `"A1 Srbija"`, or `None` when unavailable |
| 3 | `status` | enum | Network registration status (⏩ VOLATILE) |
| 4 | `circuit_switch_status` | enum | Circuit-switched connection status (⏩ VOLATILE) |
| 5 | `packet_switch_status` | enum | Data technology type (⏩ VOLATILE) |
| 6 | `cell_info` | STRUCT | Detailed serving cell information (⏩ COMPLEX + VOLATILE) |
| 7 | `adjacentCells` | array | Read-only; `adjacent_cells` returns a copy of the `AdjacentCell` list |
| 8 | `captureTime` | octet-string | Stored on the C side, but no getter is exposed to Python |

> The constructor has only one parameter, `logical_name`, and no `access` parameter.

`Constructor`

```python
GsmDiagnostic(logical_name: str)
```

| Parameter | Type | Default | Description |
|------|------|--------|------|
| `logical_name` | `str` | Required | OBIS code string, such as `"0.0.25.6.0.255"` |

```python
import dlms

gsm = dlms.GsmDiagnostic("0.0.25.6.0.255")

# ── Attribute 1: logical_name ──
print(gsm.logical_name)  # b'\x00\x00\x19\x06\x00\xff'

# ── Attribute 2: operator_name ──
gsm.operator_name = "China Mobile"
print(gsm.operator_name)  # "China Mobile"

# ── Attribute 3: status ──
print(gsm.status)  # 4 (UNKNOWN by default initially)
gsm.status = 1      # Manually set to HOME

# ── Attributes 4/5: CS/PS status ──
print(gsm.circuit_switch_status, gsm.packet_switch_status)  # 0, 0

# ── update (requires the modem to be online)──
gsm.update()
print(gsm.operator_name)         # Actual operator
print(gsm.status)                # Actual registration status
print(gsm.packet_switch_status)  # 1=GPRS / 5=LTE

# ── Attribute 6: cell_info (read-only, a new copy on each access)──
ci = gsm.cell_info
print(ci.cell_id, ci.location_id, ci.signal_quality)
print(ci.mobile_country_code, ci.mobile_network_code)

# ── Attribute 7: adjacent_cells (read-only)──
print(gsm.adjacent_cells_count)
for adj in gsm.adjacent_cells:
    print("  cell=%d, signal=%d" % (adj.cell_id, adj.signal_quality))

# ── Legacy shortcut attributes ──
print(gsm.cell_id, gsm.signal_quality)  # Same as ci.cell_id, ci.signal_quality
gsm.signal_quality = -75                # The embedded structure can be written directly

# ── Hooks: refresh automatically before reading ──
def on_before_read(sender, attr_index, context):
    if attr_index == 3:  # Before status is read
        sender.update()
    return dlms.DLMSEvent.ALLOW

gsm.on_before_read = on_before_read

```
`Python attributes at a glance`

| Attribute | Type | Writable | Description |
|------|------|:--:|------|
| `logical_name` | `bytes` | × | OBIS code (6 bytes) |
| `operator_name` | `str\|None` | √ | Operator name, filled in automatically by `update()` |
| `status` | `int` | √ | Registration status: 0=not registered, 1=home, 2=searching, 3=denied, 4=unknown, 5=roaming |
| `circuit_switch_status` | `int` | √ | CS domain status: 0=inactive, 1=active, 2=unknown |
| `packet_switch_status` | `int` | √ | PS domain technology: 0=inactive, 1=GPRS, 5=LTE… (`update()` determines it automatically from the serving cell) |
| `cell_info` | `GsmCellInfo` | × | **Read-only**; each read creates a new copy via `m_new_obj` + `memcpy` |
| `adjacent_cells` | `list[AdjacentCell]` | × | **Read-only**; each read creates a new copy of the list |
| `adjacent_cells_count` | `int` | × | **Read-only**; total number of adjacent cells |
| `cell_id` | `int` | √ | **Legacy**: equivalent to `cell_info.cell_id`; reads/writes the embedded `cellInfo.cellId` directly |
| `location_id` | `int` | √ | **Legacy**: equivalent to `cell_info.location_id` |
| `signal_quality` | `int` | √ | **Legacy**: equivalent to `cell_info.signal_quality` |
| `ber` | `int` | √ | **Legacy**: equivalent to `cell_info.ber` |
| `mobile_country_code` | `int` | √ | **Legacy**: equivalent to `cell_info.mobile_country_code` |
| `mobile_network_code` | `int` | √ | **Legacy**: equivalent to `cell_info.mobile_network_code` |
| `channel_number` | `int` | √ | **Legacy**: equivalent to `cell_info.channel_number` |
| `on_before_read` | `Callable` | √ | Pre-read hook (inherited from CosemObject) |
| `on_after_read` | `Callable` | √ | Post-read hook |
| `on_before_write` | `Callable` | √ | Pre-write hook |
| `on_after_write` | `Callable` | √ | Post-write hook |
| `access_dict` | `dict` | √ | Inherited from CosemObject; cannot be passed in at construction |

> **Legacy attributes**: the 7 fields such as `cell_id` and `location_id` are mapped directly to the embedded `gxGSMCellInfo` structure, acting as shortcuts equivalent to `cell_info.xxx`. They are retained for backward compatibility.

`Registration status constants (`status`)`

| Value | Constant | Description |
|----|------|------|
| `0` | NOT_REGISTERED | Not registered to any network |
| `1` | HOME_NETWORK | Registered to the home network |
| `2` | SEARCHING | Searching for a network |
| `3` | DENIED | Registration denied |
| `4` | UNKNOWN | Status unknown |
| `5` | ROAMING | Roaming |

`Data technology constants (`packet_switch_status`)`

| Value | Description |
|----|------|
| `0` | INACTIVE |
| `1` | GPRS |
| `2` | EGPRS |
| `3` | UMTS |
| `4` | HSDPA |
| `5` | LTE |

| Method | Description |
|------|------|
| `update()` | Calls the QuecPython `net` module (`net.getCellInfo()` / `net.getSignal()` / `net.operatorName()` / `net.getState()`) to refresh all attributes. When the network is unavailable, it only prints a warning and raises no exception |

`GsmCellInfo — Serving cell details`

| Attribute | Type | Description |
|------|------|------|
| `cell_id` | `int` | Cell identity (CID) |
| `location_id` | `int` | Location area code (LAC) or tracking area code (TAC for LTE) |
| `signal_quality` | `int` | Received signal strength (dBm, usually negative) |
| `ber` | `int` | Bit error rate level (0–7, GSM 05.08) |
| `mobile_country_code` | `int` | Mobile country code (MCC, for example 220 for Serbia) |
| `mobile_network_code` | `int` | Mobile network code (MNC) |
| `channel_number` | `int` | ARFCN / UARFCN / EARFCN |

`AdjacentCell — Adjacent cell`

| Attribute | Type | Description |
|------|------|------|
| `cell_id` | `int` | Adjacent cell identity |
| `signal_quality` | `int` | Received signal strength (dBm) |

> `GsmDiagnostic` also exposes the legacy shortcut attributes (`cell_id`, `location_id`, `signal_quality`, `ber`, `mobile_country_code`, `mobile_network_code`, `channel_number`), which map directly to the same-named fields of `cell_info`.

`Access control`

```python
import dlms
from dlms import AccessMode, Authentication

gsm = dlms.GsmDiagnostic("0.0.25.6.0.255")

dlms.set_default_access(dlms.GsmDiagnostic, {
    dlms.Authentication.NONE: {
        2: dlms.AccessMode.READ,  # operator_name
        3: dlms.AccessMode.READ,  # status
        4: dlms.AccessMode.READ,  # circuit_switch_status
        5: dlms.AccessMode.READ,  # packet_switch_status
        6: dlms.AccessMode.READ,  # cell_info
    },
})
```
`Typical use cases`

| Scenario | Example |
|------|------|
| Remote diagnosis of signal strength | `gsm.update(); print(gsm.cell_info.signal_quality)` |
| Check whether the device is on the home network | `if gsm.status == 1: print("Home")` |
| Scan the number of adjacent cells | `print(gsm.adjacent_cells_count)` |
---

### `SecuritySetup`
The DLMS security configuration object (its **COSEM ID=64**). It defines the server-side security policy, cipher suite, system title, keys and certificates. Each `AssociationLogicalName` / `AssociationShortName` can reference a SecuritySetup instance through the `security_setup` attribute, binding an independent security configuration to each logical device.

> **Initialization side effect**: after `bb_init`, the constructor checks the global `SERVER_SYSTEM_TITLE[8]` array and automatically sets `serverSystemTitle` if it is not empty. Writing `server_system_title` also updates `serverSettings.base.cipher.systemTitle` (the value actually used by the C-layer encryption engine) in sync.

`Blue Book attributes`

| No. | Name | Type | Description |
|------|------|------|------|
| 1 | `logical_name` | octet-string(6) | OBIS code, read-only |
| 2 | `server_system_title` | octet-string(8) | Server system title (8 bytes) |
| 3 | `client_system_title` | octet-string(8) | Client system title (8 bytes) |
| 4 | `security_policy` | enum | Security policy (see the SecurityPolicy table) |
| 5 | `security_suite` | enum | Security suite version (0/1/2) |
| 6 | `certificates` | ARRAY of STRUCT | Certificate list (⏩ COMPLEX) |
| 7 | `min_invocation_counter` | uint32 | Minimum invocation counter |
| 8 | `gak` | octet-string | Global authentication key (16 or 32 bytes) |
| 9 | `guek` | octet-string | Global unicast encryption key (Block Cipher Key, 16 or 32 bytes) |
| 10 | `gbek` | octet-string | Global broadcast encryption key |

> The constructor has only one parameter, `logical_name`, and no `access` parameter.

`Constructor`

```python
SecuritySetup(logical_name: str)
```

| Parameter | Type | Description |
|------|------|------|
| `logical_name` | `str` | OBIS code string, such as `"0.0.43.0.1.255"` |

`Related enumeration types`

`SecurityPolicy` — defines the message-level security protection policy (`dlms.SecurityPolicy.XXX`):

| Constant | Value | Description |
|------|:--:|------|
| `SecurityPolicy.NOTHING` | `0` | No protection |
| `SecurityPolicy.AUTHENTICATED` | `1` | Authentication only (Suite V0) |
| `SecurityPolicy.ENCRYPTED` | `2` | Encryption only (Suite V0) |
| `SecurityPolicy.AUTHENTICATED_ENCRYPTED` | `3` | Authentication + encryption (Suite V0; used by HighGMac for pre-established associations) |
| `SecurityPolicy.AUTHENTICATED_REQUEST` | `0x4` | Request authentication (Suite V1) |
| `SecurityPolicy.ENCRYPTED_REQUEST` | `0x8` | Request encryption (Suite V1) |
| `SecurityPolicy.DIGITALLY_SIGNED_REQUEST` | `0x10` | Request signing (Suite V1) |
| `SecurityPolicy.AUTHENTICATED_RESPONSE` | `0x20` | Response authentication (Suite V1) |
| `SecurityPolicy.ENCRYPTED_RESPONSE` | `0x40` | Response encryption (Suite V1) |
| `SecurityPolicy.DIGITALLY_SIGNED_RESPONSE` | `0x80` | Response signing (Suite V1) |

> **V0 is a mutually exclusive single choice** (0–3), while **V1 is a bitmask combination** (0x4–0x80 can be combined with `\|`). The `SecurityPolicy` enumeration itself does not distinguish versions; the exact semantics are determined by `security_suite`.

```python
import dlms
from dlms import SecurityPolicy, CertificateEntity, CertificateType

sec = dlms.SecuritySetup("0.0.43.0.1.255")

# ── Attribute 1: logical_name ──
print(sec.logical_name)  # b'\x00\x00+\x00\x01\xff'

# ── Attribute 2: server_system_title ──
# Write: also updates serverSettings.base.cipher.systemTitle (the C-layer encryption engine)
sec.server_system_title = b'GRX12345'
print(sec.server_system_title)  # b'GRX12345'

# ── Attribute 3: client_system_title ──
sec.client_system_title = b'CLI12345'
print(sec.client_system_title)  # b'CLI12345'

# ── Attribute 4: security_policy ──
sec.security_policy = SecurityPolicy.AUTHENTICATED_ENCRYPTED  # Suite V0: authentication + encryption
# Suite V1 bitmask combination:
# sec.security_policy = SecurityPolicy.AUTHENTICATED_REQUEST | SecurityPolicy.ENCRYPTED_REQUEST

# ── Attribute 5: security_suite ──
sec.security_suite = 1  # V1: AES-GCM-128 + ECDSA P-256

# ── Attribute 6: certificates ──
sec.certificates = [{
    "entity":         CertificateEntity.SERVER,
    "type":           CertificateType.DIGITAL_SIGNATURE,
    "serial_number":  "123456",
    "issuer":         "CN=Test CA",
    "subject":        "CN=Test Server",
    "subject_alt_name": "",
}]
for cert in sec.certificates:
    print(cert["serial_number"])  # "123456"

# ── Attribute 7: min_invocation_counter ──
sec.min_invocation_counter = 0
print(sec.min_invocation_counter)  # 0

# ── Attributes 8/9/10: keys ──
sec.gak  = b'\x00' * 16   # Authentication key, 16 or 32 bytes
sec.guek = b'\x01' * 16   # Unicast encryption key
sec.gbek = b'\x02' * 16   # Broadcast encryption key

# ── Bind to an Association ──
assoc = dlms.AssociationLogicalName("0.0.40.0.1.255")
assoc.auth_mechanism = "HighGMac"
assoc.clientSAP = 0x10
assoc.security_setup = sec  # One SecuritySetup can be shared by multiple Associations

# ── Zero-copy exposure of the invocation counter ──
# Use a nocopy Data object to reference min_invocation_counter of SecuritySetup (attribute 7 → 6)
inv = dlms.Data("0.0.43.1.0.255", nocopy=True,
    access={dlms.Authentication.NONE: {2: dlms.AccessMode.READ}})
inv.value = (sec, 6)  # nocopy references min_invocation_counter of SecuritySetup

```

`Python attributes at a glance`

| Attribute | Type | Writable | Description |
|------|------|:--:|------|
| `logical_name` | `bytes` | × | OBIS code (6 bytes) |
| `security_policy` | `int` | √ | Security policy (SecurityPolicy enum) |
| `security_suite` | `int` | √ | Security suite version (0/1/2) |
| `min_invocation_counter` | `int` | √ | Minimum invocation counter |
| `server_system_title` | `bytes` | √ | Server system title (8 bytes) |
| `client_system_title` | `bytes` | √ | Client system title (8 bytes) |
| `guek` | `bytes` | √ | Global unicast encryption key |
| `gak` | `bytes` | √ | Global authentication key |
| `gbek` | `bytes` | √ | Global broadcast encryption key |
| `certificates` | `list` | √ | Certificate list, each item being a dict |
| `on_before_read` | `Callable` | √ | Pre-read hook (inherited from CosemObject) |
| `on_after_read` | `Callable` | √ | Post-read hook (inherited from CosemObject) |
| `on_before_write` | `Callable` | √ | Pre-write hook (inherited from CosemObject) |
| `on_after_write` | `Callable` | √ | Post-write hook (inherited from CosemObject) |
| `access_dict` | `dict` |  | Instance-level access control |

`Methods`

| Method | Description |
|------|------|
| `deinit()` | Releases C-side resources |

`Access control`

```python
import dlms
from dlms import AccessMode, Authentication

sec = dlms.SecuritySetup("0.0.43.0.1.255")
sec.security_policy = dlms.SecurityPolicy.AUTHENTICATED_ENCRYPTED

# Global default access control (recommended)
dlms.set_default_access(dlms.SecuritySetup, {
    dlms.Authentication.HIGH: {
        2: dlms.AccessMode.READ,     # server_system_title
        3: dlms.AccessMode.READ,     # client_system_title
        4: dlms.AccessMode.READ,     # security_policy
        5: dlms.AccessMode.READ,     # security_suite
        6: dlms.AccessMode.READ,     # certificates
        7: dlms.AccessMode.READ,     # min_invocation_counter
    },
})
```

### Network Transport Objects

The following objects configure the DLMS communication stack: `IecHdlcSetup` (HDLC frame parameters), `LocalPortSetup` (optical port Mode E negotiation), `GprsSetup` (cellular APN), `IPv4Setup` (IP address), `TcpUdpSetup` (TCP/UDP port) and `MacAddressSetup` (MAC address).

---

#### `IecHdlcSetup`
The IEC 62056-46 HDLC link layer parameter configuration object (its **COSEM ID=23**). It defines the physical/link layer parameters of HDLC communication: baud rate, window size, frame length, timeout and device address. This instance is registered as the global HDLC configuration through `dlms.set_hdlc(hdlc)` (which drives connection types such as `SerialConnection`).

> **Internal baud rate conversion**: `commSpeed` is stored on the C side as the `DLMS_BAUD_RATE` enum (1 byte) (compiler option `-fshort-enums`), and Python reads/writes automatically convert between integers and enum indexes through `baud_int_to_enum`/`baud_enum_to_int`. Supported rates: 300, 600, 1200, 2400, 4800, 9600, 19200, 38400, 57600, 115200.

`Blue Book attributes`

| No. | Name | Type | Description |
|------|------|------|------|
| 1 | `logical_name` | octet-string(6) | OBIS code, read-only, `bytes`|
| 2 | `comm_speed` | enum | Communication rate (baud) |
| 3 | `window_size_rx` | uint8 | Receive window size |
| 4 | `window_size_tx` | uint8 | Transmit window size |
| 5 | `max_info_len_tx` | uint16 | Maximum transmit information length |
| 6 | `max_info_len_rx` | uint16 | Maximum receive information length |
| 7 | `inactivity_timeout` | uint16 | Inactivity timeout (seconds) |
| 8 | `device_address` | uint16 | Device address (default `0x10`) |
| — | `interCharachterTimeout` | uint16 |  |

```python
import dlms

hdlc = dlms.IecHdlcSetup("0.0.22.0.0.255")

# ── Attribute 1: logical_name ──
print(hdlc.logical_name)  # b'\x00\x00\x16\x00\x00\xff'

# ── Attribute 2: commSpeed ──
print(hdlc.commSpeed)  # 9600 (default)
hdlc.commSpeed = 19200
print(hdlc.commSpeed)  # 19200

# ── Attributes 3/4: window sizes ──
print(hdlc.windowSizeRx, hdlc.windowSizeTx)  # 1, 1
hdlc.windowSizeRx = 2

# ── Attributes 5/6: maximum frame lengths ──
print(hdlc.maxInfoLenTx, hdlc.maxInfoLenRx)  # 128, 128
hdlc.maxInfoLenTx = 256

# ── Attribute 7: timeout ──
print(hdlc.timeout)  # 120
hdlc.timeout = 60

# ── Attribute 8: deviceAddr ──
print("0x%02x" % hdlc.deviceAddr)  # 0x10
hdlc.deviceAddr = 0x20

# ── Register as the global configuration ──
dlms.set_hdlc(hdlc)

# ── Hooks ──
def on_before_write(sender, attr_index, value, context):
    if attr_index == 2:  # commSpeed
        print("Changing baud rate to {}".format(value))
    return dlms.DLMSEvent.ALLOW

hdlc.on_before_write = on_before_write
```
`Constructor`

```python
IecHdlcSetup(logical_name: str, commSpeed: int = 9600,
             windowSizeRx: int = 1, windowSizeTx: int = 1,
             maxInfoLenTx: int = 128, maxInfoLenRx: int = 128,
             timeout: int = 120, deviceAddr: int = 0x10)
```
> Only `logical_name` is required by the constructor; all other parameters have default values. There is no `access` parameter.

| Parameter | Type | Default | Description |
|------|------|--------|------|
| `logical_name` | `str` | Required | OBIS code, such as `"0.0.22.0.0.255"` |
| `commSpeed` | `int` | `9600` | Baud rate; 300/600/1200/2400/4800/9600/19200/38400/57600/115200 are supported |
| `windowSizeRx` | `int` | `1` | Receive window size (HDLC sliding window) |
| `windowSizeTx` | `int` | `1` | Transmit window size |
| `maxInfoLenTx` | `int` | `128` | Maximum information field length of transmitted frames (bytes) |
| `maxInfoLenRx` | `int` | `128` | Maximum information field length of received frames |
| `timeout` | `int` | `120` | No-communication timeout (seconds) |
| `deviceAddr` | `int` | `0x10` | HDLC device address (1 byte, 0x00–0xFF) |

```python
import dlms

hdlc = dlms.IecHdlcSetup(
    "0.0.22.0.0.255",
    commSpeed=9600,
    windowSizeRx=1,
    windowSizeTx=1,
    maxInfoLenTx=128,
    maxInfoLenRx=128,
    timeout=120,
    deviceAddr=0x10,
)

# Register as the global HDLC configuration (SerialConnection etc. depend on it)
dlms.set_hdlc(hdlc)
```
`Python attributes at a glance`

| Attribute | Type | Writable | Description |
|------|------|:--:|------|
| `logical_name` | `bytes` | × | OBIS code (6 bytes) |
| `commSpeed` | `int` | √ | Baud rate as an integer; reads/writes convert the enum automatically (unknown values fall back to 9600) |
| `windowSizeRx` | `int` | √ | Receive window size |
| `windowSizeTx` | `int` | √ | Transmit window size |
| `maxInfoLenTx` | `int` | √ | Maximum transmit frame length |
| `maxInfoLenRx` | `int` | √ | Maximum receive frame length |
| `timeout` | `int` | √ | No-communication timeout (seconds) |
| `deviceAddr` | `int` | √ | HDLC device address (1 byte) |
| `on_before_read` | `Callable` | √ | Pre-read hook |
| `on_after_read` | `Callable` | √ | Post-read hook |
| `on_before_write` | `Callable` | √ | Pre-write hook |
| `on_after_write` | `Callable` | √ | Post-write hook |
| `on_before_action` | `Callable` | √ | Pre-action hook |
| `on_after_action` | `Callable` | √ | Post-action hook |
| `access_dict` | `dict` | √ | Inherited from CosemObject |

> **No `deinit`**: IecHdlcSetup contains only embedded primitive fields and enums, with no dynamically allocated heap memory, so no explicit release is needed.

`Baud rate mapping table`

| `commSpeed` | Enum index | Description |
|:--:|:--:|------|
| `300` | 0 | |
| `600` | 1 | |
| `1200` | 2 | |
| `2400` | 3 | |
| `4800` | 4 | |
| `9600` | 5 | **Default value** |
| `19200` | 6 | |
| `38400` | 7 | |
| `57600` | 8 | |
| `115200` | 9 | |

> If a baud rate that is not in the table above is passed, it falls back to 9600 automatically.

`Access control`

```python
import dlms
from dlms import AccessMode, Authentication

hdlc = dlms.IecHdlcSetup("0.0.22.0.0.255")

dlms.set_default_access(dlms.IecHdlcSetup, {
    dlms.Authentication.NONE: {
        2: dlms.AccessMode.READ,     # commSpeed: public read
        3: dlms.AccessMode.READ,     # windowSizeRx
        4: dlms.AccessMode.READ,     # windowSizeTx
        5: dlms.AccessMode.READ,     # maxInfoLenTx
        7: dlms.AccessMode.READ,     # timeout
    },
    dlms.Authentication.HIGH: {
        2: dlms.AccessMode.READ_WRITE,  # commSpeed: writable with HIGH authentication
        8: dlms.AccessMode.READ,        # deviceAddr
    },
})
```

---

#### `LocalPortSetup`
The IEC 62056-21 optical port configuration object (its **COSEM ID=19**). It defines the Mode E protocol negotiation parameters of the local optical port (infrared/serial port): default mode, baud rate switching, response time, device address and three-level password protection.

> **Difference from IecHdlcSetup**: `LocalPortSetup` configures the **optical port protocol layer** (Mode E negotiation + baud rate switching + passwords), while `IecHdlcSetup` configures the **HDLC link layer** (frame format, window size, timeout). In a real communication stack the two work together: the optical port first switches to the target baud rate through a Mode E handshake, and then HDLC runs on top of it.

`Blue Book attributes`

| No. | Name | Description |
|------|------|------|
| 1 | `logical_name` | OBIS code |
| 2 | `default_mode` | Default optical port protocol mode (DLMS_OPTICAL_PROTOCOL_MODE) |
| 3 | `default_baud` | Default baud rate (typically 300 bps) |
| 4 | `proposed_baud` | Target baud rate to switch to after negotiation (9600/19200) |
| 5 | `response_time` | Response timeout (ms) |
| 6 | `device_address` | Device address |
| 7 | `password_1` | P1 password (lowest security level) |
| 8 | `password_2` | P2 password (medium security level) |
| 9 | `password_5` | P5 password (highest security level) |

```python
import dlms

# ── Create the optical port configuration ──
port = dlms.LocalPortSetup(
    "0.0.128.0.0.255",
    default_mode=0,        # Mode E
    default_baud=0,        # 300 bps (enum index 0)
    proposed_baud=5,       # 9600 bps (enum index 5)
    response_time=0,       # 20ms
    device_address=b"MTR001",
    password_1=b"00000000",
    password_2=b"12345678",
    password_5=b"87654321",
)

# ── Attribute 1: logical_name ──
print(port.logical_name)  # b'\x00\x00\x80\x00\x00\xff'

# ── Attribute 2: default_mode ──
print(port.default_mode)  # 0（DEFAULT / Mode E）
port.default_mode = 1     # Switch to NET (HDLC) mode

# ── Attributes 3/4: baud rates ──
print(port.default_baud, port.proposed_baud)  # 0, 5
# ⚠️ Pass the enum index, not the integer value!
port.proposed_baud = 6   # 19200 bps

# ── Attribute 5: response_time ──
print(port.response_time)  # 0（20ms）
port.response_time = 1     # 200ms

# ── Attribute 6: device_address ──
print(port.device_address)  # b'MTR001'
port.device_address = b"ABC"  # 6 bytes maximum

# ── Attributes 7/8/9: three-level passwords ──
print(port.password_1)  # b'00000000' (returns None if not set)
port.password_2 = b"newpass123"

# ── Hooks ──
def on_before_read(sender, attr_index, context):
    # Reading password attributes can be intercepted (for security reasons)
    if attr_index in (7, 8, 9):
        return dlms.DLMSEvent.DENY  # Prevent passwords from being read through DLMS
    return dlms.DLMSEvent.ALLOW

port.on_before_read = on_before_read
```

`Constructor`

```python
LocalPortSetup(logical_name: str, default_mode: int = 0,
               default_baud: int = 300, proposed_baud: int = 9600,
               response_time: int = 1000, device_address: bytes = None,
               password_1: bytes = None, password_2: bytes = None,
               password_5: bytes = None)
```
> The constructor takes 9 parameters, and only `logical_name` is required. There is no `access` parameter. There is no `deinit` (all fields are embedded `gxByteBuffer` fields with no `gxmalloc` heap allocation).

```python
import dlms
local_port = dlms.LocalPortSetup(
    "0.0.19.0.0.255",
    default_baud=300,
    proposed_baud=9600,
    device_address=b"MTR001",
    password_1=b"00000000",
)
hdlc = dlms.IecHdlcSetup("0.0.22.0.0.255", commSpeed=9600, deviceAddr=0x10)
conn = dlms.OpticalConnection(uart_port=1, local_port_setup=local_port, hdlc_setup=hdlc)
```
`Access control`

```python
import dlms
from dlms import AccessMode, Authentication

port = dlms.LocalPortSetup("0.0.128.0.0.255")

port.access_dict = {
    2: (AccessMode.READ,        Authentication.NONE),   # default_mode
    3: (AccessMode.READ,        Authentication.NONE),   # default_baud
    4: (AccessMode.READ,        Authentication.NONE),   # proposed_baud
    5: (AccessMode.READ,        Authentication.NONE),   # response_time
    6: (AccessMode.READ,        Authentication.NONE),   # device_address
    7: (AccessMode.READ_WRITE,  Authentication.HIGH),   # password_1
    8: (AccessMode.READ_WRITE,  Authentication.HIGH),   # password_2
    9: (AccessMode.READ_WRITE,  Authentication.HIGH),   # password_5
}
```

---

#### `GprsSetup`
The GPRS/cellular network access point configuration object (its **COSEM ID=45**). It defines the APN (access point name) and the SIM PIN code. It is usually used together with `IPv4Setup`: `IPv4Setup.datalink_reference = gprs` binds the IP layer to the GPRS data link layer.

`Blue Book attributes`

| No. | Name | Type | Description |
|------|------|------|:--:|
| 1 | `logical_name` | octet-string(6) | Read-only, `bytes` |
| 2 | `apn` | visible-string | Readable and writable, access point name |
| 3 | `pinCode` | uint16 | Readable and writable, `pin_code` |
| 4 | `defaultQualityOfService` | structure | Internal attribute variable |
| 5 | `requestedQualityOfService` | structure |Internal attribute variable |

```python
import dlms

gprs = dlms.GprsSetup("0.1.25.0.0.255")

# ── Attribute 1: logical_name ──
print(gprs.logical_name)  # b'\x00\x01\x19\x00\x00\xff'

# ── Attribute 2: apn ──
print(gprs.apn)         # None (not set by default)
gprs.apn = "internet"
print(gprs.apn)         # "internet"
gprs.apn = "m2m.carrier.net"

# ── Attribute 3: pin_code ──
print(gprs.pin_code)    # 0 (no PIN by default)
gprs.pin_code = 1234

# ── Used together with IPv4Setup ──
ipv4 = dlms.IPv4Setup(
    "0.0.25.1.0.255",
    datalink_reference=gprs,   # Bind the IP layer to GPRS
    ip_address="0.0.0.0",      # DHCP
    use_dhcp=True,
    primary_dns_address="8.8.8.8",
    secondary_dns_address="8.8.4.4",
)

# ── Hooks ──
def on_before_write(sender, attr_index, value, context):
    if attr_index == 2:  # apn
        print("Changing APN to {}".format(value))
    return dlms.DLMSEvent.ALLOW

gprs.on_before_write = on_before_write
```

`Constructor`

```python
GprsSetup(logical_name: str, apn: str = None, pin_code: int = 0)
```

| Parameter | Type | Default | Description |
|------|------|--------|------|
| `logical_name` | `str` | Required | OBIS code, such as `"0.1.25.0.0.255"` |
| `apn` | `str` | `None` | Access point name (such as `"internet"` or `"m2m.carrier.net"`). **Note: the default is `None`, not `""`** |
| `pin_code` | `int` | `0` | SIM card PIN code (0 = no PIN) |

```python
import dlms
gprs = dlms.GprsSetup("0.0.25.0.0.255", apn="internet", pin_code=0)
```

`Python attributes at a glance`

| Attribute | Type | Writable | Description |
|------|------|:--:|------|
| `logical_name` | `bytes` | × | OBIS code (6 bytes) |
| `apn` | `str\|None` | √ | Returns `None` (not `""`) when read before being set |
| `pin_code` | `int` | √ | SIM PIN code |
| `on_before_read` | `Callable` | √ | Pre-read hook |
| `on_after_read` | `Callable` | √ | Post-read hook |
| `on_before_write` | `Callable` | √ | Pre-write hook |
| `on_after_write` | `Callable` | √ | Post-write hook |
| `on_before_action` | `Callable` | √ | Pre-action hook |
| `on_after_action` | `Callable` | √ | Post-action hook |
| `access_dict` | `dict` | √ | Inherited from CosemObject |


`Access control`

```python
import dlms
from dlms import AccessMode, Authentication

gprs = dlms.GprsSetup("0.1.25.0.0.255")

dlms.set_default_access(dlms.GprsSetup, {
    dlms.Authentication.NONE: {
        2: dlms.AccessMode.READ,      # apn: public read
    },
    dlms.Authentication.HIGH: {
        2: dlms.AccessMode.READ_WRITE,  # apn: writable with HIGH authentication
        3: dlms.AccessMode.READ_WRITE,  # pin_code
    },
})
```

---

#### `IPv4Setup`
The IPv4 network layer configuration object (its **COSEM ID=42**). It defines the IP address, subnet mask, gateway, DNS and the DHCP switch. Through `datalink_reference` it binds the lower data link object (`GprsSetup` or `MacAddressSetup`), and together with `TcpUdpSetup` it forms a complete DLMS network communication stack.

> **Internal conversion**: the IP address is stored on the C side as `uint32_t` (network byte order), and Python reads/writes automatically convert between strings and integers through `ip_str_to_uint32`/`uint32_to_ip_str`. An invalid IP passed in → returns `0.0.0.0`.

```
┌─────────────────────────────────────┐
│  TcpUdpSetup (COSEM 41)             │  ← Transport layer
│  port=4059, ip_reference=ipv4       │
├─────────────────────────────────────┤
│  IPv4Setup (COSEM 42)               │  ← Network layer
│  datalink_reference=gprs|mac        │
├─────────────────────────────────────┤
│  GprsSetup (45) / MacAddressSetup   │  ← Data link layer
│  apn="internet" / mac="AA:BB:..."   │
└─────────────────────────────────────┘
```

`Blue Book attributes`

| No. | Name | Type | Description |
|------|------|------|:--:|
| 1 | `logical_name` | octet-string(6) | Read-only, `bytes` |
| 2 | `dataLinkLayer` | object-ref | Readable and writable, `datalink_reference` |
| 3 | `ipAddress` | uint32 | Readable and writable, `ip_address` (automatic string↔uint32 conversion) |
| 4 | `multicastIPAddress` | array |  `multicast_ip_address` **stores only a Python reference and is not parsed into a C array** |
| 5 | `ipOptions` | array | Internal attribute |
| 6 | `subnetMask` | uint32 | Readable and writable, `subnet_mask` |
| 7 | `gatewayIPAddress` | uint32 | Readable and writable, `gateway_ip_address` |
| 8 | `useDHCP` | bool | Readable and writable, `use_dhcp` |
| 9 | `primaryDNSAddress` | uint32 | Readable and writable, `primary_dns_address` |
| 10 | `secondaryDNSAddress` | uint32 | Readable and writable, `secondary_dns_address` |

```python
import dlms

# ── Bind the data link layer ──
gprs = dlms.GprsSetup("0.1.25.0.0.255", apn="internet")

ipv4 = dlms.IPv4Setup(
    "0.0.25.1.0.255",
    datalink_reference=gprs,
    use_dhcp=True,
)

# ── Attribute 1: logical_name ──
print(ipv4.logical_name)  # b'\x00\x00\x19\x01\x00\xff'

# ── Attribute 2: datalink_reference ──
print(ipv4.datalink_reference)  # <GprsSetup ...>
# Can be modified afterwards
mac = dlms.MacAddressSetup("0.0.25.4.0.255")
ipv4.datalink_reference = mac    # Switch to Ethernet

# ── Attribute 3: ip_address ──
print(ipv4.ip_address)  # "0.0.0.0" (DHCP mode, not assigned)
ipv4.ip_address = "192.168.1.100"   # Static IP
ipv4.use_dhcp = False               # DHCP must be disabled to use a static IP

# ── Attributes 6/7: subnet mask & gateway ──
ipv4.subnet_mask = "255.255.255.0"
ipv4.gateway_ip_address = "192.168.1.1"
print(ipv4.subnet_mask, ipv4.gateway_ip_address)

# ── Attribute 8: use_dhcp ──
print(ipv4.use_dhcp)   # False
ipv4.use_dhcp = False   # Switch to a static IP

# ── Attributes 9/10: DNS ──
ipv4.primary_dns_address = "8.8.8.8"
ipv4.secondary_dns_address = "8.8.4.4"
print(ipv4.primary_dns_address, ipv4.secondary_dns_address)

# ── Attribute 4: multicast_ip_address (stored on the Python side only)──
ipv4.multicast_ip_address = ["224.0.0.1", "224.0.0.251"]
print(ipv4.multicast_ip_address)  # ['224.0.0.1', '224.0.0.251']

# ── Hooks ──
def on_before_write(sender, attr_index, value, context):
    if attr_index == 3:  # ip_address
        print("Changing IP to {}".format(value))
    return dlms.DLMSEvent.ALLOW

ipv4.on_before_write = on_before_write
```


`Constructor`

```python
IPv4Setup(logical_name: str, datalink_reference: object = None,
          ip_address: str = "0.0.0.0", subnet_mask: str = "255.255.255.0",
          gateway_ip_address: str = "0.0.0.0", use_dhcp: bool = True,
          primary_dns_address: str = "0.0.0.0",
          secondary_dns_address: str = "0.0.0.0")
```

| Parameter | Type | No. | Default | Description |
|------|------|:--:|--------|------|
| `logical_name` | `str` | 1 | Required | OBIS code, such as `"0.0.25.1.0.255"` |
| `datalink_reference` | DLMS object | 2 | `None` | Data link layer object (`GprsSetup` or `MacAddressSetup`) |
| `ip_address` | `str` | 3 | `None` | IPv4 address string (such as `"192.168.1.10"`) |
| `multicast_ip_address` | `list` | 4 | `None` | List of multicast addresses (a Python reference only, not converted to C) |
| `subnet_mask` | `str` | 6 | `None` | Subnet mask (such as `"255.255.255.0"`) |
| `gateway_ip_address` | `str` | 7 | `None` | Gateway address |
| `use_dhcp` | `bool` | 8 | `True` | Whether DHCP is enabled |
| `primary_dns_address` | `str` | 9 | `None` | Primary DNS server |
| `secondary_dns_address` | `str` | 10 | `None` | Secondary DNS server |

```python
import dlms

gprs = dlms.GprsSetup("0.1.25.0.0.255", apn="internet")

ipv4 = dlms.IPv4Setup(
    "0.0.25.1.0.255",
    datalink_reference=gprs,
    ip_address="0.0.0.0",
    subnet_mask="255.255.255.0",
    gateway_ip_address="192.168.1.1",
    use_dhcp=True,
    primary_dns_address="8.8.8.8",
    secondary_dns_address="8.8.4.4",
)
```
`Python attributes at a glance`

| Attribute | Type | Writable | Description |
|------|------|:--:|------|
| `logical_name` | `bytes` | × | OBIS code (6 bytes) |
| `datalink_reference` | DLMS object\|`None` | √ | Points to `GprsSetup` / `MacAddressSetup`. On write, the C pointer is obtained automatically via `gx_from_mp` |
| `ip_address` | `str` | √ | IP as a string; reads/writes convert automatically between `uint32` and `string` |
| `multicast_ip_address` | `list` | √ |  Stores only a Python reference and **is not parsed into the C `multicastIPAddress` array** |
| `subnet_mask` | `str` | √ | Subnet mask string |
| `gateway_ip_address` | `str` | √ | Gateway address string |
| `use_dhcp` | `bool` | √ | DHCP switch (`True`/`False`) |
| `primary_dns_address` | `str` | √ | Primary DNS address |
| `secondary_dns_address` | `str` | √ | Secondary DNS address |
| `on_before_read` | `Callable` | √ | Pre-read hook |
| `on_after_read` | `Callable` | √ | Post-read hook |
| `on_before_write` | `Callable` | √ | Pre-write hook |
| `on_after_write` | `Callable` | √ | Post-write hook |
| `on_before_action` | `Callable` | √ | Pre-action hook |
| `on_after_action` | `Callable` | √ | Post-action hook |
| `access_dict` | `dict` | √ | Inherited from CosemObject |

> **Special handling of `multicast_ip_address`**: both the constructor and the multi-threaded setter only store the value in `self->multicast_ip_list` (a Python reference), **without parsing it into the C `gxArray multicastIPAddress` or `variantArray multicastIPAddress`**. This field in the C structure is always empty (the initial state after `arr_init`/`va_init`).
---

`Access control`

```python
import dlms
from dlms import AccessMode, Authentication

ipv4 = dlms.IPv4Setup("0.0.25.1.0.255")

dlms.set_default_access(dlms.IPv4Setup, {
    dlms.Authentication.NONE: {
        2: dlms.AccessMode.READ,     # datalink_reference
        3: dlms.AccessMode.READ,     # ip_address
        8: dlms.AccessMode.READ,     # use_dhcp
    },
    dlms.Authentication.HIGH: {
        3: dlms.AccessMode.READ_WRITE,   # ip_address: writable with HIGH authentication
        7: dlms.AccessMode.READ_WRITE,   # gateway_ip_address
        9: dlms.AccessMode.READ_WRITE,   # primary_dns_address
    },
})
```

#### `TcpUdpSetup`
The TCP/UDP transport layer configuration object (its **COSEM ID=41**). It defines the port number of DLMS communication, the IP layer reference, the maximum segment size (MSS/MTU), the maximum number of concurrent connections and the no-communication timeout. It is at the topmost layer (transport layer) of the network stack and references the lower `IPv4Setup` through `ip_reference`.

> **Three-layer network stack**: `GprsSetup/MacAddressSetup` (data link) → `IPv4Setup` (network) → `TcpUdpSetup` (transport), chained into a complete communication path through their respective object references.

`Blue Book attributes`

| No. | Name | Type | Description |
|------|------|------|:--:|
| 1 | `logical_name` | octet-string(6) | Read-only, `bytes` |
| 2 | `port` | uint16 | Readable and writable, default 4059 |
| 3 | `ipReference` | object-ref |  Readable and writable, `ip_reference` (points to `IPv4Setup`) |
| 4 | `maximumSegmentSize` | uint16 | Readable and writable, `max_segment_size`, default 1460 |
| 5 | `maximumSimultaneousConnections` | uint8 | Readable and writable, `max_simultaneous_connections`, default 1 |
| 6 | `inactivityTimeout` | uint16 | ✅Readable and writable, `inactivity_timeout` (seconds), default 120 |

```python
import dlms

# ── Build a complete network stack ──
gprs = dlms.GprsSetup("0.1.25.0.0.255", apn="internet")
ipv4 = dlms.IPv4Setup("0.0.25.1.0.255", datalink_reference=gprs, use_dhcp=True)
tcp  = dlms.TcpUdpSetup("0.0.25.2.0.255", ip_reference=ipv4)

# ── Attribute 1: logical_name ──
print(tcp.logical_name)  # b'\x00\x00\x19\x02\x00\xff'

# ── Attribute 2: port ──
print(tcp.port)    # 4059 (default DLMS port)
tcp.port = 80    # Can be changed to another port

# ── Attribute 3: ip_reference ──
print(tcp.ip_reference)  # <IPv4Setup ...>
tcp.ip_reference = None  # The reference can be cleared

# ── Attribute 4: max_segment_size ──
print(tcp.max_segment_size)  # 1460 (default)
tcp.max_segment_size = 536   # Minimum MTU (required by IPv4)

# ── Attribute 5: max_simultaneous_connections ──
print(tcp.max_simultaneous_connections)  # 1
tcp.max_simultaneous_connections = 3     # At most 3 concurrent clients

# ── Attribute 6: inactivity_timeout ──
print(tcp.inactivity_timeout)  # 120 seconds
tcp.inactivity_timeout = 0     # Disable the timeout

# ── Hooks ──
def on_before_write(sender, attr_index, value, context):
    if attr_index == 2:  # port
        print("Changing port to {}".format(value))
    return dlms.DLMSEvent.ALLOW

tcp.on_before_write = on_before_write
```

`Constructor`

```python
TcpUdpSetup(logical_name: str, port: int = 4059,
            ip_reference: object = None, max_simultaneous_connections: int = 1,
            inactivity_timeout: int = 0)
```

> The constructor takes 6 parameters, and only `logical_name` is required. There is no `access` parameter (which differs from the `.pyi` declaration). There is no `deinit`.

| Parameter | Type | No. | Default | Description |
|------|------|:--:|--------|------|
| `logical_name` | `str` | 1 | Required | OBIS code, such as `"0.0.25.2.0.255"` |
| `port` | `int` | 2 | `4059` | TCP/UDP port number (standard DLMS port) |
| `ip_reference` | DLMS object | 3 | `None` | Reference to the lower `IPv4Setup` object. On write, the C pointer is obtained automatically via `gx_from_mp` |
| `max_segment_size` | `int` | 4 | `1460` | Maximum segment size / MTU (bytes) |
| `max_simultaneous_connections` | `int` | 5 | `1` | Maximum number of concurrent connections |
| `inactivity_timeout` | `int` | 6 | `120` | No-communication timeout (seconds, 0 = no timeout) |

```python
import dlms

gprs = dlms.GprsSetup("0.1.25.0.0.255", apn="internet")
ipv4 = dlms.IPv4Setup("0.0.25.1.0.255", datalink_reference=gprs, use_dhcp=True)

tcp = dlms.TcpUdpSetup(
    "0.0.25.2.0.255",
    port=4059,
    ip_reference=ipv4,
    max_segment_size=1460,
    max_simultaneous_connections=1,
    inactivity_timeout=120,
)
```

`Python attributes at a glance`

| Attribute | Type | Writable | Description |
|------|------|:--:|------|
| `logical_name` | `bytes` | × | OBIS code (6 bytes) |
| `port` | `int` | √ | Port number, default 4059 (standard DLMS port) |
| `ip_reference` | `IPv4Setup\|None` | √ | Reference to the lower IP configuration; both a Python reference (against GC) and the C pointer `c_obj.ipSetup` are stored |
| `max_segment_size` | `int` | √ | MSS/MTU size (C `uint16_t`) |
| `max_simultaneous_connections` | `int` | √ | Maximum concurrent connections (C `unsigned char`, truncated above 255) |
| `inactivity_timeout` | `int` | √ | No-communication timeout in seconds (C `uint16_t`) |
| `on_before_read` | `Callable` | √ | Pre-read hook |
| `on_after_read` | `Callable` | √ | Post-read hook |
| `on_before_write` | `Callable` | √ | Pre-write hook |
| `on_after_write` | `Callable` | √ | Post-write hook |
| `on_before_action` | `Callable` | √ | Pre-action hook |
| `on_after_action` | `Callable` | √ | Post-action hook |
| `access_dict` | `dict` | √ | Inherited from CosemObject |

---

`Access control`

```python
import dlms
from dlms import AccessMode, Authentication

tcp = dlms.TcpUdpSetup("0.0.25.2.0.255")

dlms.set_default_access(dlms.TcpUdpSetup, {
    dlms.Authentication.NONE: {
        2: dlms.AccessMode.READ,     # port: public read
        4: dlms.AccessMode.READ,     # max_segment_size
        5: dlms.AccessMode.READ,     # max_simultaneous_connections
        6: dlms.AccessMode.READ,     # inactivity_timeout
    },
    dlms.Authentication.HIGH: {
        2: dlms.AccessMode.READ_WRITE,   # port: writable with HIGH authentication
        4: dlms.AccessMode.READ_WRITE,   # max_segment_size
        6: dlms.AccessMode.READ_WRITE,   # inactivity_timeout
    },
})
```
#### `MacAddressSetup`
The Ethernet/cellular MAC address configuration object (its **COSEM ID=43**). It defines the MAC address (6 bytes) of the data link layer. It belongs to the data link layer at the same level as `GprsSetup` and can be referenced by `IPv4Setup.datalink_reference` to form an Ethernet communication path.

`Blue Book attributes`

| No. | Name | Type | Description |
|------|------|------|------|
|  1 |`logical_name` | `str` |  OBIS code, such as `"0.0.25.4.0.255"` |
|  2 | `mac_address` | `bytes` |`None`  MAC address, which must be exactly 6 bytes (such as `b"\x00\x11\x22\x33\x44\x55"`) |

`Constructor`

```python
MacAddressSetup(logical_name: str, mac_address: bytes = None)
```
```python
import dlms

mac = dlms.MacAddressSetup("0.0.25.4.0.255")

# ── Attribute 1: logical_name ──
print(mac.logical_name)  # b'\x00\x00\x19\x04\x00\xff'

# ── Attribute 2: mac_address ──
print(mac.mac_address)   # None (not set by default)
mac.mac_address = b"\x00\x11\x22\x33\x44\x55"
print(mac.mac_address)   # b'\x00\x11"3DU'

# Display in hexadecimal format
print(":".join(["%02X" % b for b in mac.mac_address]))  # "00:11:22:33:44:55"

# Print the object (the MAC is displayed automatically)
print(mac)  # <MacAddressSetup ln='0.0.25.4.0.255', mac_address=00:11:22:33:44:55>

# ── Length validation ──
# mac.mac_address = b"\x00\x11"          # ValueError: must be 6 bytes
# mac.mac_address = b"\x00" * 7          # ValueError: must be 6 bytes
# mac.mac_address = "00:11:22:33:44:55"  # TypeError: must be bytes

# ── Used together with IPv4Setup (Ethernet communication path)──
ipv4 = dlms.IPv4Setup(
    "0.0.25.1.0.255",
    datalink_reference=mac,      # Bind the Ethernet MAC
    ip_address="192.168.1.100",
    subnet_mask="255.255.255.0",
    use_dhcp=False,
)

# ── Hooks ──
def on_before_write(sender, attr_index, value, context):
    if attr_index == 2:  # mac_address
        print(":".join(["{:02X}".format(b) for b in mac.mac_address]))  # "00:11:22:33:44:55"
    return dlms.DLMSEvent.ALLOW

mac.on_before_write = on_before_write
```
`Access control`

```python
import dlms
from dlms import AccessMode, Authentication

mac = dlms.MacAddressSetup("0.0.25.4.0.255")

dlms.set_default_access(dlms.MacAddressSetup, {
    dlms.Authentication.NONE: {
        2: dlms.AccessMode.READ,     # mac_address: public read
    },
    dlms.Authentication.HIGH: {
        2: dlms.AccessMode.READ_WRITE,   # mac_address: writable with HIGH authentication
    },
})
```

`Typical use cases`

```python
mac = dlms.MacAddressSetup("0.0.25.0.0.255", mac_address=b'\x00\x11\x22\x33\x44\x55')
```
---
###  M-Bus Objects

The M-Bus slave port configuration object (its **COSEM ID=25**). When a QuecPython device acts as an M-Bus **slave/meter**, it exposes the physical parameters of its own M-Bus port to the DLMS client (master/concentrator): default baud rate, currently available baud rate, address assignment state and bus address.

---

#### `MbusSlavePortSetup`
It is used when the QuecPython device **acts as an M-Bus slave/meter**. It exposes the M-Bus port parameters of the device for reading by the DLMS client (master/concentrator). Its **COSEM ID = 25**.

`Blue Book attributes`

| No. | Name | Type | Description |
|------|------|------|------|
| 1 | `logical_name` | octet-string(6) | OBIS code |
| 2 | `default_baud` | enum | Default M-Bus baud rate |
| 3 | `available_baud` | enum | Currently available baud rate |
| 4 | `address_state` | enum | Address assignment state |
| 5 | `bus_address` | uint8 | M-Bus master address (0–255; the valid slave range is 1–250) |

`Constructor`

```python
MbusSlavePortSetup(logical_name: str, access: dict = None)
```

`AddressState enumeration`

| Constant | Value | Description |
|------|:--:|------|
| `AddressState.NONE` | `0` | No address has been assigned since the last power-on |
| `AddressState.ASSIGNED` | `1` | Address assigned (manually or automatically) |

> The class name is all lowercase when used as `dlms.AddressState.NONE`, or the integers `0`/`1` can be used directly.

`Baud rate validation`

`MbusSlavePortSetup` uses `baud_int_to_enum` plus round-trip validation (the same as `IecHdlcSetup`):
```python
import dlms
from dlms import AddressState, AccessMode, Authentication

slave = dlms.MbusSlavePortSetup("0.0.24.9.0.255",
    access={
        5: (AccessMode.READ_WRITE, Authentication.HIGH),  # bus_address requires HIGH
    })

# ── Attribute 1: logical_name ──
print(slave.logical_name)  # b'\x00\x00\x18\t\x00\xff'

# ── Attribute 2: default_baud ──
print(slave.default_baud)   # 9600 (constructor default)
slave.default_baud = 2400
print(slave.default_baud)   # 2400

# ── Attribute 3: available_baud ──
print(slave.available_baud) # 9600
slave.available_baud = 2400
print(slave.available_baud) # 2400

# ── Attribute 4: address_state ──
print(slave.address_state)  # 0 (NONE, default)
slave.address_state = AddressState.ASSIGNED  # Or use 1 directly

# ── Attribute 5: bus_address ──
print(slave.bus_address)    # 0 (not set by default)
slave.bus_address = 1       # Valid slave address 1–250

# ── Complete typical configuration ──
slave.default_baud   = 9600
slave.available_baud = 9600
slave.address_state  = AddressState.ASSIGNED
slave.bus_address    = 1

# ── Hooks: refresh the state before the client reads ──
def on_before_read(sender, attr_index, context):
    if attr_index == 4:  # address_state
        sender.address_state = AddressState.ASSIGNED
    return dlms.DLMSEvent.ALLOW

slave.on_before_read = on_before_read
```
`Python attributes at a glance`

| Attribute | Type | Writable | Description |
|------|------|:--:|------|
| `logical_name` | `bytes` | × | OBIS code (6 bytes) |
| `default_baud` | `int` | √ | Default baud rate (9600 by default). An invalid value raises `ValueError` |
| `available_baud` | `int` | √ | Currently available baud rate (9600 by default) |
| `address_state` | `int` | √ | `AddressState.NONE`(0) / `ASSIGNED`(1) |
| `bus_address` | `int` | √ | M-Bus slave address (0–255; 1–250 are valid slave addresses, 0 and 251–255 are reserved) |
| `on_before_read` | `Callable` | √ | Pre-read hook (inherited from CosemObject) |
| `on_after_read` | `Callable` | √ | Post-read hook |
| `on_before_write` | `Callable` | √ | Pre-write hook |
| `on_after_write` | `Callable` | √ | Post-write hook |
| `access_dict` | `dict` | √ | Instance-level access control (can be passed in at construction) |

> **M-Bus class 25 has no COSEM action methods**: `on_before_action` / `on_after_action` are never triggered.


`Access control`

```python
import dlms
from dlms import AccessMode, Authentication

slave = dlms.MbusSlavePortSetup("0.0.24.9.0.255")

dlms.set_default_access(dlms.MbusSlavePortSetup, {
    dlms.Authentication.NONE: {
        2: dlms.AccessMode.READ,     # default_baud: public read
        3: dlms.AccessMode.READ,     # available_baud
        4: dlms.AccessMode.READ,     # address_state
        5: dlms.AccessMode.READ,     # bus_address
    },
    dlms.Authentication.HIGH: {
        2: dlms.AccessMode.READ_WRITE,   # default_baud: writable with HIGH authentication
        4: dlms.AccessMode.READ_WRITE,   # address_state
        5: dlms.AccessMode.READ_WRITE,   # bus_address
    },
})
```
---

#### `MbusMasterPortSetup`
The M-Bus master port configuration object (its **COSEM ID=74**). When the QuecPython device acts as an M-Bus **master/concentrator**, it exposes the communication rate (baud rate) of the master port to the DLMS client.

`Blue Book attributes (only one)`

| Attribute | Type | Description |
|------|------|------|
| `logical_name` | `octet-string(6)` | OBIS code |
| `comm_speed` | `int` | Communication rate (300/600/…/115200) |

`Baud rate validation`

Uses `baud_int_to_enum` plus round-trip validation (the same as `MbusSlavePortSetup`):

| `comm_speed` | Enum index |
|:--:|:--:|
| 300 | 0 |
| 600 | 1 |
| 1200 | 2 |
| 2400 | 3 |
| 4800 | 4 |
| 9600 | 5 |
| 19200 | 6 |
| 38400 | 7 |
| 57600 | 8 |
| 115200 | 9 |

`Constructor`

```python
MbusMasterPortSetup(logical_name: str, access: dict = None)
```
```python
import dlms
from dlms import AccessMode, Authentication

master = dlms.MbusMasterPortSetup("0.0.24.3.0.255")

# ── Attribute 1: logical_name ──
print(master.logical_name)  # b'\x00\x00\x18\x03\x00\xff'

# ── Attribute 2: comm_speed ──
print(master.comm_speed)    # 9600 (default)
master.comm_speed = 2400
print(master.comm_speed)    # 2400

# Invalid values are rejected
# master.comm_speed = 12345  # ValueError

# ── Instance-level access control ──
master = dlms.MbusMasterPortSetup("0.0.24.3.0.255",
    access={2: (AccessMode.READ_WRITE, Authentication.HIGH)})

# ── Hooks ──
def on_before_write(sender, attr_index, value, context):
    if attr_index == 2:
        print("Changing M-Bus master baud rate to {}".format(value))
    return dlms.DLMSEvent.ALLOW

master.on_before_write = on_before_write
```

`Python attributes at a glance`

| Attribute | Type | Writable | Description |
|------|------|:--:|------|
| `logical_name` | `bytes` | × | OBIS code (6 bytes) |
| `comm_speed` | `int` | √ | Baud rate (9600 by default); an invalid value raises `ValueError` |
| `on_before_read` | `Callable` | √ | Pre-read hook (inherited from CosemObject) |
| `on_after_read` | `Callable` | √ | Post-read hook |
| `on_before_write` | `Callable` | √ | Pre-write hook |
| `on_after_write` | `Callable` | √ | Post-write hook |
| `access_dict` | `dict` | √ | Instance-level access control (can be passed in at construction) |


`Access control`

```python
import dlms
from dlms import AccessMode, Authentication

master = dlms.MbusMasterPortSetup("0.0.24.3.0.255")

dlms.set_default_access(dlms.MbusMasterPortSetup, {
    dlms.Authentication.NONE: {
        2: dlms.AccessMode.READ,      # comm_speed: public read
    },
    dlms.Authentication.HIGH: {
        2: dlms.AccessMode.READ_WRITE,  # comm_speed: writable with HIGH authentication
    },
})
```

---

#### `MbusPortSetup`
The M-Bus port configuration object (its **COSEM ID=76**). It describes the complete communication parameters of **a single slave port** connected to an M-Bus master: slave identification (address/ID/manufacturer/version/device type), communication configuration (data header type/PDU size) and listening window. Through it, DLMS clients learn the physical capabilities and current state of the M-Bus slave.

> **Difference from `MbusSlavePortSetup`/`MbusMasterPortSetup`**:
> - `MbusSlavePortSetup`(25): the **slave itself** exposes its own port
> - `MbusMasterPortSetup`(74): the **master** exposes its own communication rate
> - `MbusPortSetup`(76): describes the complete profile of a certain slave port **from the master's point of view** (equivalent to keeping one configuration record per slave on the master); usually used together with `MbusClient`(72)


`Blue Book attributes`

| No. | Name | Description |
|------|------|------|
| 1 | `logical_name` | OBIS code |
| 2 | `profile_selection` | OBIS of the associated ProfileGeneric (⏩ COMPLEX) |
| 3 | `port_communication_status` | Port status |
| 4 | `data_header_type` | Data header type |
| 5 | `primary_address` | Master address (0–255) |
| 6 | `identification_number` | Identification number (read-only) |
| 7 | `manufacturer_id` | Manufacturer ID (2 bytes, read-only) |
| 8 | `mbus_version` | Protocol version (read-only) |
| 9 | `device_type` | Device type (read-only) |
| 10 | `max_pdu_size` | Maximum PDU size |
| 11 | `listening_window` | Listening window list `[[start_tuple, end_tuple], ...]` (⏩ COMPLEX) |


`Constructor`

```python
MbusPortSetup(logical_name: str, access: dict = None)
```
`Enumeration constants`

`port_communication_status`（`DLMS_MBUS_PORT_COMMUNICATION_STATE`）：

| Value | Description |
|:--:|------|
| `0` | NO_ACCESS — No access permission |
| `1` | TEMPORARY_NO_ACCESS — Temporarily no access |
| `2` | LIMITED_ACCESS — Limited access |
| `3` | UNLIMITED_ACCESS — Full access |
| `4` | WMBUS — Wireless M-Bus |

`data_header_type`（`DLMS_MBUS_DATA_HEADER_TYPE`）：

| Value | Description |
|:--:|------|
| `0` | NONE — No data header |
| `1` | SHORT — Short data header |
| `2` | LONG — Long data header |

`device_type`（`DLMS_MBUS_METER_TYPE`）：

| Value | Meter type | Value | Meter type |
|:--:|------|:--:|------|
| `0` | OTHER | `8` | HEAT_COST_ALLOCATOR |
| `1` | OIL | `10` | GAS_MODE2 |
| `2` | ENERGY | `11` | HEAT_MODE2 |
| `3` | GAS | `12` | HOT_WATER_MODE2 |
| `4` | HEAT | `13` | WATER_MODE2 |
| `5` | STEAM | `14` | HEAT_COST_ALLOCATOR_MODE2 |
| `6` | HOT_WATER | `0x0F` | UNKNOWN |
| `7` | WATER | | |

```python
import dlms
A = dlms.ANY

port = dlms.MbusPortSetup("0.0.24.7.0.255")

# ── Attribute 1: logical_name ──
print(port.logical_name)  # b'\x00\x00\x18\x07\x00\xff'

# ── Attribute 2: profile_selection ──
port.profile_selection = "0.0.24.1.0.255"   # OBIS of the associated profile
print(port.profile_selection)               # "0.0.24.1.0.255"

# ── Attributes 3/4: status and header type ──
print(port.port_communication_status)  # 0 (NO_ACCESS)
port.port_communication_status = 3     # UNLIMITED_ACCESS
port.data_header_type = 2              # LONG data header

# ── Attributes 5–9: slave identification ──
port.primary_address = 1
port.identification_number = 12345678
port.manufacturer_id = 0x1234
port.mbus_version = 1
port.device_type = 3                   # GAS meter

# ── Attribute 10: max_pdu_size ──
port.max_pdu_size = 240

# ── Attribute 11: listening_window ──
port.listening_window = [
    [(A, A, A,  8, 0, 0), (A, A, A, 18, 0, 0)],   # 8:00–18:00 every day
    [(A, A, A, 20, 0, 0), (A, A, A, 22, 0, 0)],   # 20:00–22:00 every day
]
for start, end in port.listening_window:
    print(start, end)

# ── Used together with MbusClient ──
client = dlms.MbusClient("0.0.24.1.0.255", mbus_port=port)
client.capture_period = 900   # Capture once every 15 minutes
```

`Python attributes at a glance`

| Attribute | Type | Writable | Description |
|------|------|:--:|------|
| `logical_name` | `bytes` | × | OBIS code (6 bytes) |
| `profile_selection` | `str` | √ | OBIS code (6 bytes) of the associated profile, read and written as the `"A.B.C.D.E.F"` string format |
| `port_communication_status` | `int` | √ | Port communication status (see the enumeration below) |
| `data_header_type` | `int` | √ | Data header type: 0=None, 1=Short, 2=Long |
| `primary_address` | `int` | √ | Primary address of the slave (0–255) |
| `identification_number` | `int` | √ | Identification number of the slave (uint32) |
| `manufacturer_id` | `int` | √ | 2-byte manufacturer code (uint16) |
| `mbus_version` | `int` | √ | M-Bus protocol version |
| `device_type` | `int` | √ | Meter type (see the enumeration below) |
| `max_pdu_size` | `int` | √ | Maximum PDU size (bytes) |
| `listening_window` | `list[list]` | √ | `[[start_6tuple, end_6tuple], ...]` listening window list |
| `on_before_read` | `Callable` | √ | Pre-read hook |
| `on_after_read` | `Callable` | √ | Post-read hook |
| `on_before_write` | `Callable` | √ | Pre-write hook |
| `on_after_write` | `Callable` | √ | Post-write hook |
| `access_dict` | `dict` | √ | Instance-level access control |


`Access control`

```python
import dlms
from dlms import AccessMode, Authentication

port = dlms.MbusPortSetup("0.0.24.7.0.255")

dlms.set_default_access(dlms.MbusPortSetup, {
    dlms.Authentication.NONE: {
        5: dlms.AccessMode.READ,      # primary_address: public read
        6: dlms.AccessMode.READ,      # identification_number
        9: dlms.AccessMode.READ,      # device_type
    },
    dlms.Authentication.HIGH: {
        2: dlms.AccessMode.READ_WRITE,   # profile_selection
        5: dlms.AccessMode.READ_WRITE,   # primary_address: writable with HIGH authentication
        11: dlms.AccessMode.READ_WRITE,  # listening_window
    },
})
```

---

#### `MbusClient`
The M-Bus client object (its **COSEM ID=72**). It describes **a single slave meter connected to an M-Bus master** — defining the slave identification (address/ID/manufacturer/device type), capture configuration (period + capture record definition) and current state (access number/status/alarm/configuration word/key status). Each slave meter corresponds to one `MbusClient` instance.

```
MbusPortSetup (76)              MbusDiagnostic (77)
    ▲  mbus_port                    ▲ One per channel
    │  ┌─────────────────────────────────────────┐
    ├──┤  MbusClient (72) — one per slave meter        │
    │  │  capture_definition / capture_period    │
    │  │  identification / status / alarm        │
    │  └─────────────────────────────────────────┘
    │        8 methods ← implemented through the on_before_action hook
    ▼
MbusMasterPortSetup (74) — the master's own baud rate
```

> **⚠️ Completely different from `dlms.Client`**: `dlms.MbusClient` is a **data model object** (a CosemObject subclass placed in the server object model for remote reading); `dlms.Client` is a **communication engine** (actively connects to a remote DLMS device to perform read/write).

`Blue Book attributes`

| No. | Name | Type | Description |
|------|------|------|:--:|
| 1 | `logical_name` | octet-string(6) | Read-only, `bytes` |
| 2 | `mBusPort` | object-ref | Readable and writable, `mbus_port` (points to `MbusPortSetup`) |
| 3 | `captureDefinition` | array | Readable and writable, `capture_definition` (a list of `(bytes, bytes)` key-value pairs) |
| 4 | `capturePeriod` | uint32 | Readable and writable, `capture_period` (seconds) |
| 5 | `primaryAddress` | uint8 | Readable and writable, `primary_address` |
| 6 | `identificationNumber` | uint32 | Readable and writable (attr is marked read-only, but a Python setter exists), `identification_number` |
| 7 | `manufacturerID` | uint16 | Readable and writable, `manufacturer_id` |
| 8 | `dataHeaderVersion` | uint8 | Readable and writable, `version` |
| 9 | `deviceType` | uint8 | Readable and writable, `device_type` |
| 10 | `accessNumber` | uint8 | Readable and writable, `access_number` (VOLATILE) |
| 11 | `status` | uint8 | Readable and writable, `status` (VOLATILE) |
| 12 | `alarm` | uint8 | Readable and writable, `alarm` (VOLATILE) |
| 13 | `configuration` | uint16 | Readable and writable, `configuration` |
| 14 | `encryptionKeyStatus` | enum | Readable and writable, `encryption_key_status` |

> Attributes 6–12 and 14 are marked `READONLY`/`VOLATILE` in the attr_table (for DLMS client semantics), but **all Python setters exist** — because the data is written by Python hooks after being collected from the M-Bus hardware.


```python
import dlms
from dlms import AccessMode, Authentication

# ── Associate the port ──
port = dlms.MbusPortSetup("0.0.24.7.0.255")
port.primary_address = 1

client = dlms.MbusClient("0.0.24.1.0.255",
    mbus_port=port,
    access={
        dlms.Authentication.NONE: {2: dlms.AccessMode.READ_WRITE,
                                    3: dlms.AccessMode.READ_WRITE,
                                    4: dlms.AccessMode.READ_WRITE},
    })

# ── Attribute 2: mbus_port ──
print(client.mbus_port)         # <MbusPortSetup ...>
client.mbus_port = None         # Can be released
client.mbus_port = port         # Can be restored

# ── Attribute 3: capture_definition ──
client.capture_definition = [
    (b'\x02\x04', b'\x09\x06'),   # (data record key, value key)
    (b'\x01\x02\x03', b'\x01'),
]
for key, val in client.capture_definition:
    print(key, val)   # b'\x02\x04' b'\x09\x06' ...

# ── Attribute 4: capture_period ──
client.capture_period = 900   # 15 minutes

# ── Attribute 5: primary_address ──
client.primary_address = 1

# ── Attributes 6–9: slave identification ──
client.identification_number = 12345678
client.manufacturer_id = 0x4D41   # 'MA'
client.version = 1
client.device_type = 3            # GAS

# ── Attributes 10–12: running state ──
client.access_number = 5          # Incremented after each capture
client.status = 0x05
client.alarm = 0x01

# ── Attributes 13/14 ──
client.configuration = 0x0100
client.encryption_key_status = 2  # KEY_INUSE

# ── Capture action (the core)──
def on_capture(self, event):
    if event.index == 3:  # capture method
        # The actual M-Bus hardware read starts here
        # data = mbus_read(client.primary_address, client.capture_definition)
        # client.status = ...
        # client.access_number += 1
        return True
    return True

client.on_before_action = on_capture

```
`Constructor`

```python
MbusClient(logical_name: str, mbus_port: object = None, access: dict = None)
```
```python
import dlms
from dlms import AccessMode, Authentication

# ── Create the associated port first ──
port = dlms.MbusPortSetup("0.0.24.7.0.255")
port.primary_address = 1

# ── Instantiate MbusClient ──
client = dlms.MbusClient(
    "0.0.24.1.0.255",        # logical_name: OBIS code (required)
    mbus_port=port,          # Associate MbusPortSetup (optional; can be set later with client.mbus_port = port)
    access={                 # Instance-level permissions (optional)
        2: (AccessMode.READ,        Authentication.NONE),   # mbus_port
        3: (AccessMode.READ_WRITE,  Authentication.HIGH),   # capture_definition
        4: (AccessMode.READ_WRITE,  Authentication.HIGH),   # capture_period
    },
)
```
| Parameter | Type | No. | Default | Description |
|------|------|:--:|--------|------|
| `logical_name` | `str` | 1 | Required | OBIS code, such as `"0.0.24.1.0.255"` |
| `mbus_port` | DLMS object | 2 | `None` | Associated `MbusPortSetup` (or any DLMS object); on write, the C pointer is obtained automatically via `gx_from_mp` |
| `access` | `dict` | — | `None` | Instance-level permissions (not validated) |

`Python attributes at a glance`

| Attribute | Type | Writable | Description |
|------|------|:--:|------|
| `logical_name` | `bytes` | × | OBIS code (6 bytes) |
| `mbus_port` | `MbusPortSetup\|None` | √ | Port reference, stored twice (Python reference + C pointer `c_obj.mBusPort`). On read-back, the Python reference is preferred; otherwise a reverse lookup is performed via `find_python_object_by_c_ptr` |
| `capture_definition` | `list[(bytes,bytes)]` | √ | Capture record definition: a list of `(data_key_bytes, value_key_bytes)` pairs |
| `capture_period` | `int` | √ | Capture period (seconds) |
| `primary_address` | `int` | √ | Primary address of the slave |
| `identification_number` | `int` | √ | Identification number of the slave |
| `manufacturer_id` | `int` | √ | 2-byte manufacturer code |
| `version` | `int` | √ | Data header version |
| `device_type` | `int` | √ | Meter type |
| `access_number` | `int` | √ | Access number counter (incremented on every communication) |
| `status` | `int` | √ | Status byte of the slave |
| `alarm` | `int` | √ | Alarm byte of the slave |
| `configuration` | `int` | √ | 2-byte configuration word |
| `encryption_key_status` | `int` | √ | Encryption key status (`DLMS_MBUS_ENCRYPTION_KEY_STATUS`) |
| `on_before_read` | `Callable` | √ | Pre-read hook |
| `on_after_read` | `Callable` | √ | Post-read hook |
| `on_before_action` | `Callable` | √ | **Pre-action hook — the implementation entry point for the 8 methods** |
| `on_after_action` | `Callable` | √ | Post-action hook |
| `access_dict` | `dict` | √ | Instance-level access control |

`Methods (all dispatched through `on_before_action`)`

| No. | Method name | Description |
|------|--------|------|
| 1 | slave_install | Install the slave |
| 2 | slave_deinstall | Uninstall the slave |
| 3 | capture | Capture data (triggering a metered value update) |
| 4 | reset_alarm | Clear the alarm |
| 5 | synchronize_clock | Synchronize the clock |
| 6 | data_send | Send data |
| 7 | set_encryption_key | Set the encryption key |
| 8 | transfer_key | Transfer the key |

> All methods require an `on_before_action` handler to implement the actual M-Bus physical communication.
```python
def on_action(self, event):
    method_names = {1: "slave_install", 2: "slave_deinstall", 3: "capture",
                    4: "reset_alarm", 5: "synchronize_clock", 6: "data_send",
                    7: "set_encryption_key", 8: "transfer_key"}
    if event.index == 3:  # capture
        # TODO: Call the M-Bus hardware API to read slave data and write it into the attributes of this object
        return True   # Success
    return False  # Other methods are not implemented → rejected

client.on_before_action = on_action
```
`Access control`

```python
import dlms
from dlms import AccessMode, Authentication

client = dlms.MbusClient("0.0.24.1.0.255")

dlms.set_default_access(dlms.MbusClient, {
    dlms.Authentication.NONE: {
        2: dlms.AccessMode.READ,      # mbus_port
        4: dlms.AccessMode.READ,      # capture_period
    },
    dlms.Authentication.HIGH: {
        3: dlms.AccessMode.READ_WRITE,   # capture_definition
        4: dlms.AccessMode.READ_WRITE,   # capture_period
        5: dlms.AccessMode.READ_WRITE,   # primary_address
    },
    # Methods (1–8) are configured under the method index:
    # dlms.Authentication.HIGH: {1: dlms.AccessMode.AUTHENTICATED_WRITE, ...}
})
```

---

#### `MbusDiagnostic`
The M-Bus channel diagnostic object (its **COSEM ID=77**). It monitors the link quality of **a single M-Bus communication channel**: signal strength, channel ID, link status, broadcast frame count, transmitted/received frame statistics and the last capture time. It is usually paired with `MbusClient` — one `MbusDiagnostic` per channel.

> **Analogous to GsmDiagnostic**: `GsmDiagnostic` is the "signal dashboard" of the cellular network, and `MbusDiagnostic` is the "signal dashboard" of the M-Bus bus/wireless channel — both are passive data carriers whose values are refreshed from the hardware by hooks.

`Blue Book attributes`

| No. | Name | Type | Description |
|------|------|------|:--:|
| 1 | `logical_name` | octet-string(6) | Read-only, `bytes` |
| 2 | `receivedSignalStrength` | uint8 | Readable and writable, `received_signal_strength` (dBm/dBμV) |
| 3 | `channelId` | uint8 | Readable and writable, `channel_id` |
| 4 | `linkStatus` | enum | Readable and writable, `link_status` (`DLMS_MBUS_LINK_STATUS`) |
| 5 | `broadcastFrames` | array | Readable and writable, `broadcast_frames` (list of dicts) |
| 6 | `transmissions` | uint32 | Readable and writable, `transmissions` |
| 7 | `receivedFrames` | uint32 | Readable and writable, `received_frames` (passed validation) |
| 8 | `failedReceivedFrames` | uint32 | Readable and writable, `failed_received_frames` (failed validation) |
| 9 | `captureTime` | structure | Readable and writable, `capture_time` (dict) |

> The constructor has an `access` parameter (not validated). It is a CosemObject subclass with no `deinit` (`broadcastFrames` is managed by `arr_clear`, and `captureTime` is embedded).

```python
import dlms
from dlms import AccessMode, Authentication

diag = dlms.MbusDiagnostic("0.0.24.8.0.255")

# ── Attribute 1: logical_name ──
print(diag.logical_name)  # b'\x00\x00\x18\x08\x00\xff'

# ── Attribute 2: received_signal_strength ──
print(diag.received_signal_strength)  # 0 (default)
diag.received_signal_strength = 100   # dBμV

# ── Attribute 3: channel_id ──
diag.channel_id = 1

# ── Attribute 4: link_status ──
print(diag.link_status)   # 0 (NONE)
diag.link_status = 1      # NORMAL

# ── Attribute 5: broadcast_frames ──
diag.broadcast_frames = [
    {"client_id": 3, "counter": 7, "timestamp": (-1, -1, -1, 8, 0, 0)},
    {"client_id": 5, "counter": 20, "timestamp": None},
]
for f in diag.broadcast_frames:
    print(f["client_id"], f["counter"], f["timestamp"])

# ── Attributes 6–8: transmitted and received frame statistics ──
diag.transmissions = 0
diag.received_frames = 0
diag.failed_received_frames = 0

# ── Attribute 9: capture_time ──
diag.capture_time = {"attribute_id": 2, "timestamp": (2026, 3, 6, 12, 0, 0)}
print(diag.capture_time["attribute_id"])  # 2
print(diag.capture_time["timestamp"])     # (2026, 3, 6, 12, 0, 0)

# ── Hooks: refresh the signal strength (from the hardware) before reading ──
def on_before_read(sender, attr_index, context):
    if attr_index == 2:  # received_signal_strength
        # sender.received_signal_strength = mbus_get_rssi()
        pass
    return dlms.DLMSEvent.ALLOW

diag.on_before_read = on_before_read

# ── Hooks: reset action ──
def on_reset(sender, event):
    if event.index == 1:
        print("Reset counters requested")
        event.handled = 0   # Let Gurux clear the C-side counters
        return True
    return True

diag.on_before_action = on_reset
```

`Constructor`

```python
MbusDiagnostic(logical_name: str, access: dict = None)
```
| Parameter | Type | No. | Default | Description |
|------|------|:--:|--------|------|
| `logical_name` | `str` | 1 | Required | OBIS code, such as `"0.0.24.8.0.255"` |
| `access` | `dict` | — | `None` | Instance-level permissions, `{attr_index: (AccessMode, Authentication)}` (not validated) |

```python
import dlms
from dlms import AccessMode, Authentication

diag = dlms.MbusDiagnostic(
    "0.0.24.8.0.255",                       # logical_name (required)
    access={                                 # Instance-level permissions (optional)
        2: (AccessMode.READ,       Authentication.NONE),   # received_signal_strength
        3: (AccessMode.READ,       Authentication.NONE),   # channel_id
        4: (AccessMode.READ,       Authentication.NONE),   # link_status
        5: (AccessMode.READ_WRITE, Authentication.HIGH),   # broadcast_frames
        6: (AccessMode.READ,       Authentication.NONE),   # transmissions
        7: (AccessMode.READ,       Authentication.NONE),   # received_frames
        8: (AccessMode.READ,       Authentication.NONE),   # failed_received_frames
        9: (AccessMode.READ,       Authentication.NONE),   # capture_time
        1: (AccessMode.AUTHENTICATED_WRITE, Authentication.HIGH),  # reset method
    },
)
```
`Python attributes at a glance`

| Attribute | Type | Writable | Description |
|------|------|:--:|------|
| `logical_name` | `bytes` | × | OBIS code (6 bytes) |
| `received_signal_strength` | `int` | √ | Received signal strength (dBm / dBμV) |
| `channel_id` | `int` | √ | ID of the channel currently in use |
| `link_status` | `int` | √ | Link status (see the enumeration table) |
| `broadcast_frames` | `list[dict]` | √ | `[{"client_id": int, "counter": int, "timestamp": 6tuple}, ...]` |
| `transmissions` | `int` | √ | Number of frames sent (uint32) |
| `received_frames` | `int` | √ | Number of received frames that passed validation (uint32) |
| `failed_received_frames` | `int` | √ | Number of received frames that failed validation (uint32) |
| `capture_time` | `dict` | √ | `{"attribute_id": int, "timestamp": 6tuple}` |
| `on_before_read` | `Callable` | √ | Pre-read hook (refreshes signal strength etc.) |
| `on_after_read` | `Callable` | √ | Post-read hook |
| `on_before_action` | `Callable` | √ | **Pre-action hook — implementation entry point for method 1 `reset`** |
| `on_after_action` | `Callable` | √ | Post-action hook |
| `access_dict` | `dict` | √ | Instance-level access control |

`link_status enumeration (DLMS_MBUS_LINK_STATUS)`

| Value | Description |
|:--:|------|
| `0` | NONE — No data has ever been received |
| `1` | NORMAL — Normal |
| `2` | TEMPORARILY_INTERRUPTED — Temporarily interrupted |
| `3` | PERMANENTLY_INTERRUPTED — Permanently interrupted |

`broadcast_frames format`

```python
# Each item is a dict, and timestamp is a 6-tuple (-1 means wildcard)
diag.broadcast_frames = [
    {"client_id": 3, "counter": 7, "timestamp": (-1, -1, -1, 8, 0, 0)},
    {"client_id": 5, "counter": 20, "timestamp": None},   # timestamp can be omitted (None)
]
```

`capture_time format`

```python
# Indicates "the time of the last status change"
diag.capture_time = {"attribute_id": 2, "timestamp": (2026, 3, 6, 12, 0, 0)}
```
| Method number | Name | Description |
|:--:|------|------|
| 1 | `reset` | Resets the counters. **The default behavior is a no-op**; the actual clearing logic is written in the `on_before_action` hook. Unless you block it with `event.handled = 1`, Gurux also clears the C-side counters |

```python
def on_reset(self, event):
    if event.index == 1:  # reset
        # Reset the hardware counters here
        event.handled = 0   # 0=let Gurux also clear the C-side counters (default); 1=block the default
        return True
diag.on_before_action = on_reset
```

`Access control`

```python
import dlms
from dlms import AccessMode, Authentication

diag = dlms.MbusDiagnostic("0.0.24.8.0.255")

dlms.set_default_access(dlms.MbusDiagnostic, {
    dlms.Authentication.NONE: {
        2: dlms.AccessMode.READ,      # received_signal_strength
        3: dlms.AccessMode.READ,      # channel_id
        4: dlms.AccessMode.READ,      # link_status
        6: dlms.AccessMode.READ,      # transmissions
        7: dlms.AccessMode.READ,      # received_frames
        8: dlms.AccessMode.READ,      # failed_received_frames
    },
    dlms.Authentication.HIGH: {
        1: dlms.AccessMode.AUTHENTICATED_WRITE,  # The reset() method requires HIGH authentication
        5: dlms.AccessMode.READ_WRITE,           # broadcast_frames
    },
})
```

---
### G3-PLC Objects (ITU-T G.9903)

The following three objects provide the COSEM attribute structures of G3-PLC narrowband power line communication. **Important:** like the M-Bus objects, these are currently pure data holders — the `dlms` module exposes COSEM attribute structures so that DLMS clients can read configurations and statistics, **without implementing the G3-PLC transmission itself**. The application layer is responsible for attaching a G3-PLC modem through `GenericConnection` for physical layer communication and for filling the data obtained from the transport layer into these COSEM objects.

> **Note:** In the current version, G3-PLC action methods have no C-layer dispatch, so all actions must be implemented through `on_before_action` handlers.

---

#### `G3PlcMacCounters`

The G3-PLC MAC layer counter object (its **COSEM ID=90**). It records the MAC layer packet statistics of a device in a G3-PLC (ITU-T G.9903) power line communication network: numbers of transmitted/received data packets and command packets, CSMA collision failures, missing ACKs, bad CRCs and broadcast transmit/receive counts. All are `uint32_t` unsigned counters.

`Blue Book attributes`

| No. | Name | Type | Description |
|------|------|------|------|
| 1 | `logical_name` | octet-string(6) | OBIS code |
| 2 | `tx_data_packet_count` | uint32 | Total number of data packets sent |
| 3 | `rx_data_packet_count` | uint32 | Total number of data packets received |
| 4 | `tx_cmd_packet_count` | uint32 | Total number of command packets sent |
| 5 | `rx_cmd_packet_count` | uint32 | Total number of command packets received |
| 6 | `csma_fail_count` | uint32 | Number of CSMA failures |
| 7 | `csma_no_ack_count` | uint32 | Number of CSMA failures without receiving an ACK |
| 8 | `bad_crc_count` | uint32 | Number of frames with a bad CRC |
| 9 | `tx_data_broadcast_count` | uint32 | Number of broadcast data packets sent |
| 10 | `rx_data_broadcast_count` | uint32 | Number of broadcast data packets received |

`Constructor`

```python
G3PlcMacCounters(logical_name: str, access: dict = None)
```
```python
import dlms
from dlms import AccessMode, Authentication

counters = dlms.G3PlcMacCounters("0.0.29.1.0.255")

# ── Attribute 1: logical_name ──
print(counters.logical_name)  # b'\x00\x00\x1d\x01\x00\xff'

# ── Attributes 2–5: data/command packet statistics ──
counters.tx_data_packet_count = 100
counters.rx_data_packet_count = 98
counters.tx_cmd_packet_count = 20
counters.rx_cmd_packet_count = 19

# ── Attributes 6–8: communication quality indicators ──
counters.csma_fail_count = 3      # Channel collision
counters.csma_no_ack_count = 1    # No ACK
counters.bad_crc_count = 0        # Bad frame

# ── Attributes 9/10: broadcast statistics ──
counters.tx_data_broadcast_count = 5
counters.rx_data_broadcast_count = 4

# ── Pre-read hook: synchronize counters from the PHY ──
def on_before_read(sender, attr_index, context):
    # Read from the G3-PLC modem registers and update
    # sender.tx_data_packet_count = plc_get_counter(0x01)
    pass
    return dlms.DLMSEvent.ALLOW
counters.on_before_read = on_before_read

# ── reset action hook (the only implementation)──
def do_reset(sender, event):
    if event.index == 1:
        sender.tx_data_packet_count = 0
        sender.rx_data_packet_count = 0
        sender.tx_cmd_packet_count = 0
        sender.rx_cmd_packet_count = 0
        sender.csma_fail_count = 0
        sender.csma_no_ack_count = 0
        sender.bad_crc_count = 0
        sender.tx_data_broadcast_count = 0
        sender.rx_data_broadcast_count = 0
        # plc_reset_counters()  ← hardware clearing
        return True
    return True
counters.on_before_action = do_reset

```

`Python attributes at a glance`

| Attribute | Type | Writable | Description |
|------|------|:--:|------|
| `logical_name` | `bytes` | × | OBIS code (6 bytes) |
| `tx_data_packet_count` | `int` | √ | Number of data packets successfully sent |
| `rx_data_packet_count` | `int` | √ | Number of data packets successfully received |
| `tx_cmd_packet_count` | `int` | √ | Number of command packets successfully sent |
| `rx_cmd_packet_count` | `int` | √ | Number of command packets successfully received |
| `csma_fail_count` | `int` | √ | Number of times CSMA backoff reached `macMaxCSMABackoffs` (channel collision failures) |
| `csma_no_ack_count` | `int` | √ | Number of times a unicast data frame was sent without receiving an ACK |
| `bad_crc_count` | `int` | √ | Number of received frames with a bad CRC |
| `tx_data_broadcast_count` | `int` | √ | Number of broadcast frames sent |
| `rx_data_broadcast_count` | `int` | √ | Number of broadcast frames successfully received |
| `on_before_read` | `Callable` | √ | Pre-read hook (synchronizes counters from the PHY) |
| `on_after_read` | `Callable` | √ | Post-read hook |
| `on_before_action` | `Callable` | √ | **Pre-action hook — the only implementation of method 1 `reset`** |
| `on_after_action` | `Callable` | √ | Post-action hook |
| `access_dict` | `dict` | √ | Instance-level access control |



`Access control`

```python
import dlms
from dlms import AccessMode, Authentication

counters = dlms.G3PlcMacCounters("0.0.29.1.0.255")

dlms.set_default_access(dlms.G3PlcMacCounters, {
    dlms.Authentication.NONE: {
        2: dlms.AccessMode.READ,   # tx_data_packet_count
        3: dlms.AccessMode.READ,   # rx_data_packet_count
        4: dlms.AccessMode.READ,   # tx_cmd_packet_count
        5: dlms.AccessMode.READ,   # rx_cmd_packet_count
        6: dlms.AccessMode.READ,   # csma_fail_count
        7: dlms.AccessMode.READ,   # csma_no_ack_count
        8: dlms.AccessMode.READ,   # bad_crc_count
        9: dlms.AccessMode.READ,   # tx_data_broadcast_count
        10: dlms.AccessMode.READ,  # rx_data_broadcast_count
    },
    dlms.Authentication.HIGH: {
        1: dlms.AccessMode.AUTHENTICATED_WRITE,  # The reset() method requires HIGH authentication
    },
})
```

---

####  `G3PlcMacSetup`

The G3-PLC MAC layer configuration object (its **COSEM ID=91**). It configures the MAC layer parameters of a G3-PLC (ITU-T G.9903) power line communication device: network identity (short address/PAN ID/coordinator), encryption key table, CSMA backoff parameters, neighbour table, MAC position table and frame retries. **This object has the most attributes in the G3-PLC family** (25 attributes).

> **Data flow**: the G3-PLC MAC layer is implemented by modem hardware, and these parameters must be delivered to the PHY/MAC firmware to take effect. **Gurux only stores them and does not execute** — the real configuration logic (writing registers) must be done in hooks or in the application layer.

`Blue Book core attributes`

| No. | Name | Type | Description |
|------|------|------|------|
| 1 | `logical_name` | octet-string(6) | OBIS code |
| 2 | `short_address` | uint16 | MAC short address of this node |
| 3 | `rc_coord` | uint8 | Route cost to the coordinator |
| 4 | `pan_id` | uint16 | PAN identifier |
| 5 | `key_table` | ARRAY | Key table `[{"id": int, "key": bytes(16)}, ...]` (⏩ COMPLEX) |
| 6 | `frame_counter` | uint32 | Frame counter |
| 7 | `tone_mask` | bytes | Active subcarriers, a packed bit array |
| 8 | `tmr_ttl` | uint8 | TMR lifetime |
| 9 | `max_frame_retries` | uint8 | Maximum frame retransmissions |
| 10 | `neighbour_table_entry_ttl` | uint8 | Neighbour entry lifetime (seconds) |
| 11 | `neighbour_table` | ARRAY | Neighbour table `[{short_address, lqi, valid_time, ...}, ...]` (⏩ COMPLEX) |
|12 | `high_priority_window_size` | int | High-priority window size |
|13 |`cscm_fairness_limit` | int |CSCM fairness limit |
| 14|`beacon_randomization_window_length` | int | Beacon randomization window length |
|15/16 | `mac_a` / `mac_k` | int| MAC layer A/K parameters |
| 17|`min_cw_attempts` | int | Minimum contention window attempts |
| 18|`cenelec_legacy_mode` | int | CENELEC compatibility mode |
| 19|`fcc_legacy_mode` | int| FCC compatibility mode |
| 20|`max_be`  | int| Maximum backoff exponent |
| 21|`max_csma_backoffs` | int| Maximum CSMA backoffs |
| 22|`min_be` | int| Minimum backoff exponent |
| 23|`mac_broadcast_max_cw_enabled` | int | Broadcast maximum contention window switch (bool) |
| 24|`mac_transmit_atten` | int | Output attenuation (dB) |
| 25|`mac_pos_table` | list[dict] | `[{"short_address", "lqi", "valid_time"}]` |
| 26|`mac_duplicate_detection_ttl` | int | Duplicate frame detection time (seconds) |

`Constructor`

```python
G3PlcMacSetup(logical_name: str, access: dict = None)
```
```python
import dlms
from dlms import AccessMode, Authentication

mac = dlms.G3PlcMacSetup("0.0.29.0.0.255")

# ── Attributes 2–4: network identity ──
mac.short_address = 0x1001
mac.rc_coord = 0x0000
mac.pan_id = 0x1234

# ── Attribute 5: key_table ──
mac.key_table = [
    {"id": 1, "key": b"\x01\x02\x03\x04\x05\x06\x07\x08"},
    {"id": 2, "key": b"\x11\x12\x13\x14\x15\x16\x17\x18"},
]
for entry in mac.key_table:
    print(entry["id"], entry["key"])

# ── Attribute 6: frame_counter ──
mac.frame_counter = 0

# ── Attribute 7: tone_mask (bytes)──
mac.tone_mask = b"\xff\xff"   # Enable all subcarriers

# ── Attributes 8–14: timing parameters ──
mac.tmr_ttl = 60
mac.max_frame_retries = 3
mac.neighbour_table_entry_ttl = 600
mac.high_priority_window_size = 2
mac.cscm_fairness_limit = 1
mac.beacon_randomization_window_length = 2

# ── Attributes 15–24: CSMA and modes ──
mac.mac_a = 1
mac.mac_k = 8
mac.min_cw_attempts = 4
mac.cenelec_legacy_mode = 0
mac.fcc_legacy_mode = 0
mac.max_be = 8
mac.max_csma_backoffs = 4
mac.min_be = 3
mac.mac_broadcast_max_cw_enabled = 0
mac.mac_transmit_atten = 0

# ── Attribute 25: mac_pos_table ──
mac.mac_pos_table = [
    {"short_address": 0x1002, "lqi": 200, "valid_time": 300},
]

# ── Attribute 26: mac_duplicate_detection_ttl ──
mac.mac_duplicate_detection_ttl = 30

# ── Attribute 11: neighbour_table ──
mac.neighbour_table = [{
    "short_address": 0x1002,
    "payload_modulation_scheme": 1,
    "tone_map": b"\xff",
    "modulation": 1,
    "tx_gain": 0,
    "tx_res": 0,
    "tx_coeff": b"\x01\x02",
    "lqi": 200,
    "phase_differential": 0,
    "tmr_valid_time": 50,
    "no_data": 0,
}]
for n in mac.neighbour_table:
    print(n["short_address"], n["lqi"])

# ── get_neighbour_table action hook (the only implementation)──
def on_get_neighbour(self, event):
    if event.index == 1:
        # Read the real neighbour table from the G3-PLC hardware and write it into mac.neighbour_table
        # self.neighbour_table = plc_get_neighbours()
        return True
    return True
mac.on_before_action = on_get_neighbour

```

`Python attributes at a glance (hook callbacks)`

| Attribute | Type | Writable | Description |
|------|------|:--:|------|
| `on_before_read` | `Callable` | √ | Pre-read hook |
| `on_after_read` | `Callable` | √ | Post-read hook |
| `on_before_action` | `Callable` | √ | **Pre-action hook — the only implementation of method 1 `get_neighbour_table`** |
| `on_after_action` | `Callable` | √ | Post-action hook |
| `access_dict` | `dict` | √ | Instance-level access control |

> The neighbour table should be refreshed from the G3-PLC modem before the client reads it.

`Access control`

```python
import dlms
from dlms import AccessMode, Authentication

mac = dlms.G3PlcMacSetup("0.0.29.0.0.255")

dlms.set_default_access(dlms.G3PlcMacSetup, {
    dlms.Authentication.NONE: {
        2: dlms.AccessMode.READ,   # short_address
        4: dlms.AccessMode.READ,   # pan_id
        6: dlms.AccessMode.READ,   # frame_counter
    },
    dlms.Authentication.HIGH: {
        2: dlms.AccessMode.READ_WRITE,   # short_address: writable with HIGH authentication
        5: dlms.AccessMode.READ_WRITE,   # key_table: writable with HIGH authentication (key security)
        7: dlms.AccessMode.READ_WRITE,   # tone_mask
        1: dlms.AccessMode.AUTHENTICATED_WRITE,  # get_neighbour_table method
    },
})
```

---

#### `G3Plc6LoWPAN`

The G3-PLC 6LoWPAN adaptation layer configuration object (its **COSEM ID=92**). It manages the **6LoWPAN/LOADng routing configuration** of nodes in a G3-PLC (ITU-T G.9903) network: maximum hop count, weak link threshold, security level, prefix table, routing configuration/routing table, context information table, blacklist table, broadcast log table, group table, destination address table and LQI thresholds.

> **Position in the protocol stack**: `G3PlcMacSetup`(91) manages the MAC layer (CSMA/frame retries), and `G3Plc6LoWPAN`(92) manages the **6LoWPAN adaptation layer** above it (IPv6 compression + LOADng routing). Every field has a corresponding PIB attribute (0x02–0xF0), which is finally written into the G3-PLC modem registers to take effect.

`Blue Book core attributes`

| No. | Name | Type | Description |
|------|------|------|------|
| 1 | `logical_name` | octet-string(6) | OBIS code |
| 2 | `max_hops` | uint8 | Maximum LOADng routing hops (PIB 0x02) |
| 3 | `weak_lqi_value` | uint8 | LQI threshold of a "weak link" (PIB 0x04 low threshold) |
| 4 | `security_level` | uint8 | Minimum security level of adaptation frames |
| 5 | `prefix_table` | bytes | PAN prefix list (⏩ COMPLEX) |
| 6 | `routing_configuration` | ARRAY | LOADng routing parameters, a 14-field dict (⏩ COMPLEX) |
| 7 | `broadcast_log_table_entry_ttl` | uint16 | Broadcast log TTL (minutes) |
| 8 | `routing_table` | ARRAY | LOADng routing table `[{destination, next_hop, cost, hop_count, weak_link_count, valid_time}]` (⏩ COMPLEX) |
| 9 | `context_information_table` | ARRAY | 6LoWPAN context information `[{cid, context_length, context, compression, valid_lifetime}]` (⏩ COMPLEX) |
| 10 | `blacklist_table` | ARRAY | Blacklisted neighbours `[{neighbour_address, valid_time}]` (⏩ COMPLEX) |
| 11 | `broadcast_log_table` | ARRAY | Broadcast log `[{source_address, sequence_number, valid_time}]` (⏩ COMPLEX) |
| 12 | `group_table` | ARRAY | Group addresses registered by this device (a uint16 list) (⏩ COMPLEX) |
| 13 | `max_join_wait_time` | uint16 | Network join timeout (seconds, LBD, PIB 0x20) |
| 14 | `path_discovery_time` | uint8 | Path discovery timeout (seconds, PIB 0x21) |
| 15 | `active_key_index` | uint8 | Active GMK key index (PIB 0x22) |
| 16 | `metric_type` | uint8 | LOADng routing metric type (PIB 0x03) |
| 17 | `coord_short_address` | uint16 | Coordinator short address (PIB 0x08) |
| 18 | `disable_default_routing` | uint8 | 1=disable the LOADng default route (PIB 0xF0) |
| 19 | `device_type` | uint8 | Device type (`DLMS_PAN_DEVICE_TYPE`, PIB 0x10) |
| 20 | `default_coord_route_enabled` | uint8 | 1=create a default route to the coordinator (PIB 0x24) |
| 21 | `destination_address` | ARRAY | List of addresses for which this router provides connectivity (uint16) (⏩ COMPLEX, PIB 0x23) |
| 22 | `low_lqi` | uint8 | Low LQI threshold (PIB 0x04) |
| 23 | `high_lqi` | uint8 | High LQI threshold (PIB 0x04) |

> **All 22 attributes are exposed** (numbers 2–23). The constructor has an `access` parameter (not validated), and it is a CosemObject subclass. **There are no COSEM action methods** (class 92 defines no method, so `on_before_action`/`on_after_action` are never triggered).
`Constructor`

```python
G3Plc6LoWPAN(logical_name: str, access: dict = None)
```
```python
import dlms
from dlms import AccessMode, Authentication

pan = dlms.G3Plc6LoWPAN("0.0.29.2.0.255")

# ── Attribute 1: logical_name ──
print(pan.logical_name)  # b'\x00\x00\x1d\x02\x00\xff'

# ── Attributes 2–4: basic parameters ──
pan.max_hops = 8
pan.weak_lqi_value = 150
pan.security_level = 5

# ── Attribute 5: prefix_table ──
pan.prefix_table = b"\x20\x01\x0d\xb8"  # Prefix bytes

# ── Attribute 6: routing_configuration (14 fields)──
pan.routing_configuration = [{
    "net_traversal_time": 30,
    "routing_table_entry_ttl": 300,
    "kr": 3, "km": 2, "kc": 3, "kq": 2, "kh": 3, "krt": 2,
    "rreq_retries": 3,
    "rreq_req_wait": 5,
    "blacklist_table_entry_ttl": 600,
    "unicast_rreq_gen_enable": 1,
    "rlc_enabled": 1,
    "add_rev_link_cost": 1,
}]

# ── Attributes 7/13–18: timing and routing ──
pan.broadcast_log_table_entry_ttl = 30
pan.max_join_wait_time = 60
pan.path_discovery_time = 5
pan.active_key_index = 1
pan.metric_type = 0
pan.coord_short_address = 0x0000
pan.disable_default_routing = 0
pan.device_type = 2
pan.default_coord_route_enabled = 1

# ── Attribute 8: routing_table (6 fields)──
pan.routing_table = [{
    "destination_address": 0x1002,
    "next_hop_address": 0x1003,
    "route_cost": 10,
    "hop_count": 2,
    "weak_link_count": 0,
    "valid_time": 300,
}]

# ── Attribute 9: context_information_table (5 fields)──
pan.context_information_table = [{
    "cid": 1,
    "context_length": 8,
    "context": b"\x20\x01\x0d\xb8\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00",
    "compression": 1,
    "valid_lifetime": 600,
}]

# ── Attributes 10/11: blacklist & broadcast log ──
pan.blacklist_table = [{"neighbour_address": 0x2001, "valid_time": 600}]
pan.broadcast_log_table = [{"source_address": 0x1001, "sequence_number": 5, "valid_time": 30}]

# ── Attributes 12/21: group table & destination address (uint16 lists)──
pan.group_table = [0x0001, 0x0002]
pan.destination_address = [0x1001, 0x1002]

# ── Attributes 22/23: LQI thresholds ──
pan.low_lqi = 100
pan.high_lqi = 200

```

`Python attributes at a glance`

| Attribute | Type | Writable | Description |
|------|------|:--:|------|
| `on_before_read` | `Callable` | √ | Pre-read hook |
| `on_after_read` | `Callable` | √ | Post-read hook |
| `access_dict` | `dict` | √ | Instance-level access control |

`Substructure dict formats`

| Table | Number of fields | Keys |
|------|:--:|------|
| `routing_configuration` | 14 | `net_traversal_time`, `routing_table_entry_ttl`, `kr`, `km`, `kc`, `kq`, `kh`, `krt`, `rreq_retries`, `rreq_req_wait`, `blacklist_table_entry_ttl`, `unicast_rreq_gen_enable`, `rlc_enabled`, `add_rev_link_cost` |
| `routing_table` | 6 | `destination_address`, `next_hop_address`, `route_cost`, `hop_count`, `weak_link_count`, `valid_time` |
| `context_information_table` | 5 | `cid`, `context_length`, `context`(bytes,16), `compression`, `valid_lifetime` |
| `blacklist_table` | 2 | `neighbour_address`, `valid_time` |
| `broadcast_log_table` | 3 | `source_address`, `sequence_number`, `valid_time` |

`Access control`

```python
import dlms
from dlms import AccessMode, Authentication

pan = dlms.G3Plc6LoWPAN("0.0.29.2.0.255")

dlms.set_default_access(dlms.G3Plc6LoWPAN, {
    dlms.Authentication.NONE: {
        2: dlms.AccessMode.READ,   # max_hops
        8: dlms.AccessMode.READ,   # routing_table
        19: dlms.AccessMode.READ,  # device_type
    },
    dlms.Authentication.HIGH: {
        2: dlms.AccessMode.READ_WRITE,   # max_hops: writable with HIGH authentication
        6: dlms.AccessMode.READ_WRITE,   # routing_configuration
        8: dlms.AccessMode.READ_WRITE,   # routing_table
        9: dlms.AccessMode.READ_WRITE,   # context_information_table
    },
})
```

---
### Prepayment Subsystem

The prepayment subsystem consists of four cooperating classes:

| Class ID | Class name | OBIS | Role |
|-------|------|------|------|
| 111 | `Account` | `0.0.19.0.0.255` | Top-level controller, chaining Credit / Charge / TokenGateway |
| 112 | `Credit` | `0.0.19.10.0.255` | Credit (balance) management |
| 113 | `Charge` | `0.0.19.20.0.255` | Consumption-based charge calculation |
| 115 | `TokenGateway` | `0.0.19.40.0.255` | Token entry, verification and execution |

> **Important**: these four classes **have no C-side action dispatch**. All method handling must be implemented on the Python side through `on_before_action` callbacks.

---

`Data flow overview`

```
Client/keypad → TokenGateway.enter(token)
                         ↓
              on_before_action verifies the token
                         ↓
              TokenGateway.token / time / status updated
                         ↓
              Account, according to token_gateway_configurations,
              distributes the amount proportionally to the corresponding Credit
                         ↓
              Credit.current_credit_amount increased
              Credit.status updated
                         ↓
              Account recalculates available_credit /
              current_credit_status
                         ↓
              Charge.collect() → deducts the Credit balance according to the tariff
```

---

#### `TokenGateway`

The **Token gateway** object in prepayment metering, with the typical OBIS code `0.0.19.40.0.255`. It manages the whole process of top-up tokens: **entry (enter) → verification (verify) → execution (execute)**. It receives top-up tokens delivered remotely, locally or manually, records the last processed token and its metadata, and exposes the resulting credit to objects such as `Credit` / `Account`.

`Blue Book attributes`

| No. | Python name | Type | Description |
|------|-------------|------|------|
| 1 | `logical_name` | octet-string(6) | OBIS code, read-only |
| 2 | `token` | `bytes` | Raw data of the last accepted token |
| 3 | `time` | `tuple(6)` | Token processing time `(year,month,day,hour,minute,second)` |
| 4 | `descriptions` | `list[str]` | Token description list (each description is a string) |
| 5 | `delivery_method` | `TokenDelivery` | Token delivery method (REMOTE / LOCAL / MANUAL) |
| 6 | `status` | `TokenStatusCode` | Token processing status code |
| 7 | `data_value` | `bytes` | Additional data in the form of a bit array |

` Methods (all must be implemented through `on_before_action`)`

| No. | Name | Description |
|------|------|------|
| 1 | `enter` | Entry of the token |
| 2 | `verify` | Verification of the token |
| 3 | `execute` | Execution of the token |

`Constructor`

```python
TokenGateway(logical_name: str, access: dict = None)
```
```python
import dlms
from dlms import AccessMode, Authentication

gw = dlms.TokenGateway("0.0.19.40.0.255",access={2: (AccessMode.READ_WRITE, Authentication.HIGH)})

# ── Attribute 1: logical_name ──
print(gw.logical_name)  # "0.0.19.40.0.255"

# ── Attribute 2: token (raw data of the last processed token)──
gw.token = b"\x12\x34\x56\x78"

# ── Attribute 3: time (processing timestamp)──
gw.time = (2024, 1, 15, 10, 30, 0)

# ── Attribute 4: descriptions (list of credit type descriptions)──
gw.descriptions = ["Gas meter token", "Electric token"]

# ── Attribute 5: delivery_method (delivery method)──
gw.delivery_method = dlms.TokenDelivery.REMOTE

# ── Attribute 6: status (processing status)──
gw.status = dlms.TokenStatusCode.FORMAT_OK

# ── Attribute 7: data_value (processed bit data)──
gw.data_value = b"\x01\x02"

# ── Method handling: unified entry point for enter(1) / verify(2) / execute(3) ──
def on_token_action(self, event):
    if event.index == 1:   # enter
        raw = self.token
        print("[TokenGateway] enter token={!r}".format(raw))
        if raw and raw[0] != 0x00:
            self.status = dlms.TokenStatusCode.VALIDATION_OK
            self.time = (2025, 6, 15, 10, 30, 0)
        else:
            self.status = dlms.TokenStatusCode.TOKEN_FORMAT_FAILURE
    elif event.index == 2: # verify
        # ...decryption / STS verification logic...
        self.status = dlms.TokenStatusCode.AUTHENTICATION_OK
    elif event.index == 3: # execute
        # ...parse the token amount and update the corresponding Credit...
        self.status = dlms.TokenStatusCode.TOKEN_EXECUTION_OK
    return True

gw.on_before_action = on_token_action
```

| Method | COSEM method | Description |
|------|-----------|------|
| `enter` | 1 | Enter a top-up token (standard entry point) |
| `verify` | 2 | Verify the validity of the token |
| `execute` | 3 | Execute the token and update the credit to the `Credit` object |

> **Important**: **all three** methods are dispatched through `on_before_action`, and the processing logic must be implemented by yourself. Gurux's native implementation handles only method 1 (`enter`) and reports errors for 2/3; this port marks them all as handled to keep behavior consistent.

Enumeration: `TokenStatusCode`

Token processing result codes (corresponding to `DLMS_TOKEN_STATUS_CODE_*`), accessible through `dlms.TokenStatusCode`:

| Constant | Value | Description |
|------|----|------|
| `TokenStatusCode.FORMAT_OK` | `0` | Format is correct |
| `TokenStatusCode.AUTHENTICATION_OK` | `1` | Authentication passed |
| `TokenStatusCode.VALIDATION_OK` | `2` | Validation passed |
| `TokenStatusCode.TOKEN_EXECUTION_OK` | `3` | Execution succeeded |
| `TokenStatusCode.TOKEN_FORMAT_FAILURE` | `4` | Format error |
| `TokenStatusCode.AUTHENTICATION_FAILURE` | `5` | Authentication failure |
| `TokenStatusCode.VALIDATION_RESULT_FAILURE` | `6` | Validation result failure |
| `TokenStatusCode.TOKEN_EXECUTION_RESULT_FAILURE` | `7` | Execution result failure |
| `TokenStatusCode.TOKEN_RECEIVED` | `8` | Token received (pending processing) |

Enumeration: `TokenDelivery`

Token delivery channels (corresponding to `DLMS_TOKEN_DELIVERY_*`), accessible through `dlms.TokenDelivery`:

| Constant | Value | Description |
|------|----|------|
| `TokenDelivery.REMOTE` | `0` | Remote delivery (such as over the communication network) |
| `TokenDelivery.LOCAL` | `1` | Local delivery (such as keypad/local interface entry) |
| `TokenDelivery.MANUAL` | `2` | Manual delivery (such as manual meter reading input) |

| Parameter | Type | Default | Description |
|------|------|--------|------|
| `logical_name` | `str` | Required | OBIS code string, such as `"0.0.19.40.0.255"` |
| `access` | `dict` | `None` | Instance-level permissions, in the format `{auth: {attr_index: AccessMode}}` |

`Python attributes at a glance`

| Attribute | Type | Writable | Description |
|------|------|:--:|------|
| `on_before_read` | `Callable` | √ | Pre-read hook (inherited from CosemObject) |
| `on_after_read` | `Callable` | √ | Post-read hook (inherited from CosemObject) |
| `on_before_write` | `Callable` | √ | Pre-write hook (inherited from CosemObject) |
| `on_after_write` | `Callable` | √ | Post-write hook (inherited from CosemObject) |
| `on_before_action` | `Callable` | √ | Pre-action hook (**the implementation entry point for all methods**) |
| `on_after_action` | `Callable` | √ | Post-action hook (inherited from CosemObject) |
| `access_dict` | `dict` | √ | Instance-level access control |

`Access control`

```python
import dlms
# Specify it in the constructor
gateway = dlms.TokenGateway("0.0.19.40.0.255",
    access={2: (AccessMode.READ_WRITE, Authentication.HIGH)})

# Or modify it afterwards
gateway.access_dict = {2: (AccessMode.READ_WRITE, Authentication.HIGH)}
```

`Typical use cases`

| Scenario | Example |
|------|------|
| Remote top-up delivery | `delivery_method = TokenDelivery.REMOTE` |
| Local keypad entry | `delivery_method = TokenDelivery.LOCAL` |
| Reporting a validation failure | `status = TokenStatusCode.AUTHENTICATION_FAILURE` |

---

#### `Credit`

The **credit** object in prepayment metering, with the typical OBIS code `0.0.19.10.0.255`. It manages the balance and configuration of a single top-up credit: tracking the current balance (`current_credit_amount`), and defining the credit type, priority, alarm threshold, arrears limit and other parameters. Multiple `Credit` objects can exist under one `Account`, and together with `TokenGateway` / `Charge` they complete the whole top-up → deduction flow.

`Blue Book attributes`

| No. | Name | Type | Description |
|------|------|------|------|
| 1 | `logical_name` | octet-string(6) | OBIS code, read-only |
| 2 | `current_credit_amount` | int32 | Current credit balance (signed) |
| 3 | `type` | enum | Credit type (`CreditType`) |
| 4 | `priority` | uint8 | Priority (the smaller the value, the earlier it is consumed) |
| 5 | `warning_threshold` | int32 | Low-balance warning threshold |
| 6 | `limit` | int32 | Lower balance limit (can be negative, indicating the allowed debt amount) |
| 7 | `credit_configuration` | bitmask | Credit configuration bitmask (`CreditConfiguration`) |
| 8 | `status` | uint8 | Credit lifecycle status (`CreditStatus`, ⏩ VOLATILE) |
| 9 | `preset_credit_amount` | int32 | Preset credit amount (loaded on the next top-up) |
| 10 | `credit_available_threshold` | int32 | Credit availability threshold (blocked below this value) |
| 11 | `period` | octet-string | Period time `(year, month, day, hour, min, sec)` |

`Constructor`

```python
Credit(logical_name: str, access: dict = None)
```

```python
import dlms
from dlms import AccessMode, Authentication

credit = dlms.Credit("0.0.19.10.0.255", access={2: (AccessMode.READ_WRITE, Authentication.HIGH)})

# ── Attribute 1: logical_name ──
print(credit.logical_name)  # "0.0.19.10.0.255"

# ── Attribute 2: current_credit_amount (current balance)──
credit.current_credit_amount = 5000

# ── Attribute 3: type (credit type)──
credit.type = dlms.CreditType.TOKEN

# ── Attribute 4: priority (the smaller the value, the earlier it is consumed)──
credit.priority = 1

# ── Attribute 5: warning_threshold (warning threshold)──
credit.warning_threshold = 500

# ── Attribute 6: limit (lower limit; a debt of 200 is allowed)──
credit.limit = -200

# ── Attribute 7: credit_configuration (configuration bitmask, combinable)──
credit.credit_configuration = (dlms.CreditConfiguration.VISUAL |
                               dlms.CreditConfiguration.TOKENS)

# ── Attribute 8: status (lifecycle status)──
credit.status = dlms.CreditStatus.ENABLED

# ── Attribute 9: preset_credit_amount (preset top-up amount)──
credit.preset_credit_amount = 10000

# ── Attribute 10: credit_available_threshold (availability threshold)──
credit.credit_available_threshold = 100

# ── Attribute 11: period (period time)──
credit.period = (2024, 1, 1, 0, 0, 0)

# ── Method handling: update_amount(1) / set_amount_to_value(2) / invoke_credit(3) ──
def on_credit_action(self, event):
    if event.index == 1:   # update_amount: adjust the balance by an increment
        delta = event.parameters if isinstance(event.parameters, int) else 0
        self.current_credit_amount += delta
        print("[Credit] update_amount delta={} balance={}".format(
            delta, self.current_credit_amount))
    elif event.index == 2: # set_amount_to_value: set it to an absolute value
        self.current_credit_amount = event.parameters
        print("[Credit] set_amount_to_value balance={}".format(
            self.current_credit_amount))
    elif event.index == 3: # invoke_credit: top up from the preset amount
        self.current_credit_amount += self.preset_credit_amount
        self.status = dlms.CreditStatus.IN_USE
        print("[Credit] invoke_credit balance={}".format(
            self.current_credit_amount))
    return True

credit.on_before_action = on_credit_action
```

`Methods (COSEM actions)`

| Method | COSEM method | Description |
|------|-----------|------|
| `update_amount` | 1 | Adjusts the current credit balance by an increment (delta can be negative) |
| `set_amount_to_value` | 2 | Sets the balance to the specified absolute value |
| `invoke_credit` | 3 | Activates the credit: loads the top-up amount from `preset_credit_amount` |

> **Important**: **all three** methods are dispatched through `on_before_action`, and the processing logic must be implemented by yourself (the C layer uniformly sets `e->handled=1` in events.c).

Enumeration: `CreditType`

Credit types (corresponding to `DLMS_CREDIT_TYPE_*`), accessible through `dlms.CreditType`:

| Constant | Value | Description |
|------|----|------|
| `CreditType.TOKEN` | `0` | Token credit (credit brought by a top-up token) |
| `CreditType.RESERVED` | `1` | Reserved credit |
| `CreditType.EMERGENCY` | `2` | Emergency credit (temporary power supply after arrears disconnection) |
| `CreditType.TIME_BASED` | `3` | Time-based credit |
| `CreditType.CONSUMPTION_BASED` | `4` | Consumption-based credit |

Enumeration: `CreditStatus`

Credit lifecycle statuses (corresponding to `DLMS_CREDIT_STATUS_*`), accessible through `dlms.CreditStatus`:

| Constant | Value | Description |
|------|----|------|
| `CreditStatus.ENABLED` | `0` | Enabled |
| `CreditStatus.SELECTABLE` | `1` | Can be selected/activated |
| `CreditStatus.INVOKED` | `2` | Invoked/activated |
| `CreditStatus.IN_USE` | `3` | In use |
| `CreditStatus.CONSUMED` | `4` | Consumed |

Enumeration: `CreditConfiguration`

Credit configuration bitmask (corresponding to `DLMS_CREDIT_CONFIGURATION_*`), accessible through `dlms.CreditConfiguration`; multiple values can be ORed:

| Constant | Value | Description |
|------|----|------|
| `CreditConfiguration.NONE` | `0x00` | No configuration |
| `CreditConfiguration.VISUAL` | `0x01` | Visual indication required |
| `CreditConfiguration.CONFIRMATION` | `0x02` | Confirmation required before activation |
| `CreditConfiguration.PAID_BACK` | `0x04` | The credit amount must be repaid |
| `CreditConfiguration.RESETTABLE` | `0x08` | Resettable |
| `CreditConfiguration.TOKENS` | `0x10` | Token top-ups are accepted |

```python
credit.credit_configuration = (dlms.CreditConfiguration.VISUAL |
                               dlms.CreditConfiguration.TOKENS)
```

Enumeration: `CreditCollectionConfiguration`

Credit collection condition bitmask (corresponding to `DLMS_CREDIT_COLLECTION_CONFIGURATION_*`), accessible through `dlms.CreditCollectionConfiguration`; multiple values can be ORed:

| Constant | Value | Description |
|------|----|------|
| `CreditCollectionConfiguration.NONE` | `0x00` | None |
| `CreditCollectionConfiguration.DISCONNECTED` | `0x01` | Collected in the disconnected state |
| `CreditCollectionConfiguration.LOAD_LIMITING` | `0x02` | Collected in the load limiting state |
| `CreditCollectionConfiguration.FRIENDLY_CREDIT` | `0x04` | Friendly credit (delayed disconnection) |

`Python attributes at a glance`

| Attribute | Type | Writable | Description |
|------|------|:--:|------|
| `on_before_read` | `Callable` | √ | Pre-read hook (inherited from CosemObject) |
| `on_after_read` | `Callable` | √ | Post-read hook (inherited from CosemObject) |
| `on_before_write` | `Callable` | √ | Pre-write hook (inherited from CosemObject) |
| `on_after_write` | `Callable` | √ | Post-write hook (inherited from CosemObject) |
| `on_before_action` | `Callable` | √ | Pre-action hook (**the implementation entry point for all methods**) |
| `on_after_action` | `Callable` | √ | Post-action hook (inherited from CosemObject) |
| `access_dict` | `dict` | ✅ | Instance-level access control |

`Access control`

```python
import dlms
from dlms import AccessMode, Authentication

# Specify it in the constructor
credit = dlms.Credit("0.0.19.10.0.255",
    access={2: (AccessMode.READ_WRITE, Authentication.HIGH)})

# Or modify it afterwards
credit.access_dict = {2: (AccessMode.READ_WRITE, Authentication.HIGH)}
```

`Typical use cases`

| Scenario | Example |
|------|------|
| Token top-up credit | `type = CreditType.TOKEN`, `credit_configuration \|= TOKENS` |
| Emergency power supply | `type = CreditType.EMERGENCY` |
| Allow arrears | `limit = -200` |
| Activate after top-up | `invoke_credit` (method 3, loaded from `preset_credit_amount`) |
---

#### `Charge`

The **charge** object in prepayment metering, with the typical OBIS code `0.0.19.20.0.255`. Based on energy/consumption, it calculates the charge through the tariff tables (`unit_charge_active` / `unit_charge_passive`) and accumulates the result into the aggregated debt (`total_amount_remaining`) of `Account`. Multiple `Charge` objects (for different billing items) can exist under one `Account`, and together with `Credit` / `TokenGateway` they complete the whole top-up → deduction flow.

`Blue Book attributes`

| No. | Name | Type | Description |
|------|------|------|------|
| 1 | `logical_name` | octet-string(6) | OBIS code, read-only |
| 2 | `total_amount_paid` | int32 | Cumulative amount paid (signed) |
| 3 | `charge_type` | enum | Charge type (`ChargeType`) |
| 4 | `priority` | uint8 | Priority (determines the order in which charge items are applied) |
| 5 | `unit_charge_active` | structure | Currently effective tariff table (⏩ COMPLEX) |
| 6 | `unit_charge_passive` | structure | Tariff table pending effect (next period) (⏩ COMPLEX) |
| 7 | `unit_charge_activation_time` | octet-string | Time when passive becomes active `(year, month, day, hour, min, sec)` |
| 8 | `period` | uint32 | Charging period (seconds) |
| 9 | `charge_configuration` | bitmask | Charge configuration bitmask (`ChargeConfiguration`) |
| 10 | `last_collection_time` | octet-string | Time of the last charge collection `(year, month, day, hour, min, sec)` |
| 11 | `last_collection_amount` | int32 | Amount collected at the last charge collection |
| 12 | `total_amount_remaining` | int32 | Remaining amount owed (signed) |
| 13 | `proportion` | uint16 | Proportionality factor (0~65535) |

`Constructor`

```python
Charge(logical_name: str, access: dict = None)
```
```python
import dlms
from dlms import AccessMode, Authentication
energy_register = dlms.ExtendedRegister("1.1.1.8.0.255")
charge = dlms.Charge("0.0.19.20.0.255", access={2: (AccessMode.READ_WRITE, Authentication.HIGH)})

# ── Attribute 1: logical_name ──
print(charge.logical_name)  # "0.0.19.20.0.255"

# ── Attribute 2: total_amount_paid (cumulative amount paid)──
charge.total_amount_paid = 5000

# ── Attribute 3: charge_type (charge type)──
charge.charge_type = dlms.ChargeType.CONSUMPTION_BASED_COLLECTION

# ── Attribute 4: priority (the smaller the value, the earlier it is applied)──
charge.priority = 1

# ── Attribute 5: unit_charge_active (currently effective tariff table)──
charge.unit_charge_active = {
    "charge_per_unit_scaling": {"commodity_scale": 0, "price_scale": 2},
    "commodity": {"target": energy_register, "attribute_index": 2},
    "charge_tables": [
        {"index": b"\x01", "charge_per_unit": 100},
        {"index": b"\x02", "charge_per_unit": 200},
    ],
}

# ── Attribute 6: unit_charge_passive (tariff table pending effect)──
charge.unit_charge_passive = {
    "charge_per_unit_scaling": {"commodity_scale": 0, "price_scale": 3},
    "commodity": {"target": None, "attribute_index": 0},
    "charge_tables": [
        {"index": b"\x03", "charge_per_unit": 300},
    ],
}

# ── Attribute 7: unit_charge_activation_time (passive activation time)──
charge.unit_charge_activation_time = (2024, 7, 1, 0, 0, 0)

# ── Attribute 8: period (charging period, seconds)──
charge.period = 3600

# ── Attribute 9: charge_configuration (configuration bitmask, combinable)──
charge.charge_configuration = dlms.ChargeConfiguration.CONTINUOUS_COLLECTION

# ── Attribute 10: last_collection_time (time of the last collection)──
charge.last_collection_time = (2024, 6, 30, 23, 59, 59)

# ── Attribute 11: last_collection_amount (amount of the last collection)──
charge.last_collection_amount = 350

# ── Attribute 12: total_amount_remaining (remaining amount owed)──
charge.total_amount_remaining = 1200

# ── Attribute 13: proportion (proportionality factor)──
charge.proportion = 100

# ── Method handling: update_unit_charge(1) / activate(2) / collect(3) ──
def on_charge_action(self, event):
    if event.index == 1:   # update_unit_charge: copy passive to active
        self.unit_charge_active = self.unit_charge_passive
        print("[Charge] update_unit_charge")
    elif event.index == 2: # activate: activate passive immediately
        self.unit_charge_active = self.unit_charge_passive
        print("[Charge] activate")
    elif event.index == 3: # collect: perform one charge collection
        # ...read the consumption from commodity.target and calculate it according to the tariff table...
        # self.total_amount_remaining += collected
        # self.last_collection_amount = collected
        print("[Charge] collect")
    elif event.index == 4: # update_last_collection_time
        self.last_collection_time = (2024, 7, 1, 0, 0, 0)
        print("[Charge] update_last_collection_time")
    elif event.index == 5: # update_total_amount_remaining
        # self.total_amount_remaining = ...
        print("[Charge] update_total_amount_remaining")
    elif event.index == 6: # set_total_amount_paid
        self.total_amount_paid = 0
        print("[Charge] set_total_amount_paid")
    return True

charge.on_before_action = on_charge_action

```

`Methods (all must be implemented through `on_before_action`)`
| Method | COSEM method | Description |
|------|-----------|------|
| `update_unit_charge` | 1 | Copies the passive tariff table to active |
| `activate` | 2 | Activates the passive tariff table immediately |
| `collect` | 3 | Performs one charge collection cycle |
| `update_last_collection_time` | 4 | Updates the time of the last collection |
| `update_total_amount_remaining` | 5 | Recalculates the remaining amount owed |
| `set_total_amount_paid` | 6 | Resets the amount-paid counter |

> **Important**: **all** methods are dispatched through `on_before_action`, and the processing logic must be implemented by yourself (the C layer uniformly sets `e->handled=1` in events.c).

Enumeration: `ChargeType`

Charge collection methods (corresponding to `DLMS_CHARGE_TYPE_*`), accessible through `dlms.ChargeType`:

| Constant | Value | Description |
|------|----|------|
| `ChargeType.CONSUMPTION_BASED_COLLECTION` | `0` | Charged by consumption |
| `ChargeType.TIME_BASED_COLLECTION` | `1` | Charged by time |
| `ChargeType.PAYMENT_EVENT_BASED_COLLECTION` | `2` | Charged by payment events |

Enumeration: `ChargeConfiguration`

Charge configuration bitmask (corresponding to `DLMS_CHARGE_CONFIGURATION_*`), accessible through `dlms.ChargeConfiguration`; multiple values can be ORed:

| Constant | Value | Description |
|------|----|------|
| `ChargeConfiguration.NONE` | `0x00` | No configuration |
| `ChargeConfiguration.PERCENTAGE_BASED_COLLECTION` | `0x01` | Charged by percentage |
| `ChargeConfiguration.CONTINUOUS_COLLECTION` | `0x02` | Continuous charging |

`unit_charge_active` / `unit_charge_passive` dictionary structure

Both tariff table attributes use the same dict structure:

```python
{
    "charge_per_unit_scaling": {"commodity_scale": int, "price_scale": int},
    "commodity":               {"target": dlms_obj_or_none, "attribute_index": int},
    "charge_tables":           [{"index": bytes, "charge_per_unit": int}, ...]
}
```

| Key | Type | Description |
|----|------|------|
| `charge_per_unit_scaling` | `dict` | Measurement scaling: `commodity_scale` (commodity scaling, int8), `price_scale` (price scaling, int8) |
| `commodity` | `dict` | Associated commodity object: `target` (DLMS object reference, such as an energy register, may be `None`), `attribute_index` (number of the attribute read) |
| `charge_tables` | `list[dict]` | Tariff table entries: `index` (tariff identifier bytes), `charge_per_unit` (unit rate int16) |



`Python attributes at a glance`

| Attribute | Type | Writable | Description |
|------|------|:--:|------|
| `on_before_read` | `Callable` | √ | Pre-read hook (inherited from CosemObject) |
| `on_after_read` | `Callable` | √ | Post-read hook (inherited from CosemObject) |
| `on_before_write` | `Callable` | √ | Pre-write hook (inherited from CosemObject) |
| `on_after_write` | `Callable` | √ | Post-write hook (inherited from CosemObject) |
| `on_before_action` | `Callable` | √ | Pre-action hook (**the implementation entry point for all methods**) |
| `on_after_action` | `Callable` | √ | Post-action hook (inherited from CosemObject) |
| `access_dict` | `dict` | √ | Instance-level access control |

`Access control`

```python
import dlms
from dlms import AccessMode, Authentication

# Specify it in the constructor
charge = dlms.Charge("0.0.19.20.0.255",
    access={2: (AccessMode.READ_WRITE, Authentication.HIGH)})

# Or modify it afterwards
charge.access_dict = {2: (AccessMode.READ_WRITE, Authentication.HIGH)}
```


`Typical use cases`

| Scenario | Example |
|------|------|
| Charged by consumption | `charge_type = ChargeType.CONSUMPTION_BASED_COLLECTION` |
| Charged by time | `charge_type = ChargeType.TIME_BASED_COLLECTION` |
| Tiered tariffs | Configure multiple `index` / `charge_per_unit` entries in `charge_tables` |
| Periodic collection | `period = 3600`, `collect` (method 3) |

---
#### `Account`

The **account** object in prepayment metering, with the typical OBIS code `0.0.19.0.0.255`. As the top-level controller of the prepayment service, it maintains the payment mode and account status, associates the `Credit` (credit) and `Charge` (charge) objects under it, aggregates the available credit (`available_credit`) and debt (`aggregated_debt`), and configures the "credit → charge" and "credit → token" mappings through `credit_charge_configurations` / `token_gateway_configurations`. One `Account` can connect multiple `Credit` / `Charge` objects, and together with `TokenGateway` it completes the whole top-up → deduction → settlement flow.

`Blue Book attributes`

| No. | Python name | Type | Description |
|------|-------------|------|------|
| 1 | `logical_name` | octet-string(6) | OBIS code, read-only |
| 2 | `payment_mode` | `AccountPaymentMode` | Payment mode (CREDIT / PREPAYMENT) |
| 3 | `account_status` | `AccountStatus` | Account status |
| 4 | `current_credit_in_use` | `uint8` | Index of the credit currently in use |
| 5 | `current_credit_status` | `AccountCreditStatus` | Current credit status (bitmask) |
| 6 | `available_credit` | `int32` | Total available credit |
| 7 | `amount_to_clear` | `int32` | Amount to be cleared |
| 8 | `clearance_threshold` | `int32` | Clearance threshold |
| 9 | `aggregated_debt` | `int32` | Aggregated debt |
| 10 | `credit_references` | `list[str]` | OBIS list of the associated Credit objects |
| 11 | `charge_references` | `list[str]` | OBIS list of the associated Charge objects |
| 12 | `credit_charge_configurations` | `list[dict]` | Credit↔Charge mapping configuration |
| 13 | `token_gateway_configurations` | `list[dict]` | TokenGateway↔Credit mapping configuration |
| 14 | `account_activation_time` | `tuple(6)` | Account activation time |
| 15 | `account_closure_time` | `tuple(6)` | Account closure time |
| 16 | `currency` | `dict` | Currency information `{name, scale, unit}` |
| 17 | `low_credit_threshold` | `int32` | Low credit threshold |
| 18 | `next_credit_available_threshold` | `int32` | Availability threshold of the next credit |
| 19 | `max_provision` | `uint16` | Maximum pre-authorization |
| 20 | `max_provision_period` | `int32` | Maximum pre-authorization period |

```python
import dlms
from dlms import AccessMode, Authentication

account = dlms.Account("0.0.19.0.0.255")

# ── Attribute 1: logical_name ──
print(account.logical_name)  # "0.0.19.0.0.255"

# ── Attribute 2: payment_mode (payment mode)──
account.payment_mode = dlms.AccountPaymentMode.PREPAYMENT

# ── Attribute 3: account_status (account status)──
account.account_status = dlms.AccountStatus.ACTIVE

# ── Attribute 4: current_credit_in_use (index of the Credit currently in use)──
account.current_credit_in_use = 0

# ── Attribute 5: current_credit_status (credit status bitmask)──
account.current_credit_status = dlms.AccountCreditStatus.IN_CREDIT

# ── Attribute 6: available_credit (available credit)──
account.available_credit = 7500

# ── Attribute 7: amount_to_clear (amount to be cleared)──
account.amount_to_clear = 0

# ── Attribute 8: clearance_threshold (clearance threshold)──
account.clearance_threshold = 100

# ── Attribute 9: aggregated_debt (aggregated debt)──
account.aggregated_debt = 0

# ── Attribute 10: credit_references (OBIS list of the associated Credit objects)──
account.credit_references = ["0.0.19.10.0.255"]

# ── Attribute 11: charge_references (OBIS list of the associated Charge objects)──
account.charge_references = ["0.0.19.20.0.255"]

# ── Attribute 12: credit_charge_configurations (credit-charge association configuration)──
account.credit_charge_configurations = [
    {
        "credit_reference": "0.0.19.10.0.255",
        "charge_reference": "0.0.19.20.0.255",
        "collection_configuration": 1,
    },
]

# ── Attribute 13: token_gateway_configurations (token gateway configuration)──
account.token_gateway_configurations = [
    {"credit_reference": "0.0.19.10.0.255", "token_proportion": 100},
]

# ── Attribute 14: account_activation_time (account activation time)──
account.account_activation_time = (2024, 1, 1, 0, 0, 0)

# ── Attribute 15: account_closure_time (account closure time)──
account.account_closure_time = (2030, 12, 31, 23, 59, 59)

# ── Attribute 16: currency (currency)──
account.currency = {"name": "EUR", "scale": -2, "unit": 8}

# ── Attribute 17: low_credit_threshold (low credit warning threshold)──
account.low_credit_threshold = 500

# ── Attribute 18: next_credit_available_threshold (availability threshold of the next credit)──
account.next_credit_available_threshold = 1000

# ── Attribute 19: max_provision (maximum pre-authorized amount)──
account.max_provision = 2000

# ── Attribute 20: max_provision_period (maximum pre-authorization period, seconds)──
account.max_provision_period = 86400

# ── Method handling: methods 1–18 are all dispatched to on_before_action; there is no C-layer dispatch ──
# The method numbers and semantics are agreed upon by the business logic (common semantics: activate / deactivate /
# update_credit / clear_debt / set_payment_mode, etc.). The following is only an example.
def on_account_action(self, event):
    if event.index == 1:   # For example, set_payment_mode: switch the payment mode
        self.payment_mode = dlms.AccountPaymentMode.PREPAYMENT
        print("[Account] set_payment_mode -> PREPAYMENT")
    elif event.index == 2: # For example, update_credit: synchronize the available credit from the associated Credit object
        self.available_credit = credit_obj.current_credit_amount
        print("[Account] update_credit available_credit={}".format(self.available_credit))
    elif event.index == 3: # For example, clear_debt: clear the debt
        self.aggregated_debt = 0
        self.amount_to_clear = 0
        print("[Account] clear_debt")
    elif event.index == 4: # For example, activate / deactivate: activate / close the account
        self.account_status = dlms.AccountStatus.ACTIVE
        print("[Account] activate")
    else:
        # Other methods: keep available_credit in sync with the associated Credit objects
        self.available_credit = max(0, credit_obj.current_credit_amount)
        print("[Account] Action method={} available_credit={}".format(
              event.index, self.available_credit))
    return True

account.on_before_action = on_account_action

```

`Methods`

Supports **18 action methods**, numbered 1–18. The application must implement all 18 methods in `on_before_action`.

| No. | Description |
|------|------|
| 1–18 | Defined by the application (such as activation, top-up, freezing and settlement) |

`Constructor`

```python
Account(logical_name: str, access: dict = None)
```

| Parameter | Type | Default | Description |
|------|------|--------|------|
| `logical_name` | `str` | Required | OBIS code string, such as `"0.0.19.0.0.255"` |
| `access` | `dict` | `None` | Instance-level permissions |


**`AccountStatus` — Account status**
| Python name | Value | Description |
|-------------|:--:|------|
| `AccountStatus.NEW_INACTIVE_ACCOUNT` | 1 | Newly created and not activated |
| `AccountStatus.ACTIVE` | 2 | Activated |
| `AccountStatus.CLOSED` | 3 | Closed |

**`AccountPaymentMode` — Payment mode**

| Python name | Value | Description |
|-------------|:--:|------|
| `AccountPaymentMode.CREDIT` | 1 | Postpaid (consume first, pay later) |
| `AccountPaymentMode.PREPAYMENT` | 2 | Prepaid (top up first, consume later) |


**`AccountCreditStatus` — Credit status (bitmask, values can be ORed)**

| Python name | Value | Description |
|-------------|:--:|------|
| `AccountCreditStatus.NONE` | 0x0 | No special status |
| `AccountCreditStatus.IN_CREDIT` | 0x1 | Credit available |
| `AccountCreditStatus.LOW_CREDIT` | 0x2 | Low credit |
| `AccountCreditStatus.NEXT_CREDIT_ENABLED` | 0x4 | The next credit is enabled |
| `AccountCreditStatus.NEXT_CREDIT_SELECTABLE` | 0x8 | The next credit is selectable |
| `AccountCreditStatus.CREDIT_REFERENCE_LIST` | 0x10 | Use the credit reference list |
| `AccountCreditStatus.SELECTABLE_CREDIT_IN_USE` | 0x20 | A selectable credit is in use |
| `AccountCreditStatus.OUT_OF_CREDIT` | 0x40 | Credit exhausted |
| `AccountCreditStatus.RESERVED` | 0x80 | Reserved |

For the values, see the `AccountCreditStatus` enumeration table above (a bitmask whose values can be ORed).

**`Currency` — Currency units**

| Python name | Value | Description |
|-------------|:--:|------|
| `Currency.TIME` | 0 | Time unit |
| `Currency.CONSUMPTION` | 1 | Consumption unit |
| `Currency.MONETARY` | 2 | Monetary unit |


`Python attributes at a glance`

| Attribute | Type | Writable | Description |
|------|------|:--:|------|
| `logical_name` | `bytes` | × | OBIS code (6 bytes) |
| `payment_mode` | `AccountPaymentMode` | √ | Payment mode |
| `account_status` | `AccountStatus` | √ | Account status |
| `current_credit_in_use` | `int` | √ | Index of the credit currently in use |
| `current_credit_status` | `AccountCreditStatus` | √ | Current credit status bitmask |
| `available_credit` | `int` | √ | Total available credit |
| `amount_to_clear` | `int` | √ | Amount to be cleared |
| `clearance_threshold` | `int` | √ | Clearance threshold |
| `aggregated_debt` | `int` | √ | Aggregated debt |
| `credit_references` | `list[str]` | √ | List of Credit OBIS references |
| `charge_references` | `list[str]` | √ | List of Charge OBIS references |
| `credit_charge_configurations` | `list[dict]` | √ | Credit→Charge mapping list |
| `token_gateway_configurations` | `list[dict]` | √ | TokenGateway→Credit mapping list |
| `account_activation_time` | `tuple(6)` | √ | Activation time |
| `account_closure_time` | `tuple(6)` | √ | Closure time |
| `currency` | `dict` | √ | Currency information `{name, scale, unit}` |
| `low_credit_threshold` | `int` | √ | Low credit threshold |
| `next_credit_available_threshold` | `int` | √ | Availability threshold of the next credit |
| `max_provision` | `int` | √ | Maximum pre-authorization |
| `max_provision_period` | `int` | √ | Maximum pre-authorization period |
| `on_before_action` | `Callable` | √ | Pre-action hook |

`Access control`

```python
import dlms
from dlms import AccessMode, Authentication


account = dlms.Account("0.0.19.0.0.255",access={6: (dlms.AccessMode.READ_WRITE, dlms.Authentication.HIGH)}

# Or modify it afterwards
account.access_dict = {6: (dlms.AccessMode.READ_WRITE, dlms.Authentication.HIGH)}
```
---

### Other Auxiliary Classes

---

#### `StatusMapping`

The **status mapping** object, with the typical OBIS code `0.0.96.5.4.255`. It maps each bit of the status word (`status_word`) to an entry of the associated COSEM object (`mapping_table`), presenting device operating states (such as metering status and alarm bits) to clients in bitmap form. Attribute 2 is a dynamic value (changing with the device state), while attribute 3 is a static configuration (set by the application at initialization).

`Blue Book attributes`

| No. | Python name | Type | Description |
|------|-------------|------|------|
| 1 | `logical_name` | octet-string(6) | OBIS code, read-only |
| 2 | `status_word` | `tuple(2)` | `(dlms_type, value)` — the type tag selects the encoding format; `value` is an `int` or `bytes` |
| 3 | `mapping_table` | `tuple(2)` | `(ref_table_id, mapping)` — `mapping` is either a single starting entry integer or a list of per-bit entry indexes |

> **Note**: client SET requests are rejected for writes to attributes 2 and 3. Values must be updated directly from Python.

Type tags supported by `status_word`

| Tag value | Meaning |
|:------:|------|
| `4` | BIT_STRING (bit string) |
| `6` | UINT32 (32-bit unsigned integer) |
| `9` | OCTET_STRING (octet string) |
| `10` | STRING (string) |
| `12` | STRING_UTF8 (UTF-8 string) |
| `17` | UINT8 (8-bit unsigned integer) |
| `18` | UINT16 (16-bit unsigned integer — **default**) |
| `21` | UINT64 (64-bit unsigned integer) |

`mapping_table` format

- **Long-unsigned choice** (`mapping` is an `int`): indicates the starting entry index in the reference table
- **Array choice** (`mapping` is a `list[int]`): explicitly specifies the entry index for each bit

`Constructor`

```python
StatusMapping(logical_name: str, access: dict = None)
```

| Parameter | Type | Default | Description |
|------|------|--------|------|
| `logical_name` | `str` | Required | OBIS code string |
| `access` | `dict` | `None` | Instance-level permissions |

```python
import dlms

sm = dlms.StatusMapping("0.0.96.5.4.255",access={6: (dlms.AccessMode.READ_WRITE, dlms.Authentication.HIGH)})

# ── Attribute 1: logical_name ──
print(sm.logical_name)  # "0.0.96.5.4.255"

# ── Attribute 2: status_word (status word, UINT16, all bits cleared)──
sm.status_word = (18, 0x0000)

# ── Attribute 3: mapping_table (mapping table; 8 status bits mapped bit by bit to entries 0~7)──
sm.mapping_table = (0, [0, 1, 2, 3, 4, 5, 6, 7])

# ── Update the status word at runtime (simulating a status bit being set)──
sm.status_word = (18, 0x0002)   # bit1 set

# ── Method handling: actions are dispatched to on_before_action ──
def on_sm_action(self, event):
    print("[StatusMapping] Action method={}".format(event.index))
    return True

sm.on_before_action = on_sm_action

```


`Python attributes at a glance`

| Attribute | Type | Writable | Description |
|------|------|:--:|------|
| `on_before_read` | `Callable` | √ | Pre-read hook (inherited from CosemObject) |
| `on_after_read` | `Callable` | √ | Post-read hook |
| `on_before_write` | `Callable` | √ | Pre-write hook |
| `on_after_write` | `Callable` | √ | Post-write hook |
| `on_before_action` | `Callable` | √ | Pre-action hook |
| `on_after_action` | `Callable` | √ | Post-action hook |
| `access_dict` | `dict` | √ | Instance-level access control |

`Access control`

```python
import dlms
from dlms import AccessMode, Authentication


sm = dlms.StatusMapping("0.0.96.5.4.255",access={6: (dlms.AccessMode.READ_WRITE, dlms.Authentication.HIGH)})

# Or modify it afterwards
sm.access_dict = {6: (dlms.AccessMode.READ_WRITE, dlms.Authentication.HIGH)}
```

---

#### `Arbitrator`

The **arbitrator** object, with the typical OBIS code `0.0.96.5.5.255`. It resolves **concurrent request conflicts** among multiple actors for the same group of actions: each actor has a permission bit set (`permissions_table`) and a weighting (`weightings_table`), and the arbitrator selects the winning action based on the most recent requests (`most_recent_requests_table`) and the weightings, recording the result in `last_outcome`. It is commonly used in scenarios with multiple masters/control sources (for example, a local keypad and a remote command competing for the same actuator).


`Blue Book attributes`

| No. | Python name | Type | Description |
|------|-------------|------|------|
| 1 | `logical_name` | octet-string(6) | OBIS code, read-only |
| 2 | `actions` | `list[tuple]` | `(ScriptTable_or_None, selector)` list |
| 3 | `permissions_table` | `list[bytes]` | Permission bit sets, one row per actor |
| 4 | `weightings_table` | `list[list[int]]` | Weighting table, a uint16 weighting per actor × per action |
| 5 | `most_recent_requests_table` | `list[bytes]` | Most recent request bit sets, one row per actor |
| 6 | `last_outcome` | `uint8` | Result of the last arbitration (0–255) |

`Methods (must be implemented through `on_before_action`)`

| No. | Name | Description |
|------|------|------|
| 1 | `push` | Submit the request bytes (the arbitration logic is implemented by the application) |

`Constructor`

```python
Arbitrator(logical_name: str, access: dict = None)
```

| Parameter | Type | Default | Description |
|------|------|--------|------|
| `logical_name` | `str` | Required | OBIS code string |
| `access` | `dict` | `None` | Instance-level permissions |

`Basic usage`

```python
import dlms

arb = dlms.Arbitrator("0.0.96.5.5.255", access={6: (dlms.AccessMode.READ_WRITE, dlms.Authentication.HIGH)})

# ── Attribute 1: logical_name ──
print(arb.logical_name)  # "0.0.96.5.5.255"

# ── Attribute 2: actions (action list, associated with the script table)──
# Create the script table first
disconnect_ctl = dlms.DisconnectControl("0.0.96.3.10.255")

action_close = dlms.ScriptAction(
    type=dlms.ScriptAction.Execute,
    target=disconnect_ctl,
    method=1,           # remote_disconnect
    parameter=0,
)
action_open = dlms.ScriptAction(
    type=dlms.ScriptAction.Execute,
    target=disconnect_ctl,
    method=2,           # remote_reconnect
    parameter=0,
)
script_table = dlms.ScriptTable("0.0.10.0.106.255")
script_table.add_script(id=1, actions=action_close)   # selector=1: close the load
script_table.add_script(id=3, actions=action_open)    # selector=3: open the load

arb.actions = [
    (script_table, 1),   # Action 0: execute script table selector=1
    (None, 0),           # Action 1: no script
    (script_table, 3),   # Action 2: execute script table selector=3
]

# ── Attribute 3: permissions_table (permission bit sets: 2 actors, 4 permission bits each)──
arb.permissions_table = [b'\xF0', b'\x0F']

# ── Attribute 4: weightings_table (weighting table: 2 actors × 3 actions)──
arb.weightings_table = [[10, 20, 30], [5, 15, 25]]

# ── Attribute 5: most_recent_requests_table (most recent request bit sets)──
arb.most_recent_requests_table = [b'\x00', b'\x00']

# ── Attribute 6: last_outcome (result of the last arbitration)──
arb.last_outcome = 0

# ── Method handling: push (method 1)──
def on_arb_action(self, event):
    if event.index == 1:   # push: receive actor request bytes and perform arbitration
        # Business logic:
        #   1. Parse the request bytes and update most_recent_requests_table
        #   2. Filter out unauthorized requests using permissions_table
        #   3. Compare weighted values according to weightings_table and select the winning action
        #   4. self.last_outcome = winning_action_id
        #   5. Execute the script corresponding to self.actions[winning_action_id]
        print("[Arbitrator] push() invoked")
    return True

arb.on_before_action = on_arb_action
```

`Python attributes at a glance`

| Attribute | Type | Writable | Description |
| `on_before_read` | `Callable` | √ | Pre-read hook (inherited from CosemObject) |
| `on_after_read` | `Callable` | √ | Post-read hook (inherited from CosemObject) |
| `on_before_write` | `Callable` | √ | Pre-write hook (inherited from CosemObject) |
| `on_after_write` | `Callable` | √ | Post-write hook (inherited from CosemObject) |
| `on_before_action` | `Callable` | √ | Pre-action hook (**implementation entry point for method 1 push**) |
| `on_after_action` | `Callable` | √ | Post-action hook (inherited from CosemObject) |
| `access_dict` | `dict` | √ | Instance-level access control |

```python
import dlms
from dlms import AccessMode, Authentication


arb = dlms.Arbitrator("0.0.96.5.5.255", access={6: (dlms.AccessMode.READ_WRITE, dlms.Authentication.HIGH)})

# Or modify it afterwards
arb.access_dict = {6: (dlms.AccessMode.READ_WRITE, dlms.Authentication.HIGH)}
```


---

#### `DataProtection`

The **data protection** object, with the typical OBIS code `0.0.29.0.0.255`. It provides **cryptographic protection** for DLMS communication data: `required_protection` declares the protection level that requests/responses must satisfy (authentication, encryption, digital signature), `protection_buffer` stores the encrypted data, `protection_object_list` declares the list of protected objects, and `protection_parameters_get` / `protection_parameters_set` configure the protection parameters (protection type, key type, etc.) of read and write operations. Together with the `protect()` / `unprotect()` methods, data blocks can be encrypted/decrypted directly.

> In Gurux this class is a **stub** (`cosem_getDataProtection()` returns `NOT_IMPLEMENTED` and `assert(0)`; `gxinvoke.c` has no action dispatch for class 30). **All attribute reads and action dispatches are driven by Python callbacks**: `protection_object_list` / `protection_parameters_get` / `protection_parameters_set` are stored directly on the Python side as Python objects.

`Blue Book attributes`

| No. | Python name | Type | Description |
|------|-------------|------|------|
| 1 | `logical_name` | octet-string(6) | OBIS code, read-only |
| 2 | `protection_buffer` | `bytes` | Protection buffer (data after encryption/authentication) |
| 3 | `required_protection` | `RequiredProtection` | Required protection type bitmask |
| 4 | `protection_object_list` | `list[dict]` | List of protected objects (stored on the Python side) |
| 5 | `protection_parameters_get` | `list[dict]` | Protection parameters of GET operations (stored on the Python side) |
| 6 | `protection_parameters_set` | `list[dict]` | Protection parameters of SET operations (stored on the Python side) |

`Constructor`

```python
DataProtection(logical_name: str, access: dict = None)
```

| Parameter | Type | Default | Description |
|------|------|--------|------|
| `logical_name` | `str` | Required | OBIS code string |
| `access` | `dict` | `None` | Instance-level permissions |


`Methods`

| Method | Description |
|------|------|
| `protect(plaintext_bytes)` → `bytes` | Encrypts data with the current session cipher (AES-GCM) and updates `protection_buffer` automatically |
| `unprotect(ciphertext_bytes)` → `bytes` | Decrypts a ciphertext packet previously produced by `protect()` |
| `deinit()` | Releases the C heap memory |

> `protect()` / `unprotect()` are available only when a HIGH GMAC encrypted session is enabled. A `ValueError` is thrown when no cipher key is available.

`protection_object_list` dictionary structure


```python
import dlms

dp = dlms.DataProtection("0.0.29.0.0.255", access={6: (dlms.AccessMode.READ_WRITE, dlms.Authentication.HIGH)})

# ── Attribute 1: logical_name ──
print(dp.logical_name)  # "0.0.29.0.0.255"

# ── Attribute 2: protection_buffer (protection buffer)──
dp.protection_buffer = b'\x01\x02\x03\x04'

# ── Attribute 3: protection_object_list (list of protected objects)──
data = dlms.Data("1.0.1.8.0.255",nocopy=False,access={2: (dlms.AccessMode.READ_WRITE, dlms.Authentication.HIGH)})
dp.protection_object_list = [
    (data, 2, 0),   # (DLMS object, attribute number, data index)
]

# ── Attribute 4: protection_parameters_get (GET protection parameters)──
dp.protection_parameters_get = [
    # (protection_type, id, originator, recipient, information, key_info)
    (dlms.ProtectionType.AUTHENTICATION, b'', b'', b'', b'',
     (dlms.DataProtectionKeyType.IDENTIFIED,
      dlms.IdentifiedKeyType.UNICAST_ENCRYPTION)),
]

# ── Attribute 5: protection_parameters_set (SET protection parameters)──
dp.protection_parameters_set = []

# ── Attribute 6: required_protection (required protection bitmask)──
dp.required_protection = dlms.RequiredProtection.AUTHENTICATED_REQUEST

# ── Method handling: actions are dispatched to on_before_action ──
def on_dp_action(self, event):
    print("[DataProtection] Action method={}".format(event.index))
    return True

dp.on_before_action = on_dp_action

# ── protect / unprotect (requires an encrypted session, AES-GCM)──
# cipher = dp.protect(b'\x01\x02\x03\x04')   # Encrypt, also writing to protection_buffer
# plain  = dp.unprotect(cipher)              # Decrypt

```


**`RequiredProtection` — Required protection (bitmask, values can be ORed)**

| Python name | Value | Description |
|-------------|:--:|------|
| `RequiredProtection.NONE` | 0x0 | No protection required |
| `RequiredProtection.AUTHENTICATED_REQUEST` | 0x4 | Requests must be authenticated |
| `RequiredProtection.ENCRYPTED_REQUEST` | 0x8 | Requests must be encrypted |
| `RequiredProtection.DIGITALLY_SIGNED_REQUEST` | 0x10 | Requests must be digitally signed |
| `RequiredProtection.AUTHENTICATED_RESPONSE` | 0x20 | Responses must be authenticated |
| `RequiredProtection.ENCRYPTED_RESPONSE` | 0x40 | Responses must be encrypted |
| `RequiredProtection.DIGITALLY_SIGNED_RESPONSE` | 0x80 | Responses must be digitally signed |

**`ProtectionType` — Protection type**

| Python name | Value | Description |
|-------------|:--:|------|
| `ProtectionType.AUTHENTICATION` | 1 | Authentication only |
| `ProtectionType.ENCRYPTION` | 2 | Encryption only |
| `ProtectionType.AUTHENTICATION_ENCRYPTION` | 3 | Authentication + encryption |

**`DataProtectionKeyType` — Key type**

| Python name | Value | Description |
|-------------|:--:|------|
| `DataProtectionKeyType.IDENTIFIED` | 0 | Pre-shared identified key (with `IdentifiedKeyType`) |
| `DataProtectionKeyType.WRAPPED` | 1 | Wrapped (encrypted transport) key (with `WrappedKeyType` + key bytes) |
| `DataProtectionKeyType.AGREED` | 2 | Agreed key (with parameters + data bytes) |

**`IdentifiedKeyType` — Identified key subtype**

| Python name | Value | Description |
|-------------|:--:|------|
| `IdentifiedKeyType.UNICAST_ENCRYPTION` | 0 | Global unicast encryption key |
| `IdentifiedKeyType.BROADCAST_ENCRYPTION` | 1 | Global broadcast encryption key |

**`WrappedKeyType` — Wrapped key subtype**

| Python name | Value | Description |
|-------------|:--:|------|
| `WrappedKeyType.MASTER_KEY` | 0 | Master key |

`Python attributes at a glance`

| Attribute | Type | Writable | Description |
|------|------|:--:|------|
| `on_before_read` | `Callable` | √ | Pre-read hook (**required to implement complex attribute reads**) |
| `on_before_action` | `Callable` | √ | Pre-action hook |
| `on_after_read` | `Callable` | √ | Post-read hook |
| `on_after_write` | `Callable` | √ | Post-write hook |
| `on_before_write` | `Callable` | √ | Pre-write hook |
| `on_after_action` | `Callable` | √ | Post-action hook |
| `access_dict` | `dict` | √ | Instance-level access control |

`Access Permissions`

```python
import dlms
from dlms import AccessMode, Authentication

dp = dlms.DataProtection("0.0.29.0.0.255", access={6: (dlms.AccessMode.READ_WRITE, dlms.Authentication.HIGH)})

# Or modify it afterwards
dp.access_dict = {6: (dlms.AccessMode.READ_WRITE, dlms.Authentication.HIGH)}
```

---
#### `SapAssignment`

The **SAP (service access point) assignment** object, with the typical OBIS code `0.0.41.0.0.255`. It maintains the list of logical devices and the mapping between their SAP addresses (`sap_id`) and logical device names (LDN). It is used in multi-logical-device communication scenarios: clients distinguish different logical devices by SAP address.

`Blue Book attributes`

| No. | Python name | Type | Description |
|------|-------------|------|------|
| 1 | `logical_name` | octet-string(6) | OBIS code, read-only |
| 2 | `sap_assignment_list` | `list[tuple]` | `[(sap_id, device_name), ...]`, where `device_name` is `bytes` |


`Constructor`

```python
SapAssignment(logical_name: str, sap_assignment_list: list = None)
```
```python
import dlms

sap = dlms.SapAssignment(
    logical_name='0.0.41.0.0.255',
    sap_assignment_list=[(1, b'GRX0000000012345')],
)

# ── Attribute 1: logical_name ──
print(sap.logical_name)  # "0.0.41.0.0.255"

# ── Attribute 2: sap_assignment_list (SAP assignment list)──
print(sap.sap_assignment_list)   # [(1, b'GRX0000000012345')]
sap.sap_assignment_list = [
    (1, b'GRX0000000012345'),
    (2, "GRX0000000012346"),
]

# ── Method: connect_logical_device (add/update a SAP assignment; called locally)──
sap.connect_logical_device(3, b'GRX0000000012347')


```

| Parameter | Type | Default | Description |
|------|------|--------|------|
| `logical_name` | `str` | Required | OBIS code string, such as `"0.0.41.0.0.255"` |
| `sap_assignment_list` | `list` | `None` | Initial SAP assignment list, in the format `[(sap_id, device_name), ...]` |

`Methods`

| Method | Signature | Description |
|------|------|------|
| `connect_logical_device` | `(sap_id, device_name)` | Adds or updates a single SAP entry. If `sap_id` already exists, the device name is updated; otherwise a new entry is added |
| `deinit` | `()` | Releases the C heap memory |


`Python attributes at a glance`

| Attribute | Type | Writable | Description |
|------|------|:--:|------|
| `on_before_read` | `Callable` | √ | Pre-read hook (inherited from CosemObject) |
| `on_after_read` | `Callable` | √ | Post-read hook |
| `on_before_write` | `Callable` | √ | Pre-write hook |
| `on_after_write` | `Callable` | √ | Post-write hook |
| `on_before_action` | `Callable` | √ | Pre-action hook |
| `on_after_action` | `Callable` | √ | Post-action hook |
| `access_dict` | `dict` | √ | Instance-level access control |

---
## Event Handling

Each COSEM object exposes six callback attributes, which are invoked at different stages of processing a client request. Callbacks are ordinary Python functions; simply assign them on the object.

---

### `DLMSEvent` — Event Context

`DLMSEvent` is the event object created by the server for each client request and passed to all callbacks.

| Attribute | Type | Description |
|------|------|------|
| `index` | `int` | Attribute number (GET/SET) or method number (ACTION), 1-based |
| `selector` | `int` | Selector type: `0`=none, `1`=range, `2`=entry |
| `is_action` | `bool` | `True` for ACTION (method invocation), `False` for GET/SET |
| `selector_params` | `dict` / `None` | Selector parameters (see the table below) |
| `parameters` | `int` / `None` | Method parameters of an ACTION request |

**selector_params**

| `selector` | Meaning | Dictionary content |
|:----------:|------|----------|
| `0` | No selector | `None` |
| `1` | Range selector | `{"from_time": int, "to_time": int}` |
| `2` | Entry selector | `{"from_entry": int, "to_entry": int}` |

**Auxiliary methods**

```python
obj.idx("attr_name")      # Attribute name → index, e.g. obj.idx('buffer') → 2
obj.attr_name(index)      # Index → attribute name, e.g. obj.attr_name(2) → 'buffer'
```

---

### The Six Callbacks

All callbacks have the signature `handler(self, event)`. By default they are all `None` (disabled); assigning a callable enables them.

| Callback | Trigger point | Purpose |
|------|----------|------|
| `on_before_read` | Before the GET response is serialized | Refresh values, return custom data, deny access |
| `on_after_read` | After the GET response is sent | Logging, auditing |
| `on_before_write` | Before the SET request is applied | Validation, rejecting writes |
| `on_after_write` | After the SET request is applied | Synchronizing hardware, recording changes |
| `on_before_action` | Before the ACTION is dispatched | Executing method logic |
| `on_after_action` | After the ACTION is dispatched | Logging, auditing |

**`on_before_read` return values**

| Return value | Effect |
|--------|------|
| `None` / `True` | Default handling: serialize the current attribute value |
| `False` | Reject the request; the client receives Access Violation |
| `list` | Replace the default value; the returned list is encoded and sent to the client (used for ProfileGeneric) |

---

### Common Patterns

**Refreshing a sensor value before reading**

```python
import dlms

energy_reg = dlms.Register("1.0.1.8.0.255", scaler=-3)

def refresh_value(self, event):
    if event.index == self.idx('value'):
        self.value = read_energy_sensor()  # Application-defined
    return True

energy_reg.on_before_read = refresh_value
```

**Validating before writing**

```python
def validate_write(self, event):
    if event.index == 2:  # value
        # The value to be written can be obtained from event
        pass  # return False rejects the write
    return True

data.on_before_write = validate_write
```

**Driving hardware (ACTION)**

```python
def relay_handler(self, event):
    if event.index == 1:      # remote_disconnect
        gpio_relay.value(0)
    elif event.index == 2:    # remote_reconnect
        gpio_relay.value(1)
    return True               # Allow the in-memory state to be synchronized

disconnect_ctl.on_before_action = relay_handler
```

**ProfileGeneric serving data from external storage**

```python
def provide_buffer(self, event):
    if event.index != self.idx('buffer'):
        return True
    if event.selector == 1:
        t_from = event.selector_params['from_time']
        t_to   = event.selector_params['to_time']
        return load_flash_rows(t_from, t_to)  # Returns a list
    return load_flash_rows(None, None)

profile.on_before_read = provide_buffer
```

**Audit logging after writes**

```python
def audit_write(self, event):
    attr = self.attr_name(event.index)
    now  = utime.localtime()
    msg  = "WRITE {}.{} at {}-{:02d}-{:02d} {:02d}:{:02d}:{:02d}".format(
        self.logical_name, attr,
        now[0], now[1], now[2], now[3], now[4], now[5])
    append_audit_log(msg)

clock.on_after_write = audit_write
```

---

### Thread Safety Considerations

- Each connection runs in its own background thread, and callbacks execute in the thread of the connection they belong to
- `SerialConnection` / `OpticalConnection` / `MobileConnection` run in C system threads
- `GenericConnection` runs in the Python thread that called `connect()`
- Helios RTOS has no GIL, so shared mutable objects must be protected with `_thread.allocate_lock()`
- **Do not call `server.stop()` from within a callback**, as this causes a deadlock

## Security

DLMS/COSEM defines a layered security model: access control is enforced per attribute/method, authentication determines the trust level of a client, and encryption protects the content of PDUs in transit.

---

### Access Control (Access Dictionaries)

Every COSEM object constructor accepts an optional `access` parameter. The dictionary is keyed by `Authentication` level, and the inner dictionary maps attribute indexes (1-based) to `AccessMode` constants.

```python
import dlms

reg = dlms.Register("1.0.1.8.0.255", access={
    dlms.Authentication.NONE: {2: dlms.AccessMode.READ},
    dlms.Authentication.HIGH: {3: dlms.AccessMode.AUTHENTICATED_WRITE},
})
```

**AccessMode constants**

| Constant | Value | Meaning |
|------|:--:|------|
| `AccessMode.NONE` | 0 | No access (invisible to clients) |
| `AccessMode.READ` | 1 | GET allowed, SET denied |
| `AccessMode.WRITE` | 2 | SET allowed, GET denied |
| `AccessMode.READ_WRITE` | 3 | GET and SET allowed |
| `AccessMode.AUTHENTICATED_READ` | 4 | GET allowed only for authenticated clients |
| `AccessMode.AUTHENTICATED_WRITE` | 5 | SET allowed only for authenticated clients |
| `AccessMode.AUTHENTICATED_READ_WRITE` | 6 | Both GET and SET require authentication |

**Authentication constants**

| Constant | Value | Description |
|------|:--:|------|
| `Authentication.NONE` | 0 | Public, no password required |
| `Authentication.LOW` | 1 | Plaintext password authentication |
| `Authentication.HIGH` | 2 | Challenge-response (HLS) |
| `Authentication.HIGH_MD5` | 3 | Challenge-response + MD5 |
| `Authentication.HIGH_SHA1` | 4 | Challenge-response + SHA-1 |
| `Authentication.HIGH_GMAC` | 5 | AES-GCM authentication with optional encryption |
| `Authentication.HIGH_SHA256` | 6 | Challenge-response + SHA-256 |
| `Authentication.HIGH_ECDSA` | 7 | ECDSA authentication |

**Class-level defaults**

`dlms.set_default_access()` sets default permissions for an entire class, avoiding repetition on every object. Priority: **instance `access_dict` > constructor `access` > `set_default_access` > default (no permission)**.

```python
# All Register objects are publicly readable by default
dlms.set_default_access(dlms.Register, {
    dlms.Authentication.NONE: {2: dlms.AccessMode.READ},
})

# Individual objects can override this
sensitive_reg = dlms.Register("1.0.1.8.1.255")
sensitive_reg.access_dict = {
    dlms.Authentication.HIGH: {2: dlms.AccessMode.AUTHENTICATED_READ_WRITE},
}
```

---

### Authentication Mechanisms

`AssociationLogicalName.auth_mechanism` selects the authentication level required by that association.

| Value | Description |
|------|------|
| `'None'` | Public association without a password. Suitable for logical devices in the initialization stage, with `access_dict` used to restrict sensitive attributes |
| `'Low'` | Plaintext password authentication. The client submits a plaintext password in the AA-open handshake, and the server compares it with `secret`. Only suitable for physically secure interfaces such as the optical port |
| `'High'` | Challenge-response (HLS). Both sides exchange a random challenge and return a digest computed by hashing it with a shared key. A `SecuritySetup` is required, with `security_policy = SecurityPolicy.NOTHING` |
| `'HighGMac'` | AES-GCM authentication (with optional encrypted communication). The system title, GUEK and GAK of `SecuritySetup` must be configured. All APDUs are integrity protected |

---

### SecuritySetup Configuration

`dlms.SecuritySetup` is interface class 64 (OBIS `0.0.43.0.X.255`); one object is created per security context.

**Key attributes**

| Attribute | Type | Description |
|------|------|------|
| `security_policy` | `int` | `SecurityPolicy` value (see the table below) |
| `security_suite` | `int` | Cipher suite: `0`=AES-128 GCM, `1`=ECDH/AES, `2`=ECDH/AES variant |
| `server_system_title` | `bytes` | 8-byte server system title (3-byte identifier + 5-byte serial number) |
| `client_system_title` | `bytes` | 8-byte client system title |
| `guek` | `bytes` | Global Unicast Encryption Key (16 or 32 bytes) |
| `gak` | `bytes` | Global Authentication Key (16 or 32 bytes) |
| `min_invocation_counter` | `int` | Minimum invocation counter, to prevent replay attacks |

**SecurityPolicy values**

| Constant | Value | Meaning |
|------|:--:|------|
| `SecurityPolicy.NOTHING` | 0 | No cipher-layer protection (used for High HLS) |
| `SecurityPolicy.AUTHENTICATED` | 1 | Authenticate all APDUs |
| `SecurityPolicy.ENCRYPTED` | 2 | Encrypt all APDUs |
| `SecurityPolicy.AUTHENTICATED_ENCRYPTED` | 3 | Authenticate + encrypt all APDUs |

**Minimal HighGMac configuration**

```python
import dlms

sec = dlms.SecuritySetup("0.0.43.0.2.255")
sec.security_policy = dlms.SecurityPolicy.AUTHENTICATED_ENCRYPTED
sec.security_suite = 0
sec.server_system_title = b'GRX12345'
sec.client_system_title = b'GRX00001'
sec.guek = b'\x00\x01\x02\x03\x04\x05\x06\x07\x08\x09\x0A\x0B\x0C\x0D\x0E\x0F'
sec.gak  = b'\xD0\xD1\xD2\xD3\xD4\xD5\xD6\xD7\xD8\xD9\xDA\xDB\xDC\xDD\xDE\xDF'
```

**Invocation counter persistence**

The GCM invocation counter increments with every encrypted frame. It must be restored after a restart, otherwise the client will reject replayed frames. Recommended approach: use a `Data` object with `nocopy=True` that references attribute 6 of `SecuritySetup`.

```python
import dlms

# nocopy=True means .value holds a live reference to (sec, 6)
inv_ctr = dlms.Data("0.0.43.1.2.255", nocopy=True)
inv_ctr.value = (sec, 6)  # Points to SecuritySetup attribute 6 (invocation counter)
inv_ctr.access_dict = {dlms.Authentication.HIGH_GMAC: {2: dlms.AccessMode.READ}}
```

At startup, after deserializing, set `sec.min_invocation_counter` to the restored value plus a safety margin (for example +100).

---

### Password Handling

- `AssociationLogicalName.secret` and `AssociationShortName.secret` accept `bytes` values
- In production, read passwords and keys from secure storage rather than hardcoding them in firmware
- Never print `secret` or key values in logs or debug output
- Keys for each device should be derived from a root key and the device serial number rather than being identical across all devices

**KEK（Key Encryption Key）**

When the managing client may use the Global-Key-Transfer service, a 16-byte KEK must be set through `dlms.set_kek()`. The KEK must be kept in secure storage.

```python
import dlms
import SecureData

KEK_INDEX = 1
buf = bytearray(16)
length = SecureData.Read(KEK_INDEX, buf, 16)
if length != 16:
    raise RuntimeError("KEK not provisioned (SecureData index {})".format(KEK_INDEX))
dlms.set_kek(bytes(buf))
```

Writing the KEK for the first time:

```python
import SecureData

kek = b'\x00\x01\x02\x03\x04\x05\x06\x07\x08\x09\x0A\x0B\x0C\x0D\x0E\x0F'
SecureData.Store(KEK_INDEX, kek, 16)
```

---

### AssociationLogicalName Configuration

Interface class 15 (OBIS `0.0.40.0.X.255`); one object is created per client association.

**Key attributes**

| Attribute | Type | Description |
|------|------|------|
| `auth_mechanism` | `str` | `'None'` / `'Low'` / `'High'` / `'HighGMac'` |
| `secret` | `bytes` / `None` | Shared password for Low or High authentication; `None` for None and HighGMac |
| `objects` | `list` | List of COSEM objects accessible through this association |
| `clientSAP` | `int` | Client SAP number (SAP 1 for management, SAP 16 for public) |
| `security_setup` | `SecuritySetup` / `None` | Required for High and HighGMac; `None` for None and Low |
| `context` | `DLMSContext` / `None` | Optional; controls the negotiated PDU size and conformance block |

**DLMSContext**

| Attribute | Description |
|------|------|
| `conformance` | `Conformance` constant bitmask (negotiated by default) |
| `maxReceivePduSize` | Maximum receive PDU size (bytes; 0=use the connection default) |
| `maxSendPduSize` | Maximum send PDU size (bytes; 0=use the connection default) |
| `dlmsVersionNumber` | DLMS version (6=DLMS/COSEM Ed. 7+) |

**Dual-association example**

```python
import dlms

# --- Public read-only association ---
assoc_pub = dlms.AssociationLogicalName("0.0.40.0.1.255")
assoc_pub.auth_mechanism = 'None'
assoc_pub.clientSAP = 16
assoc_pub.objects = [clock, energy_reg, profile]

# --- Management association (HighGMac)---
assoc_mgmt = dlms.AssociationLogicalName("0.0.40.0.2.255")
assoc_mgmt.auth_mechanism = 'HighGMac'
assoc_mgmt.clientSAP = 1
assoc_mgmt.objects = [clock, energy_reg, profile, inv_ctr, sec]
assoc_mgmt.security_setup = sec
assoc_mgmt.context = dlms.DLMSContext(dlmsVersionNumber=6)

# Both association objects must be registered through server.add_object()
server.add_object(assoc_pub)
server.add_object(assoc_mgmt)
```

---

**Short Name association (AssociationShortName)**

Interface class 12 (OBIS `0.0.40.0.0.255`). SN associations reference attributes by 16-bit short names, reducing frame overhead. Only Low authentication is supported.

```python
import dlms

assoc_sn = dlms.AssociationShortName("0.0.40.0.0.255")
assoc_sn.secret = b"PASSword"
assoc_sn.objects = [clock, energy_reg]

server.add_object(assoc_sn)

conn = dlms.MobileConnection(
    tcp_udp_setup=tcp_udp,
    gprs_setup=gprs,
    gsm_diag=gsm,
    recv_buffer=recv_buf,
    use_logical_name=False,  # SN mode
)
server.add_connection(conn)
```

SN and LN associations can coexist on the same server without conflict.

### Overall Security Example

Server
```python
import dlms
from dlms import Conformance, AccessMode, Authentication
import utime

try:
    import SecureData
except ImportError:
    SecureData = None   # Print a hint when the module is not enabled, see main()

# ======================= Configuration area (non-confidential, can be hardcoded) =======================
UART_PORT     = 2                 # UART used by the serial connection
HDLC_BAUD     = 9600              # HDLC baud rate
HDLC_DEV_ADDR = 0x10              # HDLC device address
SERIAL_NUMBER = 12345             # Meter serial number
FLAG_ID       = "QCT"             # Vendor code (3 characters)

# Demo convenience switch: automatically write default values when secrets are not pre-provisioned (must be False in production!)
AUTO_PROVISION = True

# SecureData slot plan (16 slots)
SLOT_KEK         = 1    # 16B master key KEK
SLOT_PWD_LOW     = 2    # LOW  password (8B)
SLOT_PWD_HIGH    = 3    # HIGH password (8B)
SLOT_GMAC_SERVER = 4    # 8B  server system title
SLOT_GMAC_CLIENT = 5    # 8B  client system title
SLOT_GMAC_GUEK   = 6    # 16B unicast encryption key
SLOT_GMAC_GAK    = 7    # 16B authentication key
# =====================================================================


# ======================= 1) SecureData utilities (secret handling) =======================
def _store(index, data):
    if SecureData is None:
        raise RuntimeError("SecureData module not enabled")
    if SecureData.Store(index, data, len(data)) < 0:
        raise RuntimeError("SecureData.Store(slot=%d) failed" % index)


def _read_exact(index, expect_len, name):
    if SecureData is None:
        raise RuntimeError("SecureData module not enabled")
    buf = bytearray(expect_len)
    n = SecureData.Read(index, buf, expect_len)
    if n != expect_len:
        raise RuntimeError("%s not pre-provisioned (slot=%d, read %d/%d)"
                           % (name, index, n, expect_len))
    return bytes(buf)


def provision_secrets():
    """Run once in production/at first startup to write the default secrets into secure storage.
    Note: keys for each device should be derived from a root key + serial number, not identical across all devices."""
    _store(SLOT_KEK,         bytes([0x00,0x01,0x02,0x03,0x04,0x05,0x06,0x07,
                                    0x08,0x09,0x0A,0x0B,0x0C,0x0D,0x0E,0x0F]))
    _store(SLOT_PWD_LOW,     b"low12345")
    _store(SLOT_PWD_HIGH,    b"high12345")
    _store(SLOT_GMAC_SERVER, b"GRX12345")
    _store(SLOT_GMAC_CLIENT, b"GRX54321")
    _store(SLOT_GMAC_GUEK,   bytes([0x10,0x11,0x12,0x13,0x14,0x15,0x16,0x17,
                                    0x18,0x19,0x1A,0x1B,0x1C,0x1D,0x1E,0x1F]))
    _store(SLOT_GMAC_GAK,    bytes([0xD0,0xD1,0xD2,0xD3,0xD4,0xD5,0xD6,0xD7,
                                    0xD8,0xD9,0xDA,0xDB,0xDC,0xDD,0xDE,0xDF]))
    print("[provision] Secrets written to SecureData (delete this call after production deployment)")


def load_secrets():
    """Read all secrets from secure storage and configure them. Never print these values."""
    kek = _read_exact(SLOT_KEK, 16, "KEK")
    dlms.set_kek(kek)                       # Global KEK; must be called before server.run()

    pwd_low  = _read_exact(SLOT_PWD_LOW,  8, "LOW password")
    pwd_high = _read_exact(SLOT_PWD_HIGH, 8, "HIGH password")
    st_server = _read_exact(SLOT_GMAC_SERVER, 8, "server system title")
    st_client = _read_exact(SLOT_GMAC_CLIENT, 8, "client system title")
    guek = _read_exact(SLOT_GMAC_GUEK, 16, "GUEK")
    gak  = _read_exact(SLOT_GMAC_GAK,  16, "GAK")
    return dict(pwd_low=pwd_low, pwd_high=pwd_high,
                st_server=st_server, st_client=st_client, guek=guek, gak=gak)


# ======================= 2) Business objects (access controlled by authentication level) =======================
FULL_CONF = (
    Conformance.BLOCK_TRANSFER_WITH_ACTION | Conformance.BLOCK_TRANSFER_WITH_SET_OR_WRITE |
    Conformance.BLOCK_TRANSFER_WITH_GET_OR_READ | Conformance.SET |
    Conformance.SELECTIVE_ACCESS | Conformance.ACTION |
    Conformance.MULTIPLE_REFERENCES | Conformance.GET
)


def build_business():
    """Business objects: energy/voltage/config/low_read/high_read/ldn."""
    energy = dlms.Register(
        "1.0.1.8.0.255", 12345, scaler=1,
        access={Authentication.NONE: {2: AccessMode.READ, 3: AccessMode.READ},
                Authentication.HIGH: {2: AccessMode.READ_WRITE, 3: AccessMode.READ}},
    )
    voltage = dlms.Register(
        "1.0.32.7.0.255", 230, scaler=1,
        access={Authentication.NONE: {2: AccessMode.READ}},
    )
    config = dlms.Register(
        "1.0.25.1.0.255", 0, scaler=0,
        access={Authentication.NONE: {2: AccessMode.NONE},
                Authentication.HIGH: {2: AccessMode.READ_WRITE}},
    )
    low_read = dlms.Register(
        "1.0.11.1.0.255", 200, scaler=0,
        access={Authentication.NONE: {2: AccessMode.NONE},
                Authentication.LOW:  {2: AccessMode.READ},
                Authentication.HIGH: {2: AccessMode.READ}},
    )
    high_read = dlms.Register(
        "1.0.12.1.0.255", 300, scaler=0,
        access={Authentication.NONE: {2: AccessMode.NONE},
                Authentication.LOW:  {2: AccessMode.NONE},
                Authentication.HIGH: {2: AccessMode.READ}},
    )
    ldn = dlms.Data("0.0.42.0.0.255",
                    access={Authentication.NONE: {2: AccessMode.READ}})
    ldn.value = b"SN12345"
    return [energy, voltage, config, low_read, high_read, ldn]


# ======================= 3) SecuritySetup =======================
def build_security(sec):
    """Create the SecuritySetup objects used for password authentication + GMAC."""
    # SecuritySetup for HIGH password authentication: password only, no GMac/encryption
    sec_high = dlms.SecuritySetup("0.0.43.0.1.255")
    sec_high.security_policy = dlms.SecurityPolicy.NOTHING

    # SecuritySetup for High GMAC authentication/encryption
    sec_gmac = dlms.SecuritySetup("0.0.43.0.2.255")
    sec_gmac.security_policy     = dlms.SecurityPolicy.AUTHENTICATED_ENCRYPTED
    sec_gmac.security_suite      = 0
    sec_gmac.server_system_title = sec["st_server"]
    sec_gmac.client_system_title = sec["st_client"]
    sec_gmac.guek                = sec["guek"]
    sec_gmac.gak                 = sec["gak"]
    return sec_high, sec_gmac


# ======================= 4) Association objects (password/security mount points) =======================
def build_assocs(sec, business, sec_high, sec_gmac):
    """None / Low / High / HighGMac association objects at four levels."""
    def ctx():
        return dlms.DLMSContext(maxSendPduSize=128, maxReceivePduSize=128,
                                conformance=FULL_CONF)

    assoc_none = dlms.AssociationLogicalName("0.0.40.0.1.255")
    assoc_none.auth_mechanism = "None"
    assoc_none.clientSAP      = 0x10
    assoc_none.objects        = list(business)
    assoc_none.context        = ctx()

    assoc_low = dlms.AssociationLogicalName("0.0.40.0.2.255")
    assoc_low.auth_mechanism  = "Low"
    assoc_low.secret          = sec["pwd_low"]      # <- LOW password
    assoc_low.clientSAP       = 2
    assoc_low.objects         = list(business)
    assoc_low.security_setup  = sec_high
    assoc_low.context         = ctx()

    assoc_high = dlms.AssociationLogicalName("0.0.40.0.3.255")
    assoc_high.auth_mechanism = "High"
    assoc_high.secret         = sec["pwd_high"]     # <- HIGH password
    assoc_high.clientSAP      = 5
    assoc_high.objects        = list(business)
    assoc_high.security_setup = sec_high
    assoc_high.context        = ctx()

    assoc_gmac = dlms.AssociationLogicalName("0.0.40.0.4.255")
    assoc_gmac.auth_mechanism = "HighGMac"
    assoc_gmac.clientSAP      = 4
    assoc_gmac.objects        = list(business)
    assoc_gmac.security_setup = sec_gmac
    assoc_gmac.context        = ctx()

    return assoc_none, assoc_low, assoc_high, assoc_gmac


# ======================= 5) Main server flow =======================
def build_server():
    """Assemble and return the server (including the connection)."""
    # Read secrets + set KEK
    try:
        sec = load_secrets()
    except RuntimeError:
        if not AUTO_PROVISION:
            raise
        print("[!] Secrets not pre-provisioned; demo mode writes default values automatically (disable AUTO_PROVISION in production)")
        provision_secrets()
        sec = load_secrets()

    # SecuritySetup + business objects + association objects
    business = build_business()
    sec_high, sec_gmac = build_security(sec)
    assocs = build_assocs(sec, business, sec_high, sec_gmac)

    # Connection: serial (HDLC). Optical/mobile/generic connections work the same way, just change the type
    hdlc = dlms.IecHdlcSetup(
        "0.0.22.0.0.255",
        commSpeed=HDLC_BAUD, windowSizeRx=1, windowSizeTx=1,
        maxInfoLenTx=128, maxInfoLenRx=128, timeout=120, deviceAddr=HDLC_DEV_ADDR,
    )
    conn = dlms.SerialConnection(uart_port=UART_PORT, hdlc_setup=hdlc,
                                 use_logical_name=True)

    # Register objects + connection
    server = dlms.Server(serial_number=SERIAL_NUMBER, flag_id=FLAG_ID)
    for obj in business + [sec_high, sec_gmac]:
        server.add_object(obj)
    for a in assocs:
        server.add_object(a)
    server.add_connection(conn)
    return server


def main():
    print("=" * 60)
    print("[Server] DLMS security server demo (password + GMAC + KEK)")
    print("=" * 60)
    if SecureData is None:
        print("[Error] SecureData module not enabled (requires MICROPY_QPY_MODULE_SECUREDATA)")
        return -1

    server = build_server()
    server.run()
    print("[Server] Started, waiting for clients (None/Low/High/HighGMac) to connect...")
    try:
        while True:
            utime.sleep(1)
    except KeyboardInterrupt:
        server.stop()
        print("[Server] Stopped")
    return 0


if __name__ == "__main__":
    main()


```
Client
```python
import dlms
from dlms import Authentication

try:
    import SecureData
except ImportError:
    SecureData = None

# ======================= Configuration area (non-confidential, can be hardcoded) =======================
UART_PORT     = 2                  # UART used by the client (cross-connected to UART2 of the server)
HDLC_BAUD     = 9600               # Same as IecHdlcSetup.commSpeed on the server
HDLC_DEV_ADDR = 0x10
SERVER_SERIAL = 12345              # Server serial number

# Demo convenience switch: automatically write default values when secrets are not pre-provisioned (must be False in production!)
AUTO_PROVISION = True

# SecureData slot plan (identical to the server)
SLOT_KEK         = 1    # 16B master key KEK
SLOT_PWD_LOW     = 2    # LOW  password (8B)
SLOT_PWD_HIGH    = 3    # HIGH password (8B)
SLOT_GMAC_SERVER = 4    # 8B  server system title
SLOT_GMAC_CLIENT = 5    # 8B  client system title
SLOT_GMAC_GUEK   = 6    # 16B unicast encryption key
SLOT_GMAC_GAK    = 7    # 16B authentication key
# =====================================================================


# ======================= 1) SecureData utilities (same as the server) =======================
def _store(index, data):
    if SecureData is None:
        raise RuntimeError("SecureData module not enabled")
    if SecureData.Store(index, data, len(data)) < 0:
        raise RuntimeError("SecureData.Store(slot=%d) failed" % index)


def _read_exact(index, expect_len, name):
    if SecureData is None:
        raise RuntimeError("SecureData module not enabled")
    buf = bytearray(expect_len)
    n = SecureData.Read(index, buf, expect_len)
    if n != expect_len:
        raise RuntimeError("%s not pre-provisioned (slot=%d, read %d/%d)"
                           % (name, index, n, expect_len))
    return bytes(buf)


def provision_secrets():
    """Run once in production/at first startup: write the same set of default secrets on the client side."""
    _store(SLOT_KEK,         bytes([0x00,0x01,0x02,0x03,0x04,0x05,0x06,0x07,
                                    0x08,0x09,0x0A,0x0B,0x0C,0x0D,0x0E,0x0F]))
    _store(SLOT_PWD_LOW,     b"low12345")
    _store(SLOT_PWD_HIGH,    b"high12345")
    _store(SLOT_GMAC_SERVER, b"GRX12345")
    _store(SLOT_GMAC_CLIENT, b"GRX54321")
    _store(SLOT_GMAC_GUEK,   bytes([0x10,0x11,0x12,0x13,0x14,0x15,0x16,0x17,
                                    0x18,0x19,0x1A,0x1B,0x1C,0x1D,0x1E,0x1F]))
    _store(SLOT_GMAC_GAK,    bytes([0xD0,0xD1,0xD2,0xD3,0xD4,0xD5,0xD6,0xD7,
                                    0xD8,0xD9,0xDA,0xDB,0xDC,0xDD,0xDE,0xDF]))
    print("[provision] Client secrets written to SecureData (delete after production deployment)")


def load_secrets():
    """Read the secrets needed by the client from secure storage. Never print these values."""
    return dict(
        pwd_low  = _read_exact(SLOT_PWD_LOW,  8, "LOW password"),
        pwd_high = _read_exact(SLOT_PWD_HIGH, 8, "HIGH password"),
        st_client = _read_exact(SLOT_GMAC_CLIENT, 8, "client system title"),
        guek = _read_exact(SLOT_GMAC_GUEK, 16, "GUEK"),
        gak  = _read_exact(SLOT_GMAC_GAK,  16, "GAK"),
    )


# ======================= 2) Serial connection (driven by the C layer) =======================
def _build_serial_conn():
    """Construct a C-layer-driven SerialConnection (8N1 HDLC, client mode).

    After identifying a SerialConnection, dlms_client_connect() automatically:
      - Opens the UART (8N1) using IecHdlcSetup.commSpeed
      - Receives 0x7E..0x7E HDLC frames (located by the length field)
    No need to open the UART or parse frames in Python.
    """
    hdlc = dlms.IecHdlcSetup("0.0.22.0.0.255",
                             commSpeed=HDLC_BAUD, deviceAddr=HDLC_DEV_ADDR)
    return dlms.SerialConnection(uart_port=UART_PORT, hdlc_setup=hdlc,
                                 use_logical_name=True)


# ======================= 3) Business objects (same OBIS as the server) =======================
LN_ENERGY  = "1.0.1.8.0.255"
LN_VOLT    = "1.0.32.7.0.255"
LN_CONFIG  = "1.0.25.1.0.255"
LN_LOWREAD = "1.0.11.1.0.255"
LN_HIGHREAD = "1.0.12.1.0.255"


def _read_attr(client, ln, attr, name):
    obj = dlms.Register(ln, 0)
    try:
        client.read(obj, attr)
        print("[OK  ] {} attr{} = {}".format(name, attr, getattr(obj, "value", None)))
    except Exception as e:
        print("[FAIL] {} attr{} : {}".format(name, attr, e))


def _write_attr(client, ln, attr, value, name):
    obj = dlms.Register(ln, 0)
    obj.value = value
    try:
        client.write(obj, attr)
        print("[OK  ] {} attr{} written {} successfully".format(name, attr, value))
    except Exception as e:
        print("[FAIL] {} attr{} write: {}".format(name, attr, e))


# ======================= 4) HIGH password authentication demo =======================
def demo_high(sec):
    print("--- HIGH password authentication (HLS challenge-response) ---")
    conn = _build_serial_conn()
    try:
        client = dlms.Client(
            client_address=5,                              # Corresponds to assoc_high.clientSAP
            server_address=dlms.hdlc_server_address(SERVER_SERIAL),
            authentication=dlms.Authentication.HIGH,
            password=sec["pwd_high"].decode(),             # str, same as assoc_high.secret
            security=0x00,                                 # Password authentication does not encrypt
        )
        client.connect(conn)                               # C layer opens UART(8N1) + HDLC send/receive
        print("[HIGH] Association succeeded")
        _read_attr(client, LN_ENERGY, 2, "energy")
        _read_attr(client, LN_CONFIG, 2, "config")
        _write_attr(client, LN_CONFIG, 2, 999, "config")   # HIGH can write
        try:
            client.disconnect()                            # C layer deinit UART
        except Exception:
            pass
    except Exception as e:
        print("[HIGH] Failed: {}".format(e))


# ======================= 5) High GMAC authentication/encryption demo =======================
def demo_gmac(sec):
    print("--- High GMAC authentication/encryption ---")
    conn = _build_serial_conn()
    try:
        client = dlms.Client(
            client_address=4,                              # Corresponds to assoc_gmac.clientSAP
            server_address=dlms.hdlc_server_address(SERVER_SERIAL),
            authentication=dlms.Authentication.HIGH_GMAC,
            system_title=sec["st_client"],                 # 8B, same as client_system_title on the server
            authentication_key=sec["gak"],                 # 16B, same as sec_gmac.gak
            block_cipher_key=sec["guek"],                  # 16B, same as sec_gmac.guek
            security=0x30,                                 # AUTHENTICATION_ENCRYPTION
        )
        client.connect(conn)                               # C layer opens UART(8N1) + HDLC send/receive
        print("[GMAC] Association succeeded (GMac authentication + encryption)")
        _read_attr(client, LN_ENERGY, 2, "energy")
        try:
            client.disconnect()                            # C layer deinit UART
        except Exception:
            pass
    except Exception as e:
        print("[GMAC] Failed: {}".format(e))


# ======================= 6) Main flow =======================
def main():
    print("=" * 60)
    print("[Client] DLMS security client demo (HIGH password + High GMAC)")
    print("[Client] Server serial number {}  UART{}  {} bps".format(
        SERVER_SERIAL, UART_PORT, HDLC_BAUD))
    print("=" * 60)
    if SecureData is None:
        print("[Error] SecureData module not enabled (requires MICROPY_QPY_MODULE_SECUREDATA)")
        return -1

    try:
        sec = load_secrets()
    except RuntimeError:
        if not AUTO_PROVISION:
            raise
        print("[!] Client secrets not pre-provisioned; demo mode writes default values automatically (disable AUTO_PROVISION in production)")
        provision_secrets()
        sec = load_secrets()

    demo_high(sec)
    print()
    demo_gmac(sec)
    return 0


if __name__ == "__main__":
    main()

```

## Connection

A connection represents the physical or logical transport channel through which a DLMS client communicates with a server. Each connection type encapsulates a different underlying medium (UART, optical port, cellular UDP or custom Python I/O), and all of them are added to the server through `server.add_connection(conn)`. After `server.start()` is called, the server starts a dedicated thread for each connection.

---


| Connection method | Directly required objects | Optional/indirect objects | Typical scenario |
|---|---|---|---|
| `SerialConnection` | `IecHdlcSetup` | None | HDLC over UART |
| `OpticalConnection` | `LocalPortSetup` + `IecHdlcSetup` | None | HDLC after Mode E negotiation |
| `MobileConnection` | `TcpUdpSetup` + `GprsSetup` + `GsmDiagnostic` + `recv_buffer` | `relay_tcp_setup` optional; `IPv4Setup` usually associated indirectly through `TcpUdpSetup` | Cellular TCP/UDP |
| `GenericConnection` (`HDLC`) | `IecHdlcSetup` | None | HDLC over a custom bearer |
| `GenericConnection` (`WRAPPER`) | `TcpUdpSetup` | `IPv4Setup` indirectly | WRAPPER over a custom bearer |
| `GenericConnection` (`HDLC_WITH_MODE_E`) | `IecHdlcSetup` + `LocalPortSetup` | None | Mode E + HDLC over a custom bearer |

---

### SerialConnection

A serial connection. It manages the UART internally in a C thread. Suitable for direct-wired scenarios that need no custom transport logic.

Server example
```python
# -*- coding: utf-8 -*-
"""
DLMS server-side script (module A / meter) — unified NONE/LOW/HIGH authentication version
==================================================================
Provides DLMS/COSEM services over SerialConnection (HDLC over UART).
One server registers three association objects at the same time, corresponding to the three authentication levels;
clients select the connection as needed.

The three authentication levels (each with a different client SAP, used to distinguish connections):
  * NONE (0x10): no authentication, associate directly
  * LOW  (0x20): password authentication (LOW); assoc.secret is verified during the AARE phase
  * HIGH (0x30): HLS challenge-response authentication, with secret used as the challenge key

Object access control (using the cascading semantics of access_control.c):
  * energy / voltage / ext_energy / param / ldn:
      Configure {Authentication.NONE: {...}} — all authentication levels (including LOW/HIGH)
      hit this configuration, and read/write permissions for attribute 2 follow the configuration.
  * config_reg (1.0.25.1.0.255):
      Configure only {Authentication.HIGH: {2: READ_WRITE}} —
      NONE / LOW connections cannot match during cascading and fall back to the C fallback in events.c (read-only),
      so writes are rejected (READ_WRITE_DENIED); only HIGH connections can write.

Wiring (module A  <->  module B):
    A.UART_TX  ----> B.UART_RX
    A.UART_RX  <---- B.UART_TX
    A.GND      ----  B.GND      (a common ground is mandatory, otherwise levels cannot be determined)

Key points:
  * The client side of SerialConnection is forced to use the HDLC frame format,
    so the server-side interface_type must remain the default HDLC (do not use WRAPPER).
  * The baud rate (commSpeed) must be identical on both ends.
  * The client client_address must equal the clientSAP of the corresponding association object.
"""

import dlms
from dlms import Conformance
import utime

# ============================ Configuration area ============================
UART_PORT   = 2        # UART port used by module A
BAUD        = 9600     # Baud rate; must match the client
FLAG_ID     = "GRX"    # Vendor code (3 characters)
SERIAL_NUM  = 12345    # Meter serial number (≤5 digits, set by set_serial_number in Python mode)
PASSWORD    = "Quectel"  # LOW/HIGH authentication password (compared directly for LOW, used as the challenge key for HIGH)

# Client SAP for each of the three authentication levels (must differ; clients route by this)
SAP_NONE = 0x10    # NONE authentication association object
SAP_LOW  = 0x20    # LOW  authentication association object
SAP_HIGH = 0x30    # HIGH authentication association object

# Server address = serial number % 10000 + 1000
#   Python server mode: 12345 -> 2345 + 1000 = 3345
SERVER_ADDR = SERIAL_NUM % 10000 + 1000   # = 3345, also used as the IecHdlcSetup device address
# ================================================================

# Python server mode (CONFIG_DLMS_BUILTIN_SERVER disabled): events.c takes effect,
# svr_isTarget reads SRV_SERIAL_NUMBER (set by this call),
# and the client server_address must == that value % 10000 + 1000.
dlms.set_serial_number(SERIAL_NUM)

# ============================ COSEM objects ============================
# Energy register: attribute 2 (value) is readable and writable — writable at all authentication levels
energy = dlms.Register(
    "1.0.1.8.0.255",
    default_value=12345,
    scaler=1,
    access={
        dlms.Authentication.NONE: {
            2: dlms.AccessMode.READ_WRITE,   # value: writable by clients
            3: dlms.AccessMode.READ,         # scaler/unit
        }
    }
)

# Voltage register: read-only — read-only at all authentication levels
voltage = dlms.Register(
    "1.0.32.7.0.255",
    default_value=230,
    scaler=1,
    access={
        dlms.Authentication.NONE: {
            2: dlms.AccessMode.READ,
            3: dlms.AccessMode.READ,
        }
    }
)

# High-privilege register: writable only by HIGH authentication — demonstrates "some objects need higher privileges"
# Only Authentication.HIGH is configured, so writes from NONE/LOW connections are rejected (READ_WRITE_DENIED).
config_reg = dlms.Register(
    "1.0.25.1.0.255",          # Tariff/parameter configuration register (illustrative)
    default_value=0,
    scaler=0,
    access={
        dlms.Authentication.HIGH: {
            2: dlms.AccessMode.READ_WRITE,   # value: writable only by HIGH
            3: dlms.AccessMode.READ,
        }
    }
)

# Extended register (ExtendedRegister, COSEM class 4): value is readable and writable
ext_energy = dlms.ExtendedRegister(
    "1.0.1.8.1.255",
    value=500,
    scaler=0,
    unit=dlms.Unit.ACTIVE_ENERGY,
    status=0,
    access={
        dlms.Authentication.NONE: {
            2: dlms.AccessMode.READ_WRITE,   # value: writable by clients
            3: dlms.AccessMode.READ,         # scaler/unit
            4: dlms.AccessMode.READ,         # status
            5: dlms.AccessMode.READ,         # capture_time
        }
    }
)
ext_energy.capture_time = (2026, 8, 20, 12, 0, 0)

# Parameter object: readable and writable
param = dlms.Data(
    "0.0.1.1.0.255",
    access={dlms.Authentication.NONE: {2: dlms.AccessMode.READ_WRITE}}
)
param.value = 42

# Logical device name LDN: read-only
ldn = dlms.Data(
    "0.0.42.0.0.255",
    access={dlms.Authentication.NONE: {2: dlms.AccessMode.READ}}
)
ldn.value = b"SN12345"

# ------------------------------------------------------------------
# Object for demonstrating read permission levels (demonstrates only the read permission of attr2)
# ------------------------------------------------------------------

# Public read-only register: readable with NONE authentication (readable at all authentication levels)
public_read_reg = dlms.Register(
    "1.0.10.1.0.255",          # Public readout register (illustrative)
    default_value=100,
    scaler=0,
    access={
        dlms.Authentication.NONE: {
            2: dlms.AccessMode.READ,   # readable by NONE (and by LOW/HIGH after cascading)
        }
    }
)

# LOW-level readable register: readable only with LOW (or higher) authentication.
# Key point: the NONE level must be explicitly configured as AccessMode.NONE (closed off), otherwise NONE connections
# match no configuration during cascading and fall back to the C fallback in events.c (NONE defaults to READ, so it becomes readable).
low_read_reg = dlms.Register(
    "1.0.11.1.0.255",          # Readout register requiring LOW permission (illustrative)
    default_value=200,
    scaler=0,
    access={
        dlms.Authentication.NONE: {
            2: dlms.AccessMode.NONE,   # NONE connection: not readable
        },
        dlms.Authentication.LOW: {
            2: dlms.AccessMode.READ,   # LOW connection: readable
        },
        dlms.Authentication.HIGH: {
            2: dlms.AccessMode.READ,   # HIGH connection: readable (cascading hits the HIGH level)
        },
    }
)

# HIGH-level readable register: readable only with HIGH authentication.
# The NONE / LOW levels are both explicitly configured as AccessMode.NONE and closed off.
high_read_reg = dlms.Register(
    "1.0.12.1.0.255",          # Readout register requiring HIGH permission (illustrative)
    default_value=300,
    scaler=0,
    access={
        dlms.Authentication.NONE: {
            2: dlms.AccessMode.NONE,   # NONE connection: not readable
        },
        dlms.Authentication.LOW: {
            2: dlms.AccessMode.NONE,   # LOW connection: not readable
        },
        dlms.Authentication.HIGH: {
            2: dlms.AccessMode.READ,   # HIGH connection: readable
        },
    }
)

# ------------------------------------------------------------------
# Type-level fallback access control (ensures write permissions always take effect)
# ------------------------------------------------------------------
dlms.set_default_access(
    dlms.Register,
    {
        dlms.Authentication.NONE: {
            2: dlms.AccessMode.READ_WRITE,
            3: dlms.AccessMode.READ,
        }
    }
)
dlms.set_default_access(
    dlms.Data,
    {
        dlms.Authentication.NONE: {
            2: dlms.AccessMode.READ_WRITE,
        }
    }
)

# ------------------ HDLC link-layer configuration ------------------
hdlc = dlms.IecHdlcSetup(
    "0.0.22.0.0.255",
    commSpeed=BAUD,
    windowSizeRx=1,
    windowSizeTx=1,
    maxInfoLenTx=128,
    maxInfoLenRx=128,
    timeout=120,
    deviceAddr=SERVER_ADDR,
)

# All business objects registered on the server (each association object holds its own view of the object list)
all_objects = [
    energy, voltage, config_reg,
    public_read_reg, low_read_reg, high_read_reg,
    param, ldn, hdlc, ext_energy,
]

# ------------------ Association object 1: NONE authentication ------------------
assoc_none = dlms.AssociationLogicalName("0.0.40.0.1.255")
assoc_none.auth_mechanism = "None"
assoc_none.clientSAP = SAP_NONE
assoc_none.objects = list(all_objects)
assoc_none.context = dlms.DLMSContext(
    maxSendPduSize=128,
    maxReceivePduSize=128,
    conformance=Conformance.BLOCK_TRANSFER_WITH_ACTION | Conformance.BLOCK_TRANSFER_WITH_SET_OR_WRITE |
                Conformance.BLOCK_TRANSFER_WITH_GET_OR_READ | Conformance.SET |
                Conformance.SELECTIVE_ACCESS | Conformance.ACTION |
                Conformance.MULTIPLE_REFERENCES | Conformance.GET,
)

# ------------------ Association object 2: LOW authentication ------------------
assoc_low = dlms.AssociationLogicalName("0.0.40.0.2.255")
assoc_low.auth_mechanism = "Low"
assoc_low.secret = b"Quectel"        # Password; must match the LOW client password
assoc_low.clientSAP = SAP_LOW
assoc_low.objects = list(all_objects)
assoc_low.context = dlms.DLMSContext(
    maxSendPduSize=128,
    maxReceivePduSize=128,
    conformance=Conformance.BLOCK_TRANSFER_WITH_ACTION | Conformance.BLOCK_TRANSFER_WITH_SET_OR_WRITE |
                Conformance.BLOCK_TRANSFER_WITH_GET_OR_READ | Conformance.SET |
                Conformance.SELECTIVE_ACCESS | Conformance.ACTION |
                Conformance.MULTIPLE_REFERENCES | Conformance.GET,
)

# ------------------ Association object 3: HIGH authentication ------------------
assoc_high = dlms.AssociationLogicalName("0.0.40.0.3.255")
assoc_high.auth_mechanism = "High"
assoc_high.secret = b"Quectel"       # HLS challenge key; must match the HIGH client password
assoc_high.clientSAP = SAP_HIGH
assoc_high.objects = list(all_objects)
assoc_high.context = dlms.DLMSContext(
    maxSendPduSize=128,
    maxReceivePduSize=128,
    conformance=Conformance.BLOCK_TRANSFER_WITH_ACTION | Conformance.BLOCK_TRANSFER_WITH_SET_OR_WRITE |
                Conformance.BLOCK_TRANSFER_WITH_GET_OR_READ | Conformance.SET |
                Conformance.SELECTIVE_ACCESS | Conformance.ACTION |
                Conformance.MULTIPLE_REFERENCES | Conformance.GET,
)

# ============================ Server ============================
server = dlms.Server(serial_number=SERIAL_NUM, flag_id=FLAG_ID)
for obj in all_objects + [assoc_none, assoc_low, assoc_high]:
    server.add_object(obj)

# SerialConnection: the C layer drives the UART; the server listens and replies automatically
serial_conn = dlms.SerialConnection(
    uart_port=UART_PORT,
    hdlc_setup=hdlc,
    flowcontrol=0,
    interface_type=dlms.InterfaceType.HDLC,  # Must be HDLC (same as the client)
    use_logical_name=True,
)

server.add_connection(serial_conn)
server.run()   # Non-blocking; connections are monitored in background threads
print("[Server] DLMS server (NONE/LOW/HIGH) running on UART{} @ {} baud".format(UART_PORT, BAUD))
print("[Server] Serial num={}, Server addr={}, password={}".format(SERIAL_NUM, SERVER_ADDR, PASSWORD))
print("[Server] SAPs: NONE=0x{:02X} LOW=0x{:02X} HIGH=0x{:02X}".format(SAP_NONE, SAP_LOW, SAP_HIGH))
print("[Server] Objects: energy(1.0.1.8.0.255) voltage(1.0.32.7.0.255) config(HIGH-w) ext(1.0.1.8.1.255) param")
print("[Server] Read levels: public(1.0.10.1.0.255,NONE+) low(1.0.11.1.0.255,LOW+) high(1.0.12.1.0.255,HIGH)")

# ============================ Main loop ============================
# Simulate periodic meter sampling and update the register values (clients can read the changing voltage)
try:
    seq = 0
    while True:
        seq += 1
        v = 228 + (seq % 7)          # 230/229/... fluctuation, simulating real sampling
        voltage.value = v
        print("[Server] sample: voltage={} V, energy={}".format(v, energy.value))
        utime.sleep(5)
except KeyboardInterrupt:
    server.stop()
    print("[Server] stopped")

```

Client (NONE)
```python
# -*- coding: utf-8 -*-
"""
DLMS client script (module B / concentrator) — NONE authentication version
==================================================================
Reads from/writes to the server (module A) over SerialConnection (HDLC over UART);

this script uses a NONE authentication connection (client_address = 0x10, corresponding to the server's NONE association):
  * energy / ext_energy / param: readable and writable (the server configured NONE-level READ_WRITE)
  * voltage:                      read-only
  * config_reg (1.0.25.1.0.255): readable, but writes are rejected (only HIGH can write)

Wiring (module A  <->  module B):
    B.UART_RX  <---- A.UART_TX
    B.UART_TX  ----> A.UART_RX
    B.GND      ----  A.GND      (a common ground is mandatory)

Key points:
  * client_address must equal the clientSAP of the association object for the corresponding authentication level (0x10).
  * server_address must equal server serial number % 10000 + 1000.
  * The baud rate must match the server (commSpeed).
"""

import dlms
import utime

# ============================ Configuration area ============================
UART_PORT = 2        # UART port used by module B
BAUD      = 9600     # Baud rate; must match the server

# Server-side serial number — must match SERIAL_NUM in the server script!
SERVER_SERIAL = 12345

CLIENT_ADDR = 0x10   # clientSAP of the NONE authentication association object
# Server address = serial number % 10000 + 1000
SERVER_ADDR = SERVER_SERIAL % 10000 + 1000   # = 3345
AUTH        = dlms.Authentication.NONE       # NONE authentication

# Logical names of the demo objects (all are real objects on the server)
LN_ENERGY = "1.0.1.8.0.255"    # Energy register (Register, writable)
LN_VOLT   = "1.0.32.7.0.255"   # Voltage register (Register, read-only)
LN_EXT    = "1.0.1.8.1.255"    # Extended energy register (ExtendedRegister, writable)
LN_PARAM  = "0.0.1.1.0.255"    # Parameter Data (writable)
LN_CONFIG = "1.0.25.1.0.255"   # High-privilege register (Register, writable only by HIGH authentication)
LN_PUBLIC = "1.0.10.1.0.255"   # Public read-only register (readable by NONE+)
LN_LOWREAD = "1.0.11.1.0.255"  # LOW+ readable register (not readable under NONE)
LN_HIGHREAD = "1.0.12.1.0.255" # Register readable only with HIGH (not readable under NONE/LOW)
# ================================================================

# ------------------ HDLC link-layer configuration (must match the server) ------------------
hdlc = dlms.IecHdlcSetup(
    "0.0.22.0.0.255",
    commSpeed=BAUD,
    windowSizeRx=1,
    windowSizeTx=1,
    maxInfoLenTx=128,
    maxInfoLenRx=128,
    timeout=120,
    deviceAddr=0x10,
)

serial_conn = dlms.SerialConnection(
    uart_port=UART_PORT,
    hdlc_setup=hdlc,
    flowcontrol=0,
    interface_type=dlms.InterfaceType.HDLC,  # Must be HDLC
    use_logical_name=True,
)

client = dlms.Client(
    client_address=CLIENT_ADDR,
    server_address=SERVER_ADDR,
    authentication=AUTH,
    use_logical_name=True,
)


def read_attr(ln, attr):
    """Read a single attribute; returns None and prints the error on failure."""
    try:
        val = client.read(ln, attr)
        print("[Read ] {} attr{} = {}".format(ln, attr, val))
        return val
    except Exception as e:
        print("[Read ] {} attr{} FAILED: {}".format(ln, attr, e))
        return None


def write_attr(ln, attr, value):
    """Write a single attribute; returns whether it succeeded."""
    try:
        client.write(ln, attr, value)
        print("[Write] {} attr{} = {} OK".format(ln, attr, value))
        return True
    except Exception as e:
        print("[Write] {} attr{} = {} FAILED: {}".format(ln, attr, value, e))
        return False


def run_once():
    """One test round: read all objects -> write -> read back to verify."""
    print("-" * 50)

    # 1) Read
    volt = read_attr(LN_VOLT, 2)          # Voltage register value (read-only)
    read_attr(LN_ENERGY, 2)               # Energy register value
    read_attr(LN_EXT, 2)                  # Extended energy register value
    read_attr(LN_PARAM, 2)                # Parameter

    # 2) Write the energy register (attribute 2 value) — writable under NONE
    new_energy = (volt or 0) + 1000
    write_attr(LN_ENERGY, 2, new_energy)

    # 3) Write the extended energy register + parameter object — writable under NONE
    write_attr(LN_EXT, 2, 888)
    write_attr(LN_PARAM, 2, 100)

    # 4) High-privilege register: readable but not writable under a NONE connection (expect READ_WRITE_DENIED)
    read_attr(LN_CONFIG, 2)
    write_attr(LN_CONFIG, 2, 9999)

    # 5) Read permission level verification (NONE connection)
    read_attr(LN_PUBLIC, 2)     # Expect: OK (readable by NONE)
    read_attr(LN_LOWREAD, 2)    # Expect: FAILED (readable only by LOW+)
    read_attr(LN_HIGHREAD, 2)   # Expect: FAILED (readable only by HIGH)

    # 6) Read-back verification
    read_attr(LN_ENERGY, 2)
    read_attr(LN_EXT, 2)
    read_attr(LN_PARAM, 2)


def main():
    print("[Client] Connecting to server via UART{} @ {} baud (NONE auth)...".format(UART_PORT, BAUD))
    print("[Client] client_addr=0x{:02X}, server_addr={}".format(CLIENT_ADDR, SERVER_ADDR))

    while True:
        try:
            client.connect(serial_conn)     # Blocks until association (AARQ/AARE) completes
            print("[Client] connected & associated! (NONE auth)")
            run_once()
            break
        except Exception as e:
            print("[Client] connect/run failed: {}".format(e))
            utime.sleep(3)

    try:
        while True:
            utime.sleep(10)
            read_attr(LN_VOLT, 2)          # Periodically read the voltage sampled by the server
            read_attr(LN_ENERGY, 2)
    except KeyboardInterrupt:
        pass
    finally:
        try:
            client.disconnect()
            print("[Client] disconnected")
        except Exception:
            pass


main()

```

Client (LOW)
```python
# -*- coding: utf-8 -*-
"""
DLMS client script (module B / concentrator) — LOW authentication version
==================================================================
Reads from/writes to the server (module A) over SerialConnection (HDLC over UART)

This script uses a LOW authentication connection (client_address = 0x20, corresponding to the server's LOW association):
  * Password authentication: password must match the server's assoc_low.secret,
    otherwise the AARE rejects the association with AUTHENTICATION_FAILURE.
  * energy / ext_energy / param: readable and writable (the server's NONE-level READ_WRITE
    still takes effect under LOW connections thanks to the cascading semantics of access_control.c)
  * voltage:                      read-only
  * config_reg (1.0.25.1.0.255): readable, but writes are rejected (only HIGH can write)

Wiring (module A  <->  module B):
    B.UART_RX  <---- A.UART_TX
    B.UART_TX  ----> A.UART_RX
    B.GND      ----  A.GND      (a common ground is mandatory)

Key points:
  * client_address must equal the clientSAP of the association object for the corresponding authentication level (0x20).
  * server_address must equal server serial number % 10000 + 1000.
  * The baud rate must match the server (commSpeed).
"""

import dlms
import utime

# ============================ Configuration area ============================
UART_PORT = 2        # UART port used by module B
BAUD      = 9600     # Baud rate; must match the server

# Server-side serial number — must match SERIAL_NUM in the server script!
SERVER_SERIAL = 12345

CLIENT_ADDR = 0x20   # clientSAP of the LOW authentication association object (SAP_LOW in dlms_server.py)
# Server address = serial number % 10000 + 1000
SERVER_ADDR = SERVER_SERIAL % 10000 + 1000   # = 3345
AUTH        = dlms.Authentication.LOW        # LOW authentication (password)
PASSWORD    = "Quectel"                      # Must match the server's assoc_low.secret

# Logical names of the demo objects (all are real objects on the server)
LN_ENERGY = "1.0.1.8.0.255"    # Energy register (Register, writable)
LN_VOLT   = "1.0.32.7.0.255"   # Voltage register (Register, read-only)
LN_EXT    = "1.0.1.8.1.255"    # Extended energy register (ExtendedRegister, writable)
LN_PARAM  = "0.0.1.1.0.255"    # Parameter Data (writable)
LN_CONFIG = "1.0.25.1.0.255"   # High-privilege register (Register, writable only by HIGH authentication)
LN_PUBLIC = "1.0.10.1.0.255"   # Public read-only register (readable by NONE+)
LN_LOWREAD = "1.0.11.1.0.255"  # LOW+ readable register (not readable under NONE)
LN_HIGHREAD = "1.0.12.1.0.255" # Register readable only with HIGH (not readable under NONE/LOW)
# ================================================================

# ------------------ HDLC link-layer configuration (must match the server) ------------------
hdlc = dlms.IecHdlcSetup(
    "0.0.22.0.0.255",
    commSpeed=BAUD,
    windowSizeRx=1,
    windowSizeTx=1,
    maxInfoLenTx=128,
    maxInfoLenRx=128,
    timeout=120,
    deviceAddr=0x10,
)

serial_conn = dlms.SerialConnection(
    uart_port=UART_PORT,
    hdlc_setup=hdlc,
    flowcontrol=0,
    interface_type=dlms.InterfaceType.HDLC,  # Must be HDLC
    use_logical_name=True,
)

client = dlms.Client(
    client_address=CLIENT_ADDR,
    server_address=SERVER_ADDR,
    authentication=AUTH,
    password=PASSWORD,       # LOW authentication password
    use_logical_name=True,
)


def read_attr(ln, attr):
    """Read a single attribute; returns None and prints the error on failure."""
    try:
        val = client.read(ln, attr)
        print("[Read ] {} attr{} = {}".format(ln, attr, val))
        return val
    except Exception as e:
        print("[Read ] {} attr{} FAILED: {}".format(ln, attr, e))
        return None


def write_attr(ln, attr, value):
    """Write a single attribute; returns whether it succeeded."""
    try:
        client.write(ln, attr, value)
        print("[Write] {} attr{} = {} OK".format(ln, attr, value))
        return True
    except Exception as e:
        print("[Write] {} attr{} = {} FAILED: {}".format(ln, attr, value, e))
        return False


def run_once():
    """One test round: read all objects -> write -> read back to verify."""
    print("-" * 50)

    # 1) Read
    volt = read_attr(LN_VOLT, 2)          # Voltage register value (read-only)
    read_attr(LN_ENERGY, 2)               # Energy register value
    read_attr(LN_EXT, 2)                  # Extended energy register value
    read_attr(LN_PARAM, 2)                # Parameter

    # 2) Write the energy register (attribute 2 value) — writable under LOW
    new_energy = (volt or 0) + 1000
    write_attr(LN_ENERGY, 2, new_energy)

    # 3) Write the extended energy register + parameter object — writable under LOW
    write_attr(LN_EXT, 2, 888)
    write_attr(LN_PARAM, 2, 100)

    # 4) High-privilege register: readable but not writable under a LOW connection (expect READ_WRITE_DENIED)
    read_attr(LN_CONFIG, 2)
    write_attr(LN_CONFIG, 2, 9999)

    # 5) Read permission level verification (LOW connection)
    read_attr(LN_PUBLIC, 2)     # Expect: OK (readable by NONE)
    read_attr(LN_LOWREAD, 2)    # Expect: OK (readable by LOW+)
    read_attr(LN_HIGHREAD, 2)   # Expect: FAILED (readable only by HIGH)

    # 6) Read-back verification
    read_attr(LN_ENERGY, 2)
    read_attr(LN_EXT, 2)
    read_attr(LN_PARAM, 2)


def main():
    print("[Client] Connecting to server via UART{} @ {} baud (LOW auth)...".format(UART_PORT, BAUD))
    print("[Client] client_addr=0x{:02X}, server_addr={}, password={}".format(
        CLIENT_ADDR, SERVER_ADDR, PASSWORD))

    while True:
        try:
            client.connect(serial_conn)     # Blocks until association (AARQ/AARE) completes
            print("[Client] connected & associated! (LOW auth)")
            run_once()
            break
        except Exception as e:
            print("[Client] connect/run failed: {}".format(e))
            utime.sleep(3)

    try:
        while True:
            utime.sleep(10)
            read_attr(LN_VOLT, 2)          # Periodically read the voltage sampled by the server
            read_attr(LN_ENERGY, 2)
    except KeyboardInterrupt:
        pass
    finally:
        try:
            client.disconnect()
            print("[Client] disconnected")
        except Exception:
            pass


main()

```

Client (HIGH)
```python
# -*- coding: utf-8 -*-
"""
DLMS client script (module B / concentrator) — HIGH authentication version
==================================================================
Reads from/writes to the server (module A) over SerialConnection (HDLC over UART)

This script uses a HIGH authentication connection (client_address = 0x30, corresponding to the server's HIGH association):
  * HLS challenge-response authentication: client.c completes AARQ + challenge response automatically in connect(),
    with password used as the challenge key, which must match the server's assoc_high.secret.
  * energy / ext_energy / param: readable and writable
  * voltage:                      read-only
  * config_reg (1.0.25.1.0.255): readable and writable — the only authentication level that can write this object
    (the server configured only Authentication.HIGH: {2: READ_WRITE})

Wiring (module A  <->  module B):
    B.UART_RX  <---- A.UART_TX
    B.UART_TX  ----> A.UART_RX
    B.GND      ----  A.GND      (a common ground is mandatory)

Key points:
  * client_address must equal the clientSAP of the association object for the corresponding authentication level (0x30).
  * server_address must equal server serial number % 10000 + 1000.
  * The baud rate must match the server (commSpeed).
"""

import dlms
import utime

# ============================ Configuration area ============================
UART_PORT = 2        # UART port used by module B
BAUD      = 9600     # Baud rate; must match the server

# Server-side serial number — must match SERIAL_NUM in the server script!
SERVER_SERIAL = 12345

CLIENT_ADDR = 0x30   # clientSAP of the HIGH authentication association object (SAP_HIGH in dlms_server.py)
# Server address = serial number % 10000 + 1000
SERVER_ADDR = SERVER_SERIAL % 10000 + 1000   # = 3345
AUTH        = dlms.Authentication.HIGH       # HIGH authentication (HLS challenge-response)
PASSWORD    = "Quectel"                      # Must match the server's assoc_high.secret

# Logical names of the demo objects (all are real objects on the server)
LN_ENERGY = "1.0.1.8.0.255"    # Energy register (Register, writable)
LN_VOLT   = "1.0.32.7.0.255"   # Voltage register (Register, read-only)
LN_EXT    = "1.0.1.8.1.255"    # Extended energy register (ExtendedRegister, writable)
LN_PARAM  = "0.0.1.1.0.255"    # Parameter Data (writable)
LN_CONFIG = "1.0.25.1.0.255"   # High-privilege register (Register, writable only by HIGH authentication)
LN_PUBLIC = "1.0.10.1.0.255"   # Public read-only register (readable by NONE+)
LN_LOWREAD = "1.0.11.1.0.255"  # LOW+ readable register (not readable under NONE)
LN_HIGHREAD = "1.0.12.1.0.255" # Register readable only with HIGH (not readable under NONE/LOW)
# ================================================================

# ------------------ HDLC link-layer configuration (must match the server) ------------------
hdlc = dlms.IecHdlcSetup(
    "0.0.22.0.0.255",
    commSpeed=BAUD,
    windowSizeRx=1,
    windowSizeTx=1,
    maxInfoLenTx=128,
    maxInfoLenRx=128,
    timeout=120,
    deviceAddr=0x10,
)

serial_conn = dlms.SerialConnection(
    uart_port=UART_PORT,
    hdlc_setup=hdlc,
    flowcontrol=0,
    interface_type=dlms.InterfaceType.HDLC,  # Must be HDLC
    use_logical_name=True,
)

client = dlms.Client(
    client_address=CLIENT_ADDR,
    server_address=SERVER_ADDR,
    authentication=AUTH,
    password=PASSWORD,       # HIGH authentication challenge key
    use_logical_name=True,
)


def read_attr(ln, attr):
    """Read a single attribute; returns None and prints the error on failure."""
    try:
        val = client.read(ln, attr)
        print("[Read ] {} attr{} = {}".format(ln, attr, val))
        return val
    except Exception as e:
        print("[Read ] {} attr{} FAILED: {}".format(ln, attr, e))
        return None


def write_attr(ln, attr, value):
    """Write a single attribute; returns whether it succeeded."""
    try:
        client.write(ln, attr, value)
        print("[Write] {} attr{} = {} OK".format(ln, attr, value))
        return True
    except Exception as e:
        print("[Write] {} attr{} = {} FAILED: {}".format(ln, attr, value, e))
        return False


def run_once():
    """One test round: read all objects -> write -> read back to verify."""
    print("-" * 50)

    # 1) Read
    volt = read_attr(LN_VOLT, 2)          # Voltage register value (read-only)
    read_attr(LN_ENERGY, 2)               # Energy register value
    read_attr(LN_EXT, 2)                  # Extended energy register value
    read_attr(LN_PARAM, 2)                # Parameter

    # 2) Write the energy register (attribute 2 value) — writable under HIGH
    new_energy = (volt or 0) + 1000
    write_attr(LN_ENERGY, 2, new_energy)

    # 3) Write the extended energy register + parameter object — writable under HIGH
    write_attr(LN_EXT, 2, 888)
    write_attr(LN_PARAM, 2, 100)

    # 4) High-privilege register: readable and writable under a HIGH connection (the only writable authentication level)
    read_attr(LN_CONFIG, 2)
    write_attr(LN_CONFIG, 2, 9999)

    # 5) Read permission level verification (HIGH connection)
    read_attr(LN_PUBLIC, 2)     # Expect: OK (readable by NONE)
    read_attr(LN_LOWREAD, 2)    # Expect: OK (readable by LOW+)
    read_attr(LN_HIGHREAD, 2)   # Expect: OK (readable only by HIGH)

    # 6) Read-back verification (focus on confirming that config_reg was written successfully)
    read_attr(LN_ENERGY, 2)
    read_attr(LN_EXT, 2)
    read_attr(LN_PARAM, 2)
    read_attr(LN_CONFIG, 2)


def main():
    print("[Client] Connecting to server via UART{} @ {} baud (HIGH auth)...".format(UART_PORT, BAUD))
    print("[Client] client_addr=0x{:02X}, server_addr={}, password={}".format(
        CLIENT_ADDR, SERVER_ADDR, PASSWORD))

    while True:
        try:
            client.connect(serial_conn)     # Blocks until association (AARQ/AARE + HLS) completes
            print("[Client] connected & associated! (HIGH auth)")
            run_once()
            break
        except Exception as e:
            print("[Client] connect/run failed: {}".format(e))
            utime.sleep(3)

    try:
        while True:
            utime.sleep(10)
            read_attr(LN_VOLT, 2)          # Periodically read the voltage sampled by the server
            read_attr(LN_ENERGY, 2)
    except KeyboardInterrupt:
        pass
    finally:
        try:
            client.disconnect()
            print("[Client] disconnected")
        except Exception:
            pass


main()


```

**Constructor parameters**

| Parameter | Type | Default | Description |
|------|------|--------|------|
| `uart_port` | `int` | Required | UART port number |
| `hdlc_setup` | `IecHdlcSetup` | Required | HDLC parameter block |
| `flowcontrol` | `int` | `0` | Flow control: `0`=none, `1`=RTS/CTS |
| `use_logical_name` | `bool` | `True` | LN association; `False` for SN association |

---

### OpticalConnection (not developed yet)

Optical port connection. Implements the IEC 62056-21 Mode E negotiation protocol.

**Negotiation flow:**
1. The server waits at 300 bps (7E1) for the client sign-on sequence `/?...\r\n`
2. The server replies at 300 bps with the identification string `/<FLAG><BAUD><MODE>\r\n`
3. It waits for the client ACK byte (`0x06`) confirming the baud rate
4. Both sides switch to the negotiated baud rate (8N1) and continue HDLC frame communication

The following two support objects are required:

**LocalPortSetup**

Interface class 19 (OBIS `0.0.20.0.0.255`), configuring optical port parameters.

| Attribute | Type | Description |
|------|------|------|
| `default_mode` | `int` | Optical port protocol mode (`0`=Mode E) |
| `default_baud` | `int` | Initial baud rate (must be `300` for Mode E) |
| `proposed_baud` | `int` | Target baud rate after negotiation (usually `9600` or `19200`) |
| `response_time` | `int` | Wait time between sign-on and response (milliseconds, default `1000`) |
| `device_address` | `bytes` / `None` | Device identification (up to 6 bytes) |
| `password_1` | `bytes` / `None` | Optical port password for level P1 (read-only) |
| `password_2` | `bytes` / `None` | Optical port password for level P2 (read-write) |
| `password_5` | `bytes` / `None` | Optical port password for level P5 (full access) |

```python
import dlms

local_port = dlms.LocalPortSetup(
    "0.0.20.0.0.255",
    default_mode=0,
    default_baud=300,
    proposed_baud=9600,
    response_time=200,
    device_address=b"MTR001",
    password_1=b"00000000",
    password_2=b"11111111",
    password_5=b"AAAAAAAA",
)

hdlc = dlms.IecHdlcSetup("0.0.22.0.0.255", commSpeed=9600, deviceAddr=0x10)

conn = dlms.OpticalConnection(
    uart_port=1,
    local_port_setup=local_port,
    hdlc_setup=hdlc,
)
server.add_connection(conn)
```

**Constructor signature**

```python
OpticalConnection(uart_port, local_port_setup, hdlc_setup, *, use_logical_name=True)
```

---

### MobileConnection

Cellular network connection. It runs a C-managed UDP socket in a background thread. Two modes are supported:

| Mode | Condition | Description |
|------|------|------|
| **Direct mode** | `relay_tcp_setup` not provided | Listens on the UDP port defined by `tcp_udp_setup` and communicates directly with clients that know the device's public IP |
| **Relay mode** | `relay_tcp_setup` provided | Registers with a UDP relay server; the relay routes by HDLC address; supports active push through `connection.send(data)` |

**Required support objects**

| Object | Purpose |
|------|------|
| `TcpUdpSetup` | Local UDP port (default `4059`); can be associated with `IPv4Setup` to report the IP |
| `GprsSetup` | APN configuration |
| `GsmDiagnostic` | Cellular signal quality attribute |
| `recv_buffer` | Pre-allocated `bytearray` (recommended `4096` bytes) |
| `relay_tcp_setup` (optional) | Second `TcpUdpSetup` for relay mode |


**Constructor signature**

```python
MobileConnection(tcp_udp_setup, gprs_setup, gsm_diag, recv_buffer,
                 relay_tcp_setup=None, *, use_logical_name=True)
```
Server
```python
# -*- coding: utf-8 -*-
"""
DLMS MobileConnection server-side demo — unified NONE / LOW / HIGH authentication
==================================================================
Transport: MobileConnection (UDP + HDLC framing, IEC 62056-46), direct mode (no relay).

Matching clients:
  client_address=0x10  NONE authentication
  client_address=2     LOW  authentication
  client_address=5     HIGH authentication

Address conventions:
  HDLC server address = dlms.hdlc_server_address(SERIAL)
  Client addresses: NONE=0x10 / LOW=2 / HIGH=5 (= clientSAP of each association object)

Notes:
  - The IPv6 address changes after dial-up; the script obtains it from dataCall at startup, so no manual entry is needed.
  - Make sure the module is online (call dataCall.activate(1) first if necessary).
"""

import dlms
from dlms import Conformance
import utime

# ============================ Configuration area ============================
USE_IPV6   = True            # True=IPv6; False=IPv4 (same as the client)
SERIAL     = 12345           # Meter serial number -> HDLC server address
FLAG_ID    = "QCT"           # Vendor code (3 characters)
APN        = "vipmobile"     # Operator APN
PIN_CODE   = 0               # SIM PIN (0 = none)
LOCAL_PORT = 4059            # Local UDP listening port (direct mode)

SERVER_IP   = "10.152.151.79"          # IPv4 mode: local IPv4
SERVER_IPV6 = "240E:453:DD7D:2479::1"  # IPv6 mode: fallback value; actually obtained from dataCall automatically

# Client address for each of the three authentication levels (same as CLIENT_ADDRESS on the client)
CLIENT_ADDR_NONE = 0x10     # NONE authentication association object
CLIENT_ADDR_LOW  = 2        # LOW  authentication association object
CLIENT_ADDR_HIGH = 5        # HIGH authentication association object
PASSWORD = "12345678"       # LOW/HIGH authentication password (= each assoc.secret)
# ================================================================


def get_local_ipv6():
    """Obtain the local IPv6 automatically (it changes after dial-up)."""
    try:
        import dataCall
        info = dataCall.getInfo(1, 1)  # (profile, ip_version, [state, recon, ip, dns1, dns2])
        if info[2][0] == 1 and info[2][2]:
            return info[2][2].upper()
    except Exception as e:
        print("[Net] Failed to obtain IPv6: {}".format(e))
    return None


# ============================ COSEM business objects ============================
energy = dlms.Register(
    "1.0.1.8.0.255", default_value=12345, scaler=1,
    access={dlms.Authentication.NONE: {2: dlms.AccessMode.READ_WRITE, 3: dlms.AccessMode.READ}},
)

voltage = dlms.Register(
    "1.0.32.7.0.255", default_value=230, scaler=1,
    access={dlms.Authentication.NONE: {2: dlms.AccessMode.READ, 3: dlms.AccessMode.READ}},
)

config_reg = dlms.Register(
    "1.0.25.1.0.255", default_value=0, scaler=0,
    access={dlms.Authentication.HIGH: {2: dlms.AccessMode.READ_WRITE, 3: dlms.AccessMode.READ}},
)

public_read_reg = dlms.Register(
    "1.0.10.1.0.255", default_value=100, scaler=0,
    access={dlms.Authentication.NONE: {2: dlms.AccessMode.READ}},
)

low_read_reg = dlms.Register(
    "1.0.11.1.0.255", default_value=200, scaler=0,
    access={
        dlms.Authentication.NONE: {2: dlms.AccessMode.NONE},
        dlms.Authentication.LOW:  {2: dlms.AccessMode.READ},
        dlms.Authentication.HIGH: {2: dlms.AccessMode.READ},
    },
)

high_read_reg = dlms.Register(
    "1.0.12.1.0.255", default_value=300, scaler=0,
    access={
        dlms.Authentication.NONE: {2: dlms.AccessMode.NONE},
        dlms.Authentication.LOW:  {2: dlms.AccessMode.NONE},
        dlms.Authentication.HIGH: {2: dlms.AccessMode.READ},
    },
)

param = dlms.Data(
    "0.0.1.1.0.255",
    access={dlms.Authentication.NONE: {2: dlms.AccessMode.READ_WRITE}},
)
param.value = 42

ldn = dlms.Data(
    "0.0.42.0.0.255",
    access={dlms.Authentication.NONE: {2: dlms.AccessMode.READ}},
)
ldn.value = b"SN12345"

# Type-level fallback: NONE is read-only by default when no explicit permission is granted
dlms.set_default_access(dlms.Register, {dlms.Authentication.NONE: {2: dlms.AccessMode.READ, 3: dlms.AccessMode.READ}})
dlms.set_default_access(dlms.Data, {dlms.Authentication.NONE: {2: dlms.AccessMode.READ}})

business = [energy, voltage, config_reg, public_read_reg, low_read_reg, high_read_reg, param, ldn]


def build_network(local_ip):
    """Create the network objects: GprsSetup / IP / TcpUdpSetup / GsmDiagnostic."""
    gprs = dlms.GprsSetup("0.1.25.0.0.255", apn=APN, pin_code=PIN_CODE)
    if USE_IPV6:
        ip_setup = dlms.IPv6Setup(
            "0.0.25.7.0.255",
            datalink_reference=gprs,
            address_config_mode=2,              # MANUAL
            unicast_ip_address=[local_ip],      # Local IPv6
            primary_dns_address="2001:4860:4860::8888",
            secondary_dns_address="2001:4860:4860::8844",
        )
    else:
        ip_setup = dlms.IPv4Setup(
            "0.0.25.1.0.255",
            datalink_reference=gprs,
            ip_address=local_ip,
            subnet_mask="255.255.255.0",
            gateway_ip_address="0.0.0.0",
            use_dhcp=False,
        )
    tcp_udp = dlms.TcpUdpSetup(
        "0.0.25.2.0.255",
        port=LOCAL_PORT,
        ip_reference=ip_setup,
        max_segment_size=1460,
        max_simultaneous_connections=1,
        inactivity_timeout=120,
    )
    gsm_diag = dlms.GsmDiagnostic("0.0.25.6.0.255")
    return gprs, ip_setup, tcp_udp, gsm_diag


def build_assocs(objects):
    """Create association objects for the 3 authentication levels."""
    FULL_CONF = (
        Conformance.BLOCK_TRANSFER_WITH_ACTION | Conformance.BLOCK_TRANSFER_WITH_SET_OR_WRITE |
        Conformance.BLOCK_TRANSFER_WITH_GET_OR_READ | Conformance.SET |
        Conformance.SELECTIVE_ACCESS | Conformance.ACTION |
        Conformance.MULTIPLE_REFERENCES | Conformance.GET
    )

    assoc_none = dlms.AssociationLogicalName("0.0.40.0.1.255")
    assoc_none.auth_mechanism = "None"
    assoc_none.clientSAP = CLIENT_ADDR_NONE
    assoc_none.objects = list(objects)
    assoc_none.context = dlms.DLMSContext(maxSendPduSize=128, maxReceivePduSize=128, conformance=FULL_CONF)

    assoc_low = dlms.AssociationLogicalName("0.0.40.0.2.255")
    assoc_low.auth_mechanism = "Low"
    assoc_low.secret = b"12345678"
    assoc_low.clientSAP = CLIENT_ADDR_LOW
    assoc_low.objects = list(objects)
    assoc_low.context = dlms.DLMSContext(maxSendPduSize=128, maxReceivePduSize=128, conformance=FULL_CONF)

    assoc_high = dlms.AssociationLogicalName("0.0.40.0.3.255")
    assoc_high.auth_mechanism = "High"
    assoc_high.secret = b"12345678"
    assoc_high.clientSAP = CLIENT_ADDR_HIGH
    assoc_high.objects = list(objects)
    assoc_high.context = dlms.DLMSContext(maxSendPduSize=128, maxReceivePduSize=128, conformance=FULL_CONF)

    return assoc_none, assoc_low, assoc_high


def main():
    # 1. Determine the local IP (IPv6 obtained automatically; it changes after dial-up)
    local_ip = SERVER_IPV6 if USE_IPV6 else SERVER_IP
    if USE_IPV6:
        auto = get_local_ipv6()
        if auto:
            local_ip = auto

    print("=" * 60)
    print("[Server] MobileConnection (NONE/LOW/HIGH) {}".format("IPv6" if USE_IPV6 else "IPv4"))
    print("[Server] Local {} = {}".format("IPv6" if USE_IPV6 else "IP", local_ip))
    print("[Server] Port = {}  Server address = {} (0x{:02X})".format(LOCAL_PORT, dlms.hdlc_server_address(SERIAL), dlms.hdlc_server_address(SERIAL)))
    print("=" * 60)

    # 2. Network objects + business objects
    gprs, ip_setup, tcp_udp, gsm_diag = build_network(local_ip)
    objs = list(business)

    # 3. Server + registered objects
    server = dlms.Server(serial_number=SERIAL, flag_id=FLAG_ID)
    for obj in objs + [gprs, ip_setup, tcp_udp, gsm_diag]:
        server.add_object(obj)
    for assoc in build_assocs(objs):
        server.add_object(assoc)

    # 4. MobileConnection (direct mode, UDP + HDLC)
    mobile = dlms.MobileConnection(
        tcp_udp_setup=tcp_udp,
        gprs_setup=gprs,
        gsm_diag=gsm_diag,
        recv_buffer=bytearray(4096),
        relay_tcp_setup=None,
    )
    mobile.on_connected = lambda: print("[Server] UDP channel established")
    mobile.on_disconnected = lambda: print("[Server] UDP channel disconnected")
    server.add_connection(mobile)

    # 5. Start
    server.run()
    print("[Server] Started, waiting for clients to connect...")
    if USE_IPV6:
        print("[Server] Client configuration: SERVER_IPV6={}  PORT={}  SERIAL={}".format(local_ip, LOCAL_PORT, SERIAL))
    else:
        print("[Server] Client configuration: SERVER_IP={}  PORT={}  SERIAL={}".format(local_ip, LOCAL_PORT, SERIAL))

    try:
        while True:
            utime.sleep(1)
    except KeyboardInterrupt:
        server.stop()
        print("[Server] Stopped")


if __name__ == "__main__":
    main()

```
Client (NONE)
```python
# -*- coding: utf-8 -*-
"""
DLMS MobileConnection client demo — NONE authentication
==================================================================
Transport: MobileConnection (UDP + HDLC framing), direct mode.

Matching server:
  client address = 0x10 -> server NONE association object (clientSAP=0x10)

Expected (NONE authentication):
  Readable/writable: energy(1.0.1.8.0.255), voltage, param
  Not readable: low_read(1.0.11.1.0.255), high_read(1.0.12.1.0.255)
  Not writable: config_reg(1.0.25.1.0.255, HIGH only)
"""

import dlms
import utime

# ============================ Configuration area ============================
USE_IPV6       = True            # Same as the server
SERVER_SERIAL  = 12345           # Server serial number
SERVER_IP      = "10.152.151.79"          # IPv4: server IPv4
SERVER_IPV6    = "240E:453:DD7D:2479::1"  # IPv6: server IPv6 (copy from the server output)
SERVER_PORT    = 4059
APN            = "vipmobile"

CLIENT_ADDRESS = 0x10                       # NONE
AUTHENTICATION = dlms.Authentication.NONE
PASSWORD       = None
# ================================================================


def build_mobile():
    """Create the client MobileConnection (target = server)."""
    gprs = dlms.GprsSetup("0.1.25.0.0.255", apn=APN, pin_code=0)
    if USE_IPV6:
        target_ip = dlms.IPv6Setup(
            "0.0.25.7.0.255",
            datalink_reference=gprs,
            address_config_mode=2,
            unicast_ip_address=[SERVER_IPV6],   # Server IPv6
        )
    else:
        target_ip = dlms.IPv4Setup(
            "0.0.25.1.0.255",
            datalink_reference=gprs,
            ip_address=SERVER_IP,
            use_dhcp=False,
        )
    tcp_udp = dlms.TcpUdpSetup("0.0.25.2.0.255", port=SERVER_PORT, ip_reference=target_ip)
    gsm_diag = dlms.GsmDiagnostic("0.0.25.6.0.255")
    return dlms.MobileConnection(
        tcp_udp_setup=tcp_udp,
        gprs_setup=gprs,
        gsm_diag=gsm_diag,
        recv_buffer=bytearray(4096),
        relay_tcp_setup=None,
    )


def read_attr(client, obj, attr, name):
    try:
        client.read(obj, attr)
        print("[OK  ] {} attr{} = {}".format(name, attr, getattr(obj, "value", None)))
    except Exception as e:
        print("[FAIL] {} attr{} : {}".format(name, attr, e))


def main():
    target = SERVER_IPV6 if USE_IPV6 else SERVER_IP
    print("=" * 60)
    print("[Client] MobileConnection NONE auth ({})".format("IPv6" if USE_IPV6 else "IPv4"))
    print("[Client] Target = {}:{}".format(target, SERVER_PORT))
    print("=" * 60)

    mobile = build_mobile()
    client = dlms.Client(
        client_address=CLIENT_ADDRESS,
        server_address=dlms.hdlc_server_address(SERVER_SERIAL),
        authentication=AUTHENTICATION,
        password=PASSWORD,
    )

    # Connect (the first reply may fail on a cold server start; retry a few times as a fallback)
    ok = False
    for attempt in range(1, 4):
        try:
            client.connect(mobile)
            print("[Client] Connected and DLMS association completed")
            ok = True
            break
        except Exception as e:
            print("[Client] Connection attempt {} failed: {}".format(attempt, e))
            utime.sleep(attempt * 2)
    if not ok:
        return -1

    # NONE level verification
    energy = dlms.Register("1.0.1.8.0.255", 0)
    voltage = dlms.Register("1.0.32.7.0.255", 0)
    low_read = dlms.Register("1.0.11.1.0.255", 0)
    high_read = dlms.Register("1.0.12.1.0.255", 0)
    config_reg = dlms.Register("1.0.25.1.0.255", 0)

    read_attr(client, energy, 2, "energy")
    read_attr(client, voltage, 2, "voltage")
    read_attr(client, low_read, 2, "low_read")     # Expect FAIL (no permission for NONE)
    read_attr(client, high_read, 2, "high_read")   # Expect FAIL
    try:
        config_reg.value = 999
        client.write(config_reg, 2)                # Expect FAIL (HIGH only)
        print("[OK  ] config_reg write succeeded (unexpected)")
    except Exception as e:
        print("[FAIL] config_reg write: {}".format(e))

    try:
        client.disconnect()
    except Exception:
        pass
    return 0


if __name__ == "__main__":
    main()

```
Client (LOW)
```python
# -*- coding: utf-8 -*-
"""
DLMS MobileConnection client demo — LOW authentication
==================================================================
Transport: MobileConnection (UDP + HDLC framing), direct mode.

Matching server:
  client address = 2 -> server LOW association object (clientSAP=2), password = "12345678"

Expected (LOW authentication):
  Readable/writable: energy(1.0.1.8.0.255), voltage, param
  Readable   : low_read(1.0.11.1.0.255)
  Not readable: high_read(1.0.12.1.0.255, HIGH only)
  Not writable: config_reg(1.0.25.1.0.255, HIGH only)
"""

import dlms
import utime

# ============================ Configuration area ============================
USE_IPV6       = True            # Same as the server
SERVER_SERIAL  = 12345           # Server serial number
SERVER_IP      = "10.152.151.79"          # IPv4: server IPv4
SERVER_IPV6    = "240E:453:DD7D:2479::1"  # IPv6: server IPv6 (copy from the server output)
SERVER_PORT    = 4059
APN            = "vipmobile"

CLIENT_ADDRESS = 2                          # LOW
AUTHENTICATION = dlms.Authentication.LOW
PASSWORD       = "12345678"
# ================================================================


def build_mobile():
    """Create the client MobileConnection (target = server)."""
    gprs = dlms.GprsSetup("0.1.25.0.0.255", apn=APN, pin_code=0)
    if USE_IPV6:
        target_ip = dlms.IPv6Setup(
            "0.0.25.7.0.255",
            datalink_reference=gprs,
            address_config_mode=2,
            unicast_ip_address=[SERVER_IPV6],   # Server IPv6
        )
    else:
        target_ip = dlms.IPv4Setup(
            "0.0.25.1.0.255",
            datalink_reference=gprs,
            ip_address=SERVER_IP,
            use_dhcp=False,
        )
    tcp_udp = dlms.TcpUdpSetup("0.0.25.2.0.255", port=SERVER_PORT, ip_reference=target_ip)
    gsm_diag = dlms.GsmDiagnostic("0.0.25.6.0.255")
    return dlms.MobileConnection(
        tcp_udp_setup=tcp_udp,
        gprs_setup=gprs,
        gsm_diag=gsm_diag,
        recv_buffer=bytearray(4096),
        relay_tcp_setup=None,
    )


def read_attr(client, obj, attr, name):
    try:
        client.read(obj, attr)
        print("[OK  ] {} attr{} = {}".format(name, attr, getattr(obj, "value", None)))
    except Exception as e:
        print("[FAIL] {} attr{} : {}".format(name, attr, e))


def main():
    target = SERVER_IPV6 if USE_IPV6 else SERVER_IP
    print("=" * 60)
    print("[Client] MobileConnection LOW auth ({})".format("IPv6" if USE_IPV6 else "IPv4"))
    print("[Client] Target = {}:{}".format(target, SERVER_PORT))
    print("=" * 60)

    mobile = build_mobile()
    client = dlms.Client(
        client_address=CLIENT_ADDRESS,
        server_address=dlms.hdlc_server_address(SERVER_SERIAL),
        authentication=AUTHENTICATION,
        password=PASSWORD,
    )

    # Connect (the first reply may fail on a cold server start; retry a few times as a fallback)
    ok = False
    for attempt in range(1, 4):
        try:
            client.connect(mobile)
            print("[Client] Connected and DLMS association completed")
            ok = True
            break
        except Exception as e:
            print("[Client] Connection attempt {} failed: {}".format(attempt, e))
            utime.sleep(attempt * 2)
    if not ok:
        return -1

    # LOW level verification
    energy = dlms.Register("1.0.1.8.0.255", 0)
    voltage = dlms.Register("1.0.32.7.0.255", 0)
    low_read = dlms.Register("1.0.11.1.0.255", 0)
    high_read = dlms.Register("1.0.12.1.0.255", 0)
    config_reg = dlms.Register("1.0.25.1.0.255", 0)

    read_attr(client, energy, 2, "energy")
    read_attr(client, voltage, 2, "voltage")
    read_attr(client, low_read, 2, "low_read")     # Expect OK (readable by LOW)
    read_attr(client, high_read, 2, "high_read")   # Expect FAIL (HIGH only)
    try:
        config_reg.value = 999
        client.write(config_reg, 2)                # Expect FAIL (HIGH only)
        print("[OK  ] config_reg write succeeded (unexpected)")
    except Exception as e:
        print("[FAIL] config_reg write: {}".format(e))

    try:
        client.disconnect()
    except Exception:
        pass
    return 0


if __name__ == "__main__":
    main()

```
Client (HIGH)
```python
# -*- coding: utf-8 -*-
"""
DLMS MobileConnection client demo — HIGH authentication
==================================================================
Transport: MobileConnection (UDP + HDLC framing), direct mode.

Matching server:
  client address = 5 -> server HIGH association object (clientSAP=5), password = "12345678"

Expected (HIGH authentication, highest privilege):
  Readable/writable: energy(1.0.1.8.0.255), voltage, param, config_reg(1.0.25.1.0.255)
  Readable        : low_read(1.0.11.1.0.255), high_read(1.0.12.1.0.255)
"""

import dlms
import utime

# ============================ Configuration area ============================
USE_IPV6       = True            # Same as the server
SERVER_SERIAL  = 12345           # Server serial number
SERVER_IP      = "10.152.151.79"          # IPv4: server IPv4
SERVER_IPV6    = "240E:453:DD7D:2479::1"  # IPv6: server IPv6 (copy from the server output)
SERVER_PORT    = 4059
APN            = "vipmobile"

CLIENT_ADDRESS = 5                          # HIGH
AUTHENTICATION = dlms.Authentication.HIGH
PASSWORD       = "12345678"
# ================================================================


def build_mobile():
    """Create the client MobileConnection (target = server)."""
    gprs = dlms.GprsSetup("0.1.25.0.0.255", apn=APN, pin_code=0)
    if USE_IPV6:
        target_ip = dlms.IPv6Setup(
            "0.0.25.7.0.255",
            datalink_reference=gprs,
            address_config_mode=2,
            unicast_ip_address=[SERVER_IPV6],   # Server IPv6
        )
    else:
        target_ip = dlms.IPv4Setup(
            "0.0.25.1.0.255",
            datalink_reference=gprs,
            ip_address=SERVER_IP,
            use_dhcp=False,
        )
    tcp_udp = dlms.TcpUdpSetup("0.0.25.2.0.255", port=SERVER_PORT, ip_reference=target_ip)
    gsm_diag = dlms.GsmDiagnostic("0.0.25.6.0.255")
    return dlms.MobileConnection(
        tcp_udp_setup=tcp_udp,
        gprs_setup=gprs,
        gsm_diag=gsm_diag,
        recv_buffer=bytearray(4096),
        relay_tcp_setup=None,
    )


def read_attr(client, obj, attr, name):
    try:
        client.read(obj, attr)
        print("[OK  ] {} attr{} = {}".format(name, attr, getattr(obj, "value", None)))
    except Exception as e:
        print("[FAIL] {} attr{} : {}".format(name, attr, e))


def main():
    target = SERVER_IPV6 if USE_IPV6 else SERVER_IP
    print("=" * 60)
    print("[Client] MobileConnection HIGH auth ({})".format("IPv6" if USE_IPV6 else "IPv4"))
    print("[Client] Target = {}:{}".format(target, SERVER_PORT))
    print("=" * 60)

    mobile = build_mobile()
    client = dlms.Client(
        client_address=CLIENT_ADDRESS,
        server_address=dlms.hdlc_server_address(SERVER_SERIAL),
        authentication=AUTHENTICATION,
        password=PASSWORD,
    )

    # Connect (the first reply may fail on a cold server start; retry a few times as a fallback)
    ok = False
    for attempt in range(1, 4):
        try:
            client.connect(mobile)
            print("[Client] Connected and DLMS association completed")
            ok = True
            break
        except Exception as e:
            print("[Client] Connection attempt {} failed: {}".format(attempt, e))
            utime.sleep(attempt * 2)
    if not ok:
        return -1

    # HIGH level verification (all should succeed)
    energy = dlms.Register("1.0.1.8.0.255", 0)
    voltage = dlms.Register("1.0.32.7.0.255", 0)
    low_read = dlms.Register("1.0.11.1.0.255", 0)
    high_read = dlms.Register("1.0.12.1.0.255", 0)
    config_reg = dlms.Register("1.0.25.1.0.255", 0)

    read_attr(client, energy, 2, "energy")
    read_attr(client, voltage, 2, "voltage")
    read_attr(client, low_read, 2, "low_read")     # Expect OK
    read_attr(client, high_read, 2, "high_read")   # Expect OK
    try:
        config_reg.value = 999
        client.write(config_reg, 2)                # Expect OK (HIGH can write)
        client.read(config_reg, 2)
        print("[OK  ] config_reg read-back after write = {}".format(config_reg.value))
    except Exception as e:
        print("[FAIL] config_reg write: {}".format(e))

    try:
        client.disconnect()
    except Exception:
        pass
    return 0


if __name__ == "__main__":
    main()

```
---

### GenericConnection

Generic connection. Suitable for custom transport scenarios (such as specially framed UART, SPI, MQTT and G3-PLC).

**Features:**
- Creates no C thread; the Python side drives the I/O loop
- The framing type is selected through `interface_type`
- Call `conn.process_msg(data)` to process received data; it returns the response bytes or `None`

**Framing types**

| Constant | Applicable scenario | Required parameters |
|------|----------|----------|
| `InterfaceType.HDLC` | Byte-stream transport: UART, SPI, RS485 | `hdlc_setup` |
| `InterfaceType.WRAPPER` | Packet transport: UDP, MQTT, G3-PLC | `tcp_udp_setup` |
| `InterfaceType.HDLC_WITH_MODE_E` | Manual Mode E on the optical port | `hdlc_setup` + `local_port_setup` |


**Constructor signature**

```python
GenericConnection(interface_type, frame_size=1024, pdu_size=512,
                  *, hdlc_setup=None, tcp_udp_setup=None,
                  local_port_setup=None, use_logical_name=True)
```

Because this mode allows a custom transport, only UART and TCP examples are provided below.

UART mode
Server
```python
# -*- coding: utf-8 -*-
"""
DLMS server-side script (concise version) - GenericConnection UART/HDLC, unified NONE/LOW/HIGH authentication
==================================================================
  * NONE (clientSAP=0x10) / LOW (clientSAP=2) / HIGH (clientSAP=5)
"""

import dlms
from dlms import Conformance
import utime
import _thread

try:
    from machine import UART  # QuecPython / MicroPython
except ImportError:
    UART = None  # UART transport cannot run on a PC

# ============================ Configuration area ============================
UART_PORT   = 2        # UART port used by module A
BAUD        = 19200    # Baud rate; must match the client (19200 for the Mk7 client)
FLAG_ID     = "GRX"    # Vendor code (3 characters)
SERIAL_NUM  = 12345    # Meter serial number (set by set_serial_number in Python mode)
PASSWORD    = "12345678"  # LOW/HIGH authentication password (aligned with Mk7 LLS -P 12345678)

# ---- HDLC addresses (consistent with the Mk7 client script)----
SERVER_ADDRESS   = 144      # Meter (server) HDLC address (logical=1, physical=16 -> 1*128+16)
HDLC_DEVICE_ADDR = 16       # Physical device address (0x10 in GXDLMSDirector)

# Client HDLC address for each of the three authentication levels (all different; corresponds to CLIENT_ADDRESS on the client)
CLIENT_ADDR_NONE = 0x10     # NONE authentication association object (0x10 by convention in dlms_client_none.py of this SDK)
CLIENT_ADDR_LOW  = 2        # LOW  authentication association object (aligned with Mk7 LLS: -c 2)
CLIENT_ADDR_HIGH = 5        # HIGH authentication association object (aligned with the -c 5 habit of Mk7 HLS)

LOG_SAMPLE = False          # Print periodic sample values when True (disabled by default to avoid flooding)
# ================================================================

# Python server mode (CONFIG_DLMS_BUILTIN_SERVER disabled): events.c takes effect.
dlms.set_serial_number(SERIAL_NUM)

# ============================ COSEM objects ============================
energy = dlms.Register(
    "1.0.1.8.0.255",
    default_value=12345,
    scaler=1,
    access={
        dlms.Authentication.NONE: {
            2: dlms.AccessMode.READ_WRITE,   # value: writable by clients
            3: dlms.AccessMode.READ,         # scaler/unit
        }
    }
)

voltage = dlms.Register(
    "1.0.32.7.0.255",
    default_value=230,
    scaler=1,
    access={
        dlms.Authentication.NONE: {
            2: dlms.AccessMode.READ,
            3: dlms.AccessMode.READ,
        }
    }
)

# High-privilege register: writable only by HIGH authentication
config_reg = dlms.Register(
    "1.0.25.1.0.255",          # Tariff/parameter configuration register (illustrative)
    default_value=0,
    scaler=0,
    access={
        dlms.Authentication.HIGH: {
            2: dlms.AccessMode.READ_WRITE,   # value: writable only by HIGH
            3: dlms.AccessMode.READ,
        }
    }
)

ext_energy = dlms.ExtendedRegister(
    "1.0.1.8.1.255",
    value=500,
    scaler=0,
    unit=dlms.Unit.ACTIVE_ENERGY,
    status=0,
    access={
        dlms.Authentication.NONE: {
            2: dlms.AccessMode.READ_WRITE,   # value: writable by clients
            3: dlms.AccessMode.READ,         # scaler/unit
            4: dlms.AccessMode.READ,         # status
            5: dlms.AccessMode.READ,         # capture_time
        }
    }
)
ext_energy.capture_time = (2026, 8, 20, 12, 0, 0)

param = dlms.Data(
    "0.0.1.1.0.255",
    access={dlms.Authentication.NONE: {2: dlms.AccessMode.READ_WRITE}}
)
param.value = 42

ldn = dlms.Data(
    "0.0.42.0.0.255",
    access={dlms.Authentication.NONE: {2: dlms.AccessMode.READ}}
)
ldn.value = b"SN12345"

public_read_reg = dlms.Register(
    "1.0.10.1.0.255",
    default_value=100,
    scaler=0,
    access={
        dlms.Authentication.NONE: {
            2: dlms.AccessMode.READ,
        }
    }
)

low_read_reg = dlms.Register(
    "1.0.11.1.0.255",
    default_value=200,
    scaler=0,
    access={
        dlms.Authentication.NONE: {
            2: dlms.AccessMode.NONE,   # NONE connection: not readable
        },
        dlms.Authentication.LOW: {
            2: dlms.AccessMode.READ,   # LOW connection: readable
        },
        dlms.Authentication.HIGH: {
            2: dlms.AccessMode.READ,   # HIGH connection: readable
        },
    }
)

high_read_reg = dlms.Register(
    "1.0.12.1.0.255",
    default_value=300,
    scaler=0,
    access={
        dlms.Authentication.NONE: {
            2: dlms.AccessMode.NONE,
        },
        dlms.Authentication.LOW: {
            2: dlms.AccessMode.NONE,
        },
        dlms.Authentication.HIGH: {
            2: dlms.AccessMode.READ,
        },
    }
)

# Type-level fallback access control (ensures write permissions always take effect)
dlms.set_default_access(
    dlms.Register,
    {
        dlms.Authentication.NONE: {
            2: dlms.AccessMode.READ_WRITE,
            3: dlms.AccessMode.READ,
        }
    }
)
dlms.set_default_access(
    dlms.Data,
    {
        dlms.Authentication.NONE: {
            2: dlms.AccessMode.READ_WRITE,
        }
    }
)

# ------------------ HDLC link-layer configuration ------------------
hdlc = dlms.IecHdlcSetup(
    "0.0.22.0.0.255",
    commSpeed=BAUD,
    windowSizeRx=1,
    windowSizeTx=1,
    maxInfoLenTx=128,
    maxInfoLenRx=128,
    timeout=120,
    deviceAddr=HDLC_DEVICE_ADDR,   # Physical device address 0x10, same as HDLC_DEVICE_ADDR on the client
)

all_objects = [
    energy, voltage, config_reg,
    public_read_reg, low_read_reg, high_read_reg,
    param, ldn, hdlc, ext_energy,
]

# Full conformance: GET/SET/ACTION + block transfer (the HLS challenge-response of HIGH authentication relies on ACTION)
FULL_CONF = (
    Conformance.BLOCK_TRANSFER_WITH_ACTION | Conformance.BLOCK_TRANSFER_WITH_SET_OR_WRITE |
    Conformance.BLOCK_TRANSFER_WITH_GET_OR_READ | Conformance.SET |
    Conformance.SELECTIVE_ACCESS | Conformance.ACTION |
    Conformance.MULTIPLE_REFERENCES | Conformance.GET
)

# ------------------ Association object 1: NONE authentication ------------------
assoc_none = dlms.AssociationLogicalName("0.0.40.0.1.255")
assoc_none.auth_mechanism = "None"
assoc_none.clientSAP = CLIENT_ADDR_NONE
assoc_none.objects = list(all_objects)
assoc_none.context = dlms.DLMSContext(
    maxSendPduSize=128,
    maxReceivePduSize=128,
    conformance=FULL_CONF,
)

# ------------------ Association object 2: LOW authentication ------------------
assoc_low = dlms.AssociationLogicalName("0.0.40.0.2.255")
assoc_low.auth_mechanism = "Low"
assoc_low.secret = b"12345678"        # Password; must match the LOW client password
assoc_low.clientSAP = CLIENT_ADDR_LOW
assoc_low.objects = list(all_objects)
assoc_low.context = dlms.DLMSContext(
    maxSendPduSize=128,
    maxReceivePduSize=128,
    conformance=FULL_CONF,
)

# ------------------ Association object 3: HIGH authentication ------------------
assoc_high = dlms.AssociationLogicalName("0.0.40.0.3.255")
assoc_high.auth_mechanism = "High"
assoc_high.secret = b"12345678"       # HLS challenge key; must match the HIGH client password
assoc_high.clientSAP = CLIENT_ADDR_HIGH
assoc_high.objects = list(all_objects)
assoc_high.context = dlms.DLMSContext(
    maxSendPduSize=128,
    maxReceivePduSize=128,
    conformance=FULL_CONF,
)

# ============================ Server ============================
server = dlms.Server(serial_number=SERIAL_NUM, flag_id=FLAG_ID)
for obj in all_objects + [assoc_none, assoc_low, assoc_high]:
    server.add_object(obj)

generic_conn = dlms.GenericConnection(
    interface_type=dlms.InterfaceType.HDLC,  # Must be HDLC (same as the client)
    frame_size=1024,
    pdu_size=512,
    hdlc_setup=hdlc,
    use_logical_name=True,
)

server.add_connection(generic_conn)
server.run()   # Sets up the active registry + injects objects; GenericConnection creates no C thread

print("[Server] DLMS server (NONE/LOW/HIGH) running via GenericConnection on UART{} @ {} baud".format(
    UART_PORT, BAUD))
print("[Server] Server addr={} (logical=1, physical={}), password={}".format(
    SERVER_ADDRESS, HDLC_DEVICE_ADDR, PASSWORD))


# ============================ Python UART transport thread ============================
def uart_loop(conn, uart_port, baud_rate):
    """Background thread: UART frame read -> process_msg -> write the response back."""
    try:
        if UART is None:
            print("[UART] machine.UART unavailable on PC")
            return
        uart = UART(uart_port, baud_rate, 8, 0, 1, 0)   # bits/parity/stop/flow
        conn.connect()    # process_msg depends on the connected state
        print("[UART] Listening for DLMS frames on UART{} @ {} baud...".format(uart_port, baud_rate))
        buf = bytearray(1024)
        while True:
            n = uart.readinto(buf)
            if n and n > 0:
                resp = conn.process_msg(buf[:n])
                if resp:
                    uart.write(resp)
            utime.sleep(0.01)
    except Exception as e:
        print("[UART] Fatal error: {}".format(e))
    finally:
        try:
            conn.disconnect()
        except Exception:
            pass
        print("[UART] Thread stopped")


_thread.start_new_thread(uart_loop, (generic_conn, UART_PORT, BAUD))

# ============================ Main loop ============================
# Simulate periodic meter sampling and update the register values (clients can read the changing voltage)
try:
    seq = 0
    while True:
        seq += 1
        v = 228 + (seq % 7)          # 230/229/... fluctuation, simulating real sampling
        voltage.value = v
        if LOG_SAMPLE:
            print("[Server] sample: voltage={} V, energy={}".format(v, energy.value))
        utime.sleep(5)
except KeyboardInterrupt:
    server.stop()
    print("[Server] stopped")

```

Client (NONE)
```python
# -*- coding: utf-8 -*-
"""
DLMS client script (concise version) - GenericConnection UART/HDLC, NONE authentication
==================================================================
  * client_address = 0x10 -> server NONE association object (clientSAP=0x10)
  * server_address = 144  -> server address (logical=1, physical=16)
  * Baud rate 19200, same as the server
"""

import utime

try:
    from machine import UART  # QuecPython / MicroPython
except ImportError:
    UART = None  # UART transport cannot run on a PC

import dlms

# ============================ Configuration area ============================
UART_ID     = UART.UART2 if UART else 2   # UART port used by module B
BAUDRATE    = 19200                       # Must match the server
DATABITS    = 8
PARITY      = 0
STOPBITS    = 1

CLIENT_ADDRESS = 0x10          # Corresponds to the clientSAP of the server's NONE association object
SERVER_ADDRESS = 144           # Meter (server) HDLC address (logical=1, physical=16)
HDLC_DEVICE_ADDR = 16          # Physical device address (0x10 in GXDLMSDirector)

USE_LOGICAL_NAME = True
AUTHENTICATION   = dlms.Authentication.NONE   # NONE authentication: no password
PASSWORD         = None
SECURITY         = 0x00
# ================================================================

# Demo objects (registered by the server dlms_server_generic_lite.py)
LN_ENERGY  = "1.0.1.8.0.255"     # Energy register (Register, writable at all levels)
LN_VOLT    = "1.0.32.7.0.255"    # Voltage register (Register, read-only)
LN_CONFIG  = "1.0.25.1.0.255"    # High-privilege register (Register, writable only by HIGH)
LN_PUBLIC  = "1.0.10.1.0.255"    # Public read-only register (readable by NONE+)
LN_LOWREAD = "1.0.11.1.0.255"    # LOW+ readable register (not readable under NONE)
LN_HIGHREAD = "1.0.12.1.0.255"   # Register readable only with HIGH (not readable under NONE)


class UartTransport:
    """Drive HDLC frames over a QuecPython UART (frame-level reception, no echo)."""

    def __init__(self, uart_id, baudrate, databits, parity, stopbits):
        self._uart_id = uart_id
        self._baudrate = baudrate
        if UART is not None:
            self._uart = UART(uart_id, baudrate, databits, parity, stopbits, 0)
            self._uart.set_callback(None)  # Avoid contention between the callback and read()
        else:
            self._uart = None

    def open(self):
        pass

    def close(self):
        pass

    def send(self, data):
        if self._uart is None:
            raise RuntimeError("UART not available")
        return self._uart.write(data)

    def receive(self, timeout_ms):
        """Read exactly one HDLC frame (0x7E ... 0x7E), collected fully using the frame-length field; returns None on timeout."""
        if self._uart is None:
            return None
        deadline = utime.ticks_ms() + timeout_ms
        buf = bytearray()

        # Phase 1: scan for the leading 0x7E flag (skipping garbage/echo bytes)
        while utime.ticks_ms() < deadline:
            if self._uart.any() > 0:
                b = self._uart.read(1)
                if b and b[0] == 0x7E:
                    buf.append(0x7E)
                    break
            else:
                utime.sleep_ms(5)
        if not buf:
            return None

        # Phase 2: read the 2-byte frame header (frame type + length)
        while len(buf) < 3 and utime.ticks_ms() < deadline:
            if self._uart.any() > 0:
                b = self._uart.read(1)
                if b:
                    buf.append(b[0])
            else:
                utime.sleep_ms(5)
        if len(buf) < 3:
            return None

        frame_len = ((buf[1] & 0x07) << 8) | buf[2]
        if frame_len < 4:
            return None

        # Phase 3: read the frame body
        need = frame_len - 1
        while len(buf) < 3 + need and utime.ticks_ms() < deadline:
            if self._uart.any() > 0:
                b = self._uart.read(1)
                if b:
                    buf.append(b[0])
            else:
                utime.sleep_ms(5)
        if len(buf) < 3 + need:
            return None
        return bytes(buf)


def build_hdlc_setup(baudrate=None):
    return dlms.IecHdlcSetup(
        "0.0.22.0.0.255",
        commSpeed=baudrate if baudrate else BAUDRATE,
        windowSizeRx=1,
        windowSizeTx=1,
        maxInfoLenTx=128,
        maxInfoLenRx=128,
        timeout=10,
        deviceAddr=HDLC_DEVICE_ADDR,
    )


def build_connection(transport, baudrate=None):
    conn = dlms.GenericConnection(
        interface_type=dlms.InterfaceType.HDLC,
        frame_size=1024,
        pdu_size=1024,
        hdlc_setup=build_hdlc_setup(baudrate),
        use_logical_name=USE_LOGICAL_NAME,
    )
    conn.on_send = lambda data: transport.send(data)
    conn.on_receive = lambda timeout_ms: transport.receive(timeout_ms)
    return conn


def build_client():
    return dlms.Client(
        client_address=CLIENT_ADDRESS,
        server_address=SERVER_ADDRESS,
        authentication=AUTHENTICATION,
        password=PASSWORD,
        security=SECURITY,
        use_logical_name=USE_LOGICAL_NAME,
    )


def read_attr(client, ln, attr):
    try:
        val = client.read(ln, attr)
        print("[Read ] {} attr{} = {}".format(ln, attr, val))
        return val
    except Exception as e:
        print("[Read ] {} attr{} FAILED: {}".format(ln, attr, e))
        return None


def write_attr(client, ln, attr, value):
    try:
        client.write(ln, attr, value)
        print("[Write] {} attr{} = {} OK".format(ln, attr, value))
        return True
    except Exception as e:
        print("[Write] {} attr{} = {} FAILED: {}".format(ln, attr, value, e))
        return False


def run_once(client):
    """One test round: read -> permission verification -> write."""
    # 1) Objects readable by NONE
    read_attr(client, LN_VOLT, 2)
    read_attr(client, LN_ENERGY, 2)
    read_attr(client, LN_PUBLIC, 2)

    # 2) Permission level verification: LOW+ / HIGH objects should be rejected
    read_attr(client, LN_LOWREAD, 2)   # Expect FAILED (READ_WRITE_DENIED)
    read_attr(client, LN_HIGHREAD, 2)  # Expect FAILED (READ_WRITE_DENIED)

    # 3) Write the energy register: writable under NONE
    write_attr(client, LN_ENERGY, 2, 2222)

    # 4) Write the high-privilege register: only HIGH can write, so it should be rejected under NONE
    write_attr(client, LN_CONFIG, 2, 9999)   # Expect FAILED (READ_WRITE_DENIED)


def main():
    print("[Client] UART{} @ {} baud, NONE auth, client=0x{:02X}, server={}".format(
        UART_ID, BAUDRATE, CLIENT_ADDRESS, SERVER_ADDRESS))

    transport = UartTransport(UART_ID, BAUDRATE, DATABITS, PARITY, STOPBITS)
    client = build_client()

    while True:
        try:
            conn = build_connection(transport, BAUDRATE)
            client.connect(conn)     # SNRM (HDLC) + AARQ (direct association for NONE)
            print("[Client] connected & associated! (NONE auth)")
            run_once(client)
            break
        except Exception as e:
            print("[Client] connect/run failed: {}".format(e))
            utime.sleep(3)

    try:
        while True:
            utime.sleep(10)
            read_attr(client, LN_VOLT, 2)     # Periodically read the voltage sampled by the server
            read_attr(client, LN_ENERGY, 2)
    except KeyboardInterrupt:
        pass
    finally:
        try:
            client.disconnect()
        except Exception:
            pass


if __name__ == "__main__":
    main()

```
Client (LOW)
```python
# -*- coding: utf-8 -*-
"""
DLMS client script (concise version) - GenericConnection UART/HDLC, LOW authentication
==================================================================
  * client_address = 2    -> server LOW association object (clientSAP=2, aligned with Mk7 LLS -c 2)
  * server_address = 144  -> server address (logical=1, physical=16)
  * Baud rate 19200; LOW authentication: password "12345678"
"""

import utime

try:
    from machine import UART  # QuecPython / MicroPython
except ImportError:
    UART = None  # UART transport cannot run on a PC

import dlms

# ============================ Configuration area ============================
UART_ID     = UART.UART2 if UART else 2   # UART port used by module B
BAUDRATE    = 19200                       # Must match the server
DATABITS    = 8
PARITY      = 0
STOPBITS    = 1

CLIENT_ADDRESS = 2               # Corresponds to the clientSAP of the server's LOW association object (Mk7 LLS -c 2)
SERVER_ADDRESS = 144             # Meter (server) HDLC address (logical=1, physical=16)
HDLC_DEVICE_ADDR = 16            # Physical device address (0x10 in GXDLMSDirector)

USE_LOGICAL_NAME = True
AUTHENTICATION   = dlms.Authentication.LOW    # LOW authentication: password method
PASSWORD         = "12345678"                 # Must match the server's assoc_low.secret
SECURITY         = 0x00
# ================================================================

# Demo objects (registered by the server dlms_server_generic_lite.py)
LN_ENERGY  = "1.0.1.8.0.255"     # Energy register (Register, writable at all levels)
LN_VOLT    = "1.0.32.7.0.255"    # Voltage register (Register, read-only)
LN_CONFIG  = "1.0.25.1.0.255"    # High-privilege register (Register, writable only by HIGH)
LN_PUBLIC  = "1.0.10.1.0.255"    # Public read-only register (readable by NONE+)
LN_LOWREAD = "1.0.11.1.0.255"    # LOW+ readable register (readable by LOW)
LN_HIGHREAD = "1.0.12.1.0.255"   # Register readable only with HIGH (not readable under LOW)


class UartTransport:
    """Drive HDLC frames over a QuecPython UART (frame-level reception, no echo)."""

    def __init__(self, uart_id, baudrate, databits, parity, stopbits):
        self._uart_id = uart_id
        self._baudrate = baudrate
        if UART is not None:
            self._uart = UART(uart_id, baudrate, databits, parity, stopbits, 0)
            self._uart.set_callback(None)  # Avoid contention between the callback and read()
        else:
            self._uart = None

    def open(self):
        pass

    def close(self):
        pass

    def send(self, data):
        if self._uart is None:
            raise RuntimeError("UART not available")
        return self._uart.write(data)

    def receive(self, timeout_ms):
        """Read exactly one HDLC frame (0x7E ... 0x7E), collected fully using the frame-length field; returns None on timeout."""
        if self._uart is None:
            return None
        deadline = utime.ticks_ms() + timeout_ms
        buf = bytearray()

        # Phase 1: scan for the leading 0x7E flag (skipping garbage/echo bytes)
        while utime.ticks_ms() < deadline:
            if self._uart.any() > 0:
                b = self._uart.read(1)
                if b and b[0] == 0x7E:
                    buf.append(0x7E)
                    break
            else:
                utime.sleep_ms(5)
        if not buf:
            return None

        # Phase 2: read the 2-byte frame header (frame type + length)
        while len(buf) < 3 and utime.ticks_ms() < deadline:
            if self._uart.any() > 0:
                b = self._uart.read(1)
                if b:
                    buf.append(b[0])
            else:
                utime.sleep_ms(5)
        if len(buf) < 3:
            return None

        frame_len = ((buf[1] & 0x07) << 8) | buf[2]
        if frame_len < 4:
            return None

        # Phase 3: read the frame body
        need = frame_len - 1
        while len(buf) < 3 + need and utime.ticks_ms() < deadline:
            if self._uart.any() > 0:
                b = self._uart.read(1)
                if b:
                    buf.append(b[0])
            else:
                utime.sleep_ms(5)
        if len(buf) < 3 + need:
            return None
        return bytes(buf)


def build_hdlc_setup(baudrate=None):
    return dlms.IecHdlcSetup(
        "0.0.22.0.0.255",
        commSpeed=baudrate if baudrate else BAUDRATE,
        windowSizeRx=1,
        windowSizeTx=1,
        maxInfoLenTx=128,
        maxInfoLenRx=128,
        timeout=10,
        deviceAddr=HDLC_DEVICE_ADDR,
    )


def build_connection(transport, baudrate=None):
    conn = dlms.GenericConnection(
        interface_type=dlms.InterfaceType.HDLC,
        frame_size=1024,
        pdu_size=1024,
        hdlc_setup=build_hdlc_setup(baudrate),
        use_logical_name=USE_LOGICAL_NAME,
    )
    conn.on_send = lambda data: transport.send(data)
    conn.on_receive = lambda timeout_ms: transport.receive(timeout_ms)
    return conn


def build_client():
    return dlms.Client(
        client_address=CLIENT_ADDRESS,
        server_address=SERVER_ADDRESS,
        authentication=AUTHENTICATION,
        password=PASSWORD,
        security=SECURITY,
        use_logical_name=USE_LOGICAL_NAME,
    )


def read_attr(client, ln, attr):
    try:
        val = client.read(ln, attr)
        print("[Read ] {} attr{} = {}".format(ln, attr, val))
        return val
    except Exception as e:
        print("[Read ] {} attr{} FAILED: {}".format(ln, attr, e))
        return None


def write_attr(client, ln, attr, value):
    try:
        client.write(ln, attr, value)
        print("[Write] {} attr{} = {} OK".format(ln, attr, value))
        return True
    except Exception as e:
        print("[Write] {} attr{} = {} FAILED: {}".format(ln, attr, value, e))
        return False


def run_once(client):
    """One test round: read -> permission verification -> write."""
    # 1) Objects readable by LOW
    read_attr(client, LN_VOLT, 2)
    read_attr(client, LN_ENERGY, 2)
    read_attr(client, LN_PUBLIC, 2)
    read_attr(client, LN_LOWREAD, 2)   # Readable by LOW

    # 2) Permission level verification: the HIGH object should be rejected
    read_attr(client, LN_HIGHREAD, 2)  # Expect FAILED (READ_WRITE_DENIED)

    # 3) Write the energy register: writable under LOW
    write_attr(client, LN_ENERGY, 2, 3333)

    # 4) Write the high-privilege register: only HIGH can write, so it should be rejected under LOW
    write_attr(client, LN_CONFIG, 2, 9999)   # Expect FAILED (READ_WRITE_DENIED)


def main():
    print("[Client] UART{} @ {} baud, LOW auth, client={}, server={}, pwd='{}'".format(
        UART_ID, BAUDRATE, CLIENT_ADDRESS, SERVER_ADDRESS, PASSWORD))

    transport = UartTransport(UART_ID, BAUDRATE, DATABITS, PARITY, STOPBITS)
    client = build_client()

    while True:
        try:
            conn = build_connection(transport, BAUDRATE)
            client.connect(conn)     # SNRM (HDLC) + AARQ (LOW: password sent with AARQ)
            print("[Client] connected & associated! (LOW auth)")
            run_once(client)
            break
        except Exception as e:
            print("[Client] connect/run failed: {}".format(e))
            utime.sleep(3)

    try:
        while True:
            utime.sleep(10)
            read_attr(client, LN_VOLT, 2)     # Periodically read the voltage sampled by the server
            read_attr(client, LN_ENERGY, 2)
    except KeyboardInterrupt:
        pass
    finally:
        try:
            client.disconnect()
        except Exception:
            pass


if __name__ == "__main__":
    main()

```
Client (HIGH)
```python
# -*- coding: utf-8 -*-
"""
DLMS client script (concise version) - GenericConnection UART/HDLC, HIGH authentication
==================================================================
  * client_address = 5    -> server HIGH association object (clientSAP=5, aligned with Mk7 HLS -c 5)
  * server_address = 144  -> server address (logical=1, physical=16)
  * Baud rate 19200; HIGH authentication: HLS challenge-response, password "12345678"
"""

import utime

try:
    from machine import UART  # QuecPython / MicroPython
except ImportError:
    UART = None  # UART transport cannot run on a PC

import dlms

# ============================ Configuration area ============================
UART_ID     = UART.UART2 if UART else 2   # UART port used by module B
BAUDRATE    = 19200                       # Must match the server
DATABITS    = 8
PARITY      = 0
STOPBITS    = 1

CLIENT_ADDRESS = 5               # Corresponds to the clientSAP of the server's HIGH association object (Mk7 HLS -c 5)
SERVER_ADDRESS = 144             # Meter (server) HDLC address (logical=1, physical=16)
HDLC_DEVICE_ADDR = 16            # Physical device address (0x10 in GXDLMSDirector)

USE_LOGICAL_NAME = True
AUTHENTICATION   = dlms.Authentication.HIGH   # HIGH authentication: HLS challenge-response
PASSWORD         = "12345678"                 # Challenge key; must match the server's assoc_high.secret
SECURITY         = 0x00
# ================================================================

# Demo objects (registered by the server dlms_server_generic_lite.py)
LN_ENERGY  = "1.0.1.8.0.255"     # Energy register (Register, writable at all levels)
LN_VOLT    = "1.0.32.7.0.255"    # Voltage register (Register, read-only)
LN_CONFIG  = "1.0.25.1.0.255"    # High-privilege register (Register, writable only by HIGH)
LN_PUBLIC  = "1.0.10.1.0.255"    # Public read-only register (readable by NONE+)
LN_LOWREAD = "1.0.11.1.0.255"    # LOW+ readable register (readable by HIGH)
LN_HIGHREAD = "1.0.12.1.0.255"   # Register readable only with HIGH (readable by HIGH)


class UartTransport:
    """Drive HDLC frames over a QuecPython UART (frame-level reception, no echo)."""

    def __init__(self, uart_id, baudrate, databits, parity, stopbits):
        self._uart_id = uart_id
        self._baudrate = baudrate
        if UART is not None:
            self._uart = UART(uart_id, baudrate, databits, parity, stopbits, 0)
            self._uart.set_callback(None)  # Avoid contention between the callback and read()
        else:
            self._uart = None

    def open(self):
        pass

    def close(self):
        pass

    def send(self, data):
        if self._uart is None:
            raise RuntimeError("UART not available")
        return self._uart.write(data)

    def receive(self, timeout_ms):
        """Read exactly one HDLC frame (0x7E ... 0x7E), collected fully using the frame-length field; returns None on timeout."""
        if self._uart is None:
            return None
        deadline = utime.ticks_ms() + timeout_ms
        buf = bytearray()

        # Phase 1: scan for the leading 0x7E flag (skipping garbage/echo bytes)
        while utime.ticks_ms() < deadline:
            if self._uart.any() > 0:
                b = self._uart.read(1)
                if b and b[0] == 0x7E:
                    buf.append(0x7E)
                    break
            else:
                utime.sleep_ms(5)
        if not buf:
            return None

        # Phase 2: read the 2-byte frame header (frame type + length)
        while len(buf) < 3 and utime.ticks_ms() < deadline:
            if self._uart.any() > 0:
                b = self._uart.read(1)
                if b:
                    buf.append(b[0])
            else:
                utime.sleep_ms(5)
        if len(buf) < 3:
            return None

        frame_len = ((buf[1] & 0x07) << 8) | buf[2]
        if frame_len < 4:
            return None

        # Phase 3: read the frame body
        need = frame_len - 1
        while len(buf) < 3 + need and utime.ticks_ms() < deadline:
            if self._uart.any() > 0:
                b = self._uart.read(1)
                if b:
                    buf.append(b[0])
            else:
                utime.sleep_ms(5)
        if len(buf) < 3 + need:
            return None
        return bytes(buf)


def build_hdlc_setup(baudrate=None):
    return dlms.IecHdlcSetup(
        "0.0.22.0.0.255",
        commSpeed=baudrate if baudrate else BAUDRATE,
        windowSizeRx=1,
        windowSizeTx=1,
        maxInfoLenTx=128,
        maxInfoLenRx=128,
        timeout=10,
        deviceAddr=HDLC_DEVICE_ADDR,
    )


def build_connection(transport, baudrate=None):
    conn = dlms.GenericConnection(
        interface_type=dlms.InterfaceType.HDLC,
        frame_size=1024,
        pdu_size=1024,
        hdlc_setup=build_hdlc_setup(baudrate),
        use_logical_name=USE_LOGICAL_NAME,
    )
    conn.on_send = lambda data: transport.send(data)
    conn.on_receive = lambda timeout_ms: transport.receive(timeout_ms)
    return conn


def build_client():
    return dlms.Client(
        client_address=CLIENT_ADDRESS,
        server_address=SERVER_ADDRESS,
        authentication=AUTHENTICATION,
        password=PASSWORD,
        security=SECURITY,
        use_logical_name=USE_LOGICAL_NAME,
    )


def read_attr(client, ln, attr):
    try:
        val = client.read(ln, attr)
        print("[Read ] {} attr{} = {}".format(ln, attr, val))
        return val
    except Exception as e:
        print("[Read ] {} attr{} FAILED: {}".format(ln, attr, e))
        return None


def write_attr(client, ln, attr, value):
    try:
        client.write(ln, attr, value)
        print("[Write] {} attr{} = {} OK".format(ln, attr, value))
        return True
    except Exception as e:
        print("[Write] {} attr{} = {} FAILED: {}".format(ln, attr, value, e))
        return False


def run_once(client):
    """One test round: read -> permission verification -> write."""
    # 1) All objects are readable (HIGH has the highest privilege)
    read_attr(client, LN_VOLT, 2)
    read_attr(client, LN_ENERGY, 2)
    read_attr(client, LN_PUBLIC, 2)
    read_attr(client, LN_LOWREAD, 2)
    read_attr(client, LN_HIGHREAD, 2)   # Readable only by HIGH
    read_attr(client, LN_CONFIG, 2)

    # 2) Write the energy register: writable under HIGH
    write_attr(client, LN_ENERGY, 2, 4444)

    # 3) Write the high-privilege register: writable only by HIGH
    write_attr(client, LN_CONFIG, 2, 9999)   # Expect OK
    read_attr(client, LN_CONFIG, 2)          # Read-back verification


def main():
    print("[Client] UART{} @ {} baud, HIGH auth, client={}, server={}, pwd='{}'".format(
        UART_ID, BAUDRATE, CLIENT_ADDRESS, SERVER_ADDRESS, PASSWORD))

    transport = UartTransport(UART_ID, BAUDRATE, DATABITS, PARITY, STOPBITS)
    client = build_client()

    while True:
        try:
            conn = build_connection(transport, BAUDRATE)
            client.connect(conn)     # SNRM (HDLC) + AARQ + HLS (automatic)
            print("[Client] connected & associated! (HIGH auth)")
            run_once(client)
            break
        except Exception as e:
            print("[Client] connect/run failed: {}".format(e))
            utime.sleep(3)

    try:
        while True:
            utime.sleep(10)
            read_attr(client, LN_VOLT, 2)     # Periodically read the voltage sampled by the server
            read_attr(client, LN_ENERGY, 2)
    except KeyboardInterrupt:
        pass
    finally:
        try:
            client.disconnect()
        except Exception:
            pass


if __name__ == "__main__":
    main()

```
---

TCP mode
Server
```python
# -*- coding: utf-8 -*-
"""
DLMS server-side script (concise version) - GenericConnection TCP/WRAPPER, unified NONE/LOW/HIGH authentication
==================================================================
  * NONE (clientSAP=0x10) / LOW (clientSAP=2) / HIGH (clientSAP=5)
  * Intended for use with the _lite client scripts (dlms_client_*_generic_tcp_lite.py)
"""

import dlms
from dlms import Conformance
import utime

try:
    import usocket as socket  # QuecPython / MicroPython
except ImportError:
    try:
        import socket  # Standard-name compatibility
    except ImportError:
        socket = None  # No socket module (pure PC environment)

# ============================ Configuration area ============================
TCP_PORT    = 4020    # TCP port; the client must match
# IPv4/IPv6 switch (same as the client): False = IPv4; True = IPv6
USE_IPV6    = True
# Server listening address: for IPv4 fill in the SIM IPv4; for IPv6 fill in the module's own IPv6 (it changes after dial-up!)
# Binding failure falls back automatically to "0.0.0.0" (IPv4) / "::" (IPv6, listening on all interfaces)
SERVER_IP   = "240E:452:DDAB:928D::1"

FLAG_ID     = "GRX"    # Vendor code (3 characters)
SERIAL_NUM  = 12345    # Meter serial number
PASSWORD    = "12345678"  # LOW/HIGH authentication password

# ---- Addresses (consistent with the client scripts)----
SERVER_ADDRESS   = 144      # Meter (server) address (logical=1, physical=16 -> 1*128+16)
HDLC_DEVICE_ADDR = 16       # Physical device address

# Client address for each of the three authentication levels (all different; corresponds to CLIENT_ADDRESS on the client)
CLIENT_ADDR_NONE = 0x10     # NONE authentication association object
CLIENT_ADDR_LOW  = 2        # LOW  authentication association object
CLIENT_ADDR_HIGH = 5        # HIGH authentication association object

LOG_SAMPLE = True           # Periodic sample values are not printed when False
# ================================================================

print("[Server] TCP:{}:{} addr={} pwd='{}' client NONE=0x{:02X} LOW={} HIGH={}".format(
    SERVER_IP, TCP_PORT, SERVER_ADDRESS, PASSWORD,
    CLIENT_ADDR_NONE, CLIENT_ADDR_LOW, CLIENT_ADDR_HIGH))

dlms.set_serial_number(SERIAL_NUM)

# ============================ COSEM objects ============================
energy = dlms.Register(
    "1.0.1.8.0.255",
    default_value=12345,
    scaler=1,
    access={
        dlms.Authentication.NONE: {
            2: dlms.AccessMode.READ_WRITE,
            3: dlms.AccessMode.READ,
        }
    }
)

voltage = dlms.Register(
    "1.0.32.7.0.255",
    default_value=230,
    scaler=1,
    access={
        dlms.Authentication.NONE: {
            2: dlms.AccessMode.READ,
            3: dlms.AccessMode.READ,
        }
    }
)

# High-privilege register: writable only by HIGH authentication
config_reg = dlms.Register(
    "1.0.25.1.0.255",
    default_value=0,
    scaler=0,
    access={
        dlms.Authentication.HIGH: {
            2: dlms.AccessMode.READ_WRITE,
            3: dlms.AccessMode.READ,
        }
    }
)

ext_energy = dlms.ExtendedRegister(
    "1.0.1.8.1.255",
    value=500,
    scaler=0,
    unit=dlms.Unit.ACTIVE_ENERGY,
    status=0,
    access={
        dlms.Authentication.NONE: {
            2: dlms.AccessMode.READ_WRITE,
            3: dlms.AccessMode.READ,
            4: dlms.AccessMode.READ,
            5: dlms.AccessMode.READ,
        }
    }
)
ext_energy.capture_time = (2026, 8, 20, 12, 0, 0)

param = dlms.Data(
    "0.0.1.1.0.255",
    access={dlms.Authentication.NONE: {2: dlms.AccessMode.READ_WRITE}}
)
param.value = 42

ldn = dlms.Data(
    "0.0.42.0.0.255",
    access={dlms.Authentication.NONE: {2: dlms.AccessMode.READ}}
)
ldn.value = b"SN12345"

public_read_reg = dlms.Register(
    "1.0.10.1.0.255",
    default_value=100,
    scaler=0,
    access={
        dlms.Authentication.NONE: {2: dlms.AccessMode.READ},
    }
)

low_read_reg = dlms.Register(
    "1.0.11.1.0.255",
    default_value=200,
    scaler=0,
    access={
        dlms.Authentication.NONE: {2: dlms.AccessMode.NONE},
        dlms.Authentication.LOW:  {2: dlms.AccessMode.READ},
        dlms.Authentication.HIGH: {2: dlms.AccessMode.READ},
    }
)

high_read_reg = dlms.Register(
    "1.0.12.1.0.255",
    default_value=300,
    scaler=0,
    access={
        dlms.Authentication.NONE: {2: dlms.AccessMode.NONE},
        dlms.Authentication.LOW:  {2: dlms.AccessMode.NONE},
        dlms.Authentication.HIGH: {2: dlms.AccessMode.READ},
    }
)

# Type-level fallback access control
dlms.set_default_access(
    dlms.Register,
    {
        dlms.Authentication.NONE: {
            2: dlms.AccessMode.READ_WRITE,
            3: dlms.AccessMode.READ,
        }
    }
)
dlms.set_default_access(
    dlms.Data,
    {
        dlms.Authentication.NONE: {
            2: dlms.AccessMode.READ_WRITE,
        }
    }
)

# ------------------ Network setup objects (TCP, consistent with USE_IPV6) ------------------
if USE_IPV6:
    ip_setup = dlms.IPv6Setup(
        "0.0.25.7.0.255",
        address_config_mode=2,                    # MANUAL
        unicast_ip_address=[SERVER_IP],
        primary_dns_address="2001:4860:4860::8888",
        secondary_dns_address="2001:4860:4860::8844",
    )
else:
    ip_setup = dlms.IPv4Setup(
        "0.0.25.1.0.255",
        ip_address=SERVER_IP if SERVER_IP else "0.0.0.0",
        subnet_mask="255.255.255.0",
        gateway_ip_address="0.0.0.0",
        use_dhcp=(not SERVER_IP or SERVER_IP == "0.0.0.0"),
    )
tcp_udp = dlms.TcpUdpSetup(
    "0.0.25.2.0.255",
    port=TCP_PORT,
    ip_reference=ip_setup,
    max_segment_size=1460,
    max_simultaneous_connections=1,
    inactivity_timeout=120,
)

# ------------------ HDLC link-layer configuration (used by the objects) ------------------
hdlc = dlms.IecHdlcSetup(
    "0.0.22.0.0.255",
    commSpeed=9600,
    windowSizeRx=1,
    windowSizeTx=1,
    maxInfoLenTx=128,
    maxInfoLenRx=128,
    timeout=120,
    deviceAddr=HDLC_DEVICE_ADDR,
)

all_objects = [
    energy, voltage, config_reg,
    public_read_reg, low_read_reg, high_read_reg,
    param, ldn, hdlc, ext_energy, ip_setup, tcp_udp,
]

# Full conformance (HLS for HIGH needs ACTION; long responses need block transfer)
FULL_CONF = (
    Conformance.BLOCK_TRANSFER_WITH_ACTION | Conformance.BLOCK_TRANSFER_WITH_SET_OR_WRITE |
    Conformance.BLOCK_TRANSFER_WITH_GET_OR_READ | Conformance.SET |
    Conformance.SELECTIVE_ACCESS | Conformance.ACTION |
    Conformance.MULTIPLE_REFERENCES | Conformance.GET
)

assoc_none = dlms.AssociationLogicalName("0.0.40.0.1.255")
assoc_none.auth_mechanism = "None"
assoc_none.clientSAP = CLIENT_ADDR_NONE
assoc_none.objects = list(all_objects)
assoc_none.context = dlms.DLMSContext(
    maxSendPduSize=128,
    maxReceivePduSize=128,
    conformance=FULL_CONF,
)

assoc_low = dlms.AssociationLogicalName("0.0.40.0.2.255")
assoc_low.auth_mechanism = "Low"
assoc_low.secret = b"12345678"
assoc_low.clientSAP = CLIENT_ADDR_LOW
assoc_low.objects = list(all_objects)
assoc_low.context = dlms.DLMSContext(
    maxSendPduSize=128,
    maxReceivePduSize=128,
    conformance=FULL_CONF,
)

assoc_high = dlms.AssociationLogicalName("0.0.40.0.3.255")
assoc_high.auth_mechanism = "High"
assoc_high.secret = b"12345678"
assoc_high.clientSAP = CLIENT_ADDR_HIGH
assoc_high.objects = list(all_objects)
assoc_high.context = dlms.DLMSContext(
    maxSendPduSize=128,
    maxReceivePduSize=128,
    conformance=FULL_CONF,
)

# ============================ Server ============================
server = dlms.Server(serial_number=SERIAL_NUM, flag_id=FLAG_ID)
for obj in all_objects + [assoc_none, assoc_low, assoc_high]:
    server.add_object(obj)

generic_conn = dlms.GenericConnection(
    interface_type=dlms.InterfaceType.WRAPPER,  # TCP/IP WRAPPER
    frame_size=1024,
    pdu_size=512,
    tcp_udp_setup=tcp_udp,
    use_logical_name=True,
)

server.add_connection(generic_conn)
server.run()

print("[Server] DLMS server (NONE/LOW/HIGH) WRAPPER/TCP on port {}".format(TCP_PORT))
print("[Server] Server addr={}, password={}".format(SERVER_ADDRESS, PASSWORD))


# ============================ TCP listening (single-threaded non-blocking polling) ============================
_clients = []   # Each element: [sock, recv_buf(bytearray)]


def server_socket():
    """Create and bind the listening socket (non-blocking). Supports IPv4 / IPv6 (determined by USE_IPV6)."""
    if USE_IPV6:
        family   = socket.AF_INET6
        any_addr = "::"
        fam_name = "IPv6"
    else:
        family   = socket.AF_INET
        any_addr = "0.0.0.0"
        fam_name = "IPv4"
    srv = socket.socket(family, socket.SOCK_STREAM, socket.IPPROTO_TCP_SER)
    try:
        srv.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    except Exception:
        pass
    srv.setblocking(False)
    # IPv6: listen directly on all interfaces [::]; IPv4: try SERVER_IP first, falling back to 0.0.0.0
    if USE_IPV6:
        srv.bind(("::", TCP_PORT))
    else:
        try:
            srv.bind((SERVER_IP, TCP_PORT))
        except Exception:
            try:
                srv.bind(("0.0.0.0", TCP_PORT))
            except Exception as e2:
                print("[Server] bind 0.0.0.0 failed: {}".format(e2))
                raise
    srv.listen(1)
    print("[Server] listening on {}:{} [{}]".format(
        "::" if USE_IPV6 else (SERVER_IP or "0.0.0.0"), TCP_PORT, fam_name))
    return srv


def pump_client(conn, entry):
    """Non-blocking handling of one client connection: accumulate frames -> process_msg -> reply.
    Returns False when the connection has ended/failed and must be removed."""
    sock, buf = entry
    try:
        while True:
            try:
                chunk = sock.recv(1024)
            except OSError:
                break   # Non-blocking: no data available yet
            if not chunk:
                print("[Server] client closed")
                sock.close()
                return False
            buf += chunk
            # Try to parse one or more complete WRAPPER frames
            while len(buf) >= 8:
                length = (buf[6] << 8) | buf[7]
                if length <= 0 or len(buf) < 8 + length:
                    break   # Frame not fully received; wait for more data
                frame = bytes(buf[:8 + length])
                # QuecPython bytearray does not support del buf[:n], so rebuild it with a slice
                buf = bytearray(buf[8 + length:])
                entry[1] = buf
                resp = conn.process_msg(frame)
                if resp:
                    sock.send(resp)
    except Exception as e:
        print("[Server] client error: {}".format(e))
        sock.close()
        return False
    return True


def poll_once(conn, srv):
    """One poll: accept new clients + process all pending data from existing clients."""
    try:
        # Note: accept() in QuecPython returns a 3-tuple (sock, ip_str, port), not the standard 2-tuple!
        res = srv.accept()
        c = res[0]
        addr = res[1]
        c.setblocking(False)
        _clients.append([c, bytearray()])
        print("[Server] client connected: {}".format(addr))
    except OSError:
        pass   # No new connection
    for entry in _clients[:]:
        if not pump_client(conn, entry):
            try:
                _clients.remove(entry)
            except Exception:
                pass


# Create the listening socket (single-threaded polling; does not rely on a _thread background thread)
srv = server_socket()
generic_conn.connect()

# ============================ Main loop (TCP polling + sampling) ============================
try:
    seq = 0
    while True:
        seq += 1
        poll_once(generic_conn, srv)         # Non-blocking handling of TCP send/receive
        v = 228 + (seq % 7)                  # Simulate voltage sampling fluctuation
        voltage.value = v
        if LOG_SAMPLE and seq % 10 == 0:     # Print a sample every 10 rounds (about 2 seconds)
            print("[Server] sample: voltage={} V, energy={}".format(v, energy.value))
        utime.sleep(0.2)                     # Short sleep to yield the GIL so the DLMS monitor thread can run
except KeyboardInterrupt:
    server.stop()
    print("[Server] stopped")

```
Client (NONE)
```python
# -*- coding: utf-8 -*-
"""
DLMS client script (concise version) - GenericConnection TCP/WRAPPER, NONE authentication
==================================================================
  * client_address = 0x10 -> server NONE association object (clientSAP=0x10)
  * server_address = 144  -> server address (logical=1, physical=16)
"""

import utime

try:
    import usocket as socket  # QuecPython / MicroPython
except ImportError:
    try:
        import socket  # Standard-name compatibility
    except ImportError:
        socket = None  # No socket module

import dlms

# ============================ Configuration area ============================
# IPv4/IPv6 switch (same as the server)
USE_IPV6    = True        # False = IPv4；True = IPv6
SERVER_IP   = "240E:452:DDAB:928D::1"   # Current IPv6 of module A
TCP_PORT    = 4020             # Must match the server

CLIENT_ADDRESS = 0x10           # Corresponds to the clientSAP of the server's NONE association object
SERVER_ADDRESS = 144            # Meter (server) address (logical=1, physical=16)
HDLC_DEVICE_ADDR = 16

USE_LOGICAL_NAME = True
AUTHENTICATION   = dlms.Authentication.NONE   # NONE authentication: no password
PASSWORD         = None
SECURITY         = 0x00
# ================================================================

LN_ENERGY  = "1.0.1.8.0.255"
LN_VOLT    = "1.0.32.7.0.255"
LN_CONFIG  = "1.0.25.1.0.255"
LN_PUBLIC  = "1.0.10.1.0.255"
LN_LOWREAD = "1.0.11.1.0.255"
LN_HIGHREAD = "1.0.12.1.0.255"


def build_tcp_setup():
    # Create the correct IP setup object for the IP version (IPv6Setup for IPv6, IPv4Setup for IPv4)
    if USE_IPV6:
        ip_setup = dlms.IPv6Setup(
            "0.0.25.7.0.255",
            address_config_mode=2,               # MANUAL
            unicast_ip_address=[SERVER_IP],      # IPv6 of module A (object data matches reality)
        )
    else:
        ip_setup = dlms.IPv4Setup(
            "0.0.25.1.0.255",
            ip_address=SERVER_IP,
            subnet_mask="255.255.255.0",
            use_dhcp=False,
        )
    tcp_udp = dlms.TcpUdpSetup(
        "0.0.25.2.0.255",
        port=TCP_PORT,
        ip_reference=ip_setup,
        max_segment_size=1460,
        max_simultaneous_connections=1,
        inactivity_timeout=120,
    )
    return ip_setup, tcp_udp


def _recv(sock, timeout_ms):
    """Receive one segment directly; returns None on timeout (no TX/RX echo)."""
    try:
        sock.settimeout(max(0.001, float(timeout_ms) / 1000.0))
        return sock.recv(4096)
    except Exception:
        return None


def build_connection(sock, tcp_udp):
    conn = dlms.GenericConnection(
        interface_type=dlms.InterfaceType.WRAPPER,   # TCP/IP WRAPPER
        frame_size=1024,
        pdu_size=1024,
        tcp_udp_setup=tcp_udp,
        use_logical_name=USE_LOGICAL_NAME,
    )
    conn.on_send = lambda data: sock.send(data)
    conn.on_receive = lambda timeout_ms: _recv(sock, timeout_ms)
    return conn


def build_client():
    return dlms.Client(
        client_address=CLIENT_ADDRESS,
        server_address=SERVER_ADDRESS,
        authentication=AUTHENTICATION,
        password=PASSWORD,
        security=SECURITY,
        use_logical_name=USE_LOGICAL_NAME,
    )


def read_attr(client, ln, attr):
    try:
        val = client.read(ln, attr)
        print("[Read ] {} attr{} = {}".format(ln, attr, val))
        return val
    except Exception as e:
        print("[Read ] {} attr{} FAILED: {}".format(ln, attr, e))
        return None


def write_attr(client, ln, attr, value):
    try:
        client.write(ln, attr, value)
        print("[Write] {} attr{} = {} OK".format(ln, attr, value))
        return True
    except Exception as e:
        print("[Write] {} attr{} = {} FAILED: {}".format(ln, attr, value, e))
        return False


def run_once(client):
    read_attr(client, LN_VOLT, 2)
    read_attr(client, LN_ENERGY, 2)
    read_attr(client, LN_PUBLIC, 2)
    # Permission verification: LOW+ / HIGH objects should be rejected
    read_attr(client, LN_LOWREAD, 2)    # Expect FAILED
    read_attr(client, LN_HIGHREAD, 2)   # Expect FAILED
    # Write
    write_attr(client, LN_ENERGY, 2, 2222)         # OK
    write_attr(client, LN_CONFIG, 2, 9999)         # Expect FAILED



def main():
    ipver = "IPv6" if USE_IPV6 else "IPv4"
    print("[Client] TCP {}:{} [{}] NONE auth, client=0x{:02X}, server={}".format(
        SERVER_IP, TCP_PORT, ipver, CLIENT_ADDRESS, SERVER_ADDRESS))

    if socket is None:
        print("[Client] socket unavailable on PC")
        return
    client = build_client()

    while True:
        try:
            fam = socket.AF_INET6 if USE_IPV6 else socket.AF_INET
            sock = socket.socket(fam, socket.SOCK_STREAM)
            # Use getaddrinfo to resolve a sockaddr recognized by QuecPython (a 4-tuple for IPv6)
            addr = socket.getaddrinfo(SERVER_IP, TCP_PORT, fam)[0][-1]
            sock.connect(addr)
            _, tcp_udp = build_tcp_setup()
            conn = build_connection(sock, tcp_udp)
            client.connect(conn)     # WRAPPER has no SNRM; AARQ directly
            print("[Client] connected & associated! (NONE auth)")
            run_once(client)
            break
        except Exception as e:
            print("[Client] connect/run failed: {}".format(e))
            utime.sleep(3)

    try:
        while True:
            utime.sleep(10)
            read_attr(client, LN_VOLT, 2)
            read_attr(client, LN_ENERGY, 2)
    except KeyboardInterrupt:
        pass
    finally:
        try:
            client.disconnect()
        except Exception:
            pass


if __name__ == "__main__":
    main()

```
Client (LOW)
```python
# -*- coding: utf-8 -*-
"""
DLMS client script (concise version) - GenericConnection TCP/WRAPPER, LOW authentication
==================================================================
  * client_address = 2    -> server LOW association object (clientSAP=2)
  * server_address = 144  -> server address (logical=1, physical=16)
  * LOW authentication: password "12345678" (compared during the AARQ phase, server assoc_low.secret)
"""

import utime

try:
    import usocket as socket  # QuecPython / MicroPython
except ImportError:
    try:
        import socket  # Standard-name compatibility
    except ImportError:
        socket = None  # No socket module

import dlms

# ============================ Configuration area ============================
# IPv4/IPv6 switch (same as the server): False = IPv4; True = IPv6
USE_IPV6    = True
SERVER_IP   = "240E:452:DEBE:566B::1"
TCP_PORT    = 4020              # Must match the server

CLIENT_ADDRESS = 2              # Corresponds to the clientSAP of the server's LOW association object
SERVER_ADDRESS = 144            # Meter (server) address (logical=1, physical=16)
HDLC_DEVICE_ADDR = 16

USE_LOGICAL_NAME = True
AUTHENTICATION   = dlms.Authentication.LOW    # LOW authentication: password method
PASSWORD         = "12345678"                 # Must match the server's assoc_low.secret
SECURITY         = 0x00
# ================================================================

LN_ENERGY  = "1.0.1.8.0.255"
LN_VOLT    = "1.0.32.7.0.255"
LN_CONFIG  = "1.0.25.1.0.255"
LN_PUBLIC  = "1.0.10.1.0.255"
LN_LOWREAD = "1.0.11.1.0.255"
LN_HIGHREAD = "1.0.12.1.0.255"


def read_wrapper_frame(sock, timeout_ms):
    """Read one complete WRAPPER frame; returns None on timeout/disconnection."""
    sock.settimeout(timeout_ms / 1000.0)
    try:
        hdr = b""
        while len(hdr) < 8:
            chunk = sock.recv(8 - len(hdr))
            if not chunk:
                return None
            hdr += chunk
        length = (hdr[6] << 8) | hdr[7]
        body = b""
        while len(body) < length:
            chunk = sock.recv(length - len(body))
            if not chunk:
                return None
            body += chunk
        return hdr + body
    except OSError:
        return None


def build_tcp_setup():
    # Create the correct IP setup object for the IP version (IPv6Setup for IPv6, IPv4Setup for IPv4)
    if USE_IPV6:
        ip_setup = dlms.IPv6Setup(
            "0.0.25.7.0.255",
            address_config_mode=2,               # MANUAL
            unicast_ip_address=[SERVER_IP],      # IPv6 of module A (object data matches reality)
        )
    else:
        ip_setup = dlms.IPv4Setup(
            "0.0.25.1.0.255",
            ip_address=SERVER_IP,
            subnet_mask="255.255.255.0",
            use_dhcp=False,
        )
    tcp_udp = dlms.TcpUdpSetup(
        "0.0.25.2.0.255",
        port=TCP_PORT,
        ip_reference=ip_setup,
        max_segment_size=1460,
        max_simultaneous_connections=1,
        inactivity_timeout=120,
    )
    return ip_setup, tcp_udp


def _recv(sock, timeout_ms):
    """Receive one segment directly; returns None on timeout (no TX/RX echo)."""
    try:
        sock.settimeout(max(0.001, float(timeout_ms) / 1000.0))
        return sock.recv(4096)
    except Exception:
        return None


def build_connection(sock, tcp_udp):
    conn = dlms.GenericConnection(
        interface_type=dlms.InterfaceType.WRAPPER,   # TCP/IP WRAPPER
        frame_size=1024,
        pdu_size=1024,
        tcp_udp_setup=tcp_udp,
        use_logical_name=USE_LOGICAL_NAME,
    )
    conn.on_send = lambda data: sock.send(data)
    conn.on_receive = lambda timeout_ms: _recv(sock, timeout_ms)
    return conn


def build_client():
    return dlms.Client(
        client_address=CLIENT_ADDRESS,
        server_address=SERVER_ADDRESS,
        authentication=AUTHENTICATION,
        password=PASSWORD,
        security=SECURITY,
        use_logical_name=USE_LOGICAL_NAME,
    )


def read_attr(client, ln, attr):
    try:
        val = client.read(ln, attr)
        print("[Read ] {} attr{} = {}".format(ln, attr, val))
        return val
    except Exception as e:
        print("[Read ] {} attr{} FAILED: {}".format(ln, attr, e))
        return None


def write_attr(client, ln, attr, value):
    try:
        client.write(ln, attr, value)
        print("[Write] {} attr{} = {} OK".format(ln, attr, value))
        return True
    except Exception as e:
        print("[Write] {} attr{} = {} FAILED: {}".format(ln, attr, value, e))
        return False


def run_once(client):
    read_attr(client, LN_VOLT, 2)
    read_attr(client, LN_ENERGY, 2)
    read_attr(client, LN_PUBLIC, 2)
    read_attr(client, LN_LOWREAD, 2)    # Readable by LOW
    # Permission verification: the HIGH object should be rejected
    read_attr(client, LN_HIGHREAD, 2)   # Expect FAILED
    # Write
    write_attr(client, LN_ENERGY, 2, 3333)         # OK
    write_attr(client, LN_CONFIG, 2, 9999)         # Expect FAILED


def main():
    print("[Client] TCP {}:{} LOW auth, client={}, server={}, pwd='{}'".format(
        SERVER_IP, TCP_PORT, CLIENT_ADDRESS, SERVER_ADDRESS, PASSWORD))

    if socket is None:
        print("[Client] socket unavailable on PC")
        return
    client = build_client()

    while True:
        try:
            fam = socket.AF_INET6 if USE_IPV6 else socket.AF_INET
            sock = socket.socket(fam, socket.SOCK_STREAM)
            # Use getaddrinfo to resolve a sockaddr recognized by QuecPython (a 4-tuple for IPv6)
            addr = socket.getaddrinfo(SERVER_IP, TCP_PORT, fam)[0][-1]
            sock.connect(addr)
            _, tcp_udp = build_tcp_setup()
            conn = build_connection(sock, tcp_udp)
            client.connect(conn)     # WRAPPER has no SNRM; AARQ directly
            print("[Client] connected & associated! (LOW auth)")
            run_once(client)
            break
        except Exception as e:
            print("[Client] connect/run failed: {}".format(e))
            utime.sleep(3)

    try:
        while True:
            utime.sleep(10)
            read_attr(client, LN_VOLT, 2)
            read_attr(client, LN_ENERGY, 2)
    except KeyboardInterrupt:
        pass
    finally:
        try:
            client.disconnect()
        except Exception:
            pass


if __name__ == "__main__":
    main()

```
Client (HIGH)
```python
# -*- coding: utf-8 -*-
"""
DLMS client script (concise version) - GenericConnection TCP/WRAPPER, HIGH authentication
==================================================================
  * client_address = 5    -> server HIGH association object (clientSAP=5)
  * server_address = 144  -> server address (logical=1, physical=16)
  * HIGH authentication: HLS challenge-response, with password "12345678" as the challenge key
"""

import utime

try:
    import usocket as socket  # QuecPython / MicroPython
except ImportError:
    try:
        import socket  # Standard-name compatibility
    except ImportError:
        socket = None  # No socket module

import dlms

# ============================ Configuration area ============================
# IPv4/IPv6 switch (same as the server)
USE_IPV6    = True        # False = IPv4；True = IPv6
SERVER_IP   = "240E:452:DEBE:566B::1"   # Current IPv6 of module A
TCP_PORT    = 4020             # Must match the server

CLIENT_ADDRESS = 5              # Corresponds to the clientSAP of the server's HIGH association object
SERVER_ADDRESS = 144            # Meter (server) address (logical=1, physical=16)
HDLC_DEVICE_ADDR = 16

USE_LOGICAL_NAME = True
AUTHENTICATION   = dlms.Authentication.HIGH   # HIGH authentication: HLS challenge-response
PASSWORD         = "12345678"                 # Challenge key; must match the server's assoc_high.secret
SECURITY         = 0x00
# ================================================================

LN_ENERGY  = "1.0.1.8.0.255"
LN_VOLT    = "1.0.32.7.0.255"
LN_CONFIG  = "1.0.25.1.0.255"
LN_PUBLIC  = "1.0.10.1.0.255"
LN_LOWREAD = "1.0.11.1.0.255"
LN_HIGHREAD = "1.0.12.1.0.255"


def read_wrapper_frame(sock, timeout_ms):
    """Read one complete WRAPPER frame; returns None on timeout/disconnection."""
    sock.settimeout(timeout_ms / 1000.0)
    try:
        hdr = b""
        while len(hdr) < 8:
            chunk = sock.recv(8 - len(hdr))
            if not chunk:
                return None
            hdr += chunk
        length = (hdr[6] << 8) | hdr[7]
        body = b""
        while len(body) < length:
            chunk = sock.recv(length - len(body))
            if not chunk:
                return None
            body += chunk
        return hdr + body
    except OSError:
        return None


def build_tcp_setup():
    # Create the correct IP setup object for the IP version (IPv6Setup for IPv6, IPv4Setup for IPv4)
    if USE_IPV6:
        ip_setup = dlms.IPv6Setup(
            "0.0.25.7.0.255",
            address_config_mode=2,               # MANUAL
            unicast_ip_address=[SERVER_IP],      # IPv6 of module A (object data matches reality)
        )
        print("[Client] TCP {}:{} [{}] HIGH auth, client={}, server={}, pwd='{}'".format(
            SERVER_IP, TCP_PORT, "IPv6", CLIENT_ADDRESS, SERVER_ADDRESS, PASSWORD))
    else:
        ip_setup = dlms.IPv4Setup(
            "0.0.25.1.0.255",
            ip_address=SERVER_IP,
            subnet_mask="255.255.255.0",
            use_dhcp=False,
        )
    tcp_udp = dlms.TcpUdpSetup(
        "0.0.25.2.0.255",
        port=TCP_PORT,
        ip_reference=ip_setup,
        max_segment_size=1460,
        max_simultaneous_connections=1,
        inactivity_timeout=120,
    )
    return ip_setup, tcp_udp


def _recv(sock, timeout_ms):
    """Receive one segment directly; returns None on timeout (no TX/RX echo)."""
    try:
        sock.settimeout(max(0.001, float(timeout_ms) / 1000.0))
        return sock.recv(4096)
    except Exception:
        return None


def build_connection(sock, tcp_udp):
    conn = dlms.GenericConnection(
        interface_type=dlms.InterfaceType.WRAPPER,   # TCP/IP WRAPPER
        frame_size=1024,
        pdu_size=1024,
        tcp_udp_setup=tcp_udp,
        use_logical_name=USE_LOGICAL_NAME,
    )
    conn.on_send = lambda data: sock.send(data)
    conn.on_receive = lambda timeout_ms: _recv(sock, timeout_ms)
    return conn


def build_client():
    return dlms.Client(
        client_address=CLIENT_ADDRESS,
        server_address=SERVER_ADDRESS,
        authentication=AUTHENTICATION,
        password=PASSWORD,
        security=SECURITY,
        use_logical_name=USE_LOGICAL_NAME,
    )


def read_attr(client, ln, attr):
    try:
        val = client.read(ln, attr)
        print("[Read ] {} attr{} = {}".format(ln, attr, val))
        return val
    except Exception as e:
        print("[Read ] {} attr{} FAILED: {}".format(ln, attr, e))
        return None


def write_attr(client, ln, attr, value):
    try:
        client.write(ln, attr, value)
        print("[Write] {} attr{} = {} OK".format(ln, attr, value))
        return True
    except Exception as e:
        print("[Write] {} attr{} = {} FAILED: {}".format(ln, attr, value, e))
        return False


def run_once(client):
    read_attr(client, LN_VOLT, 2)
    read_attr(client, LN_ENERGY, 2)
    read_attr(client, LN_PUBLIC, 2)
    read_attr(client, LN_LOWREAD, 2)
    read_attr(client, LN_HIGHREAD, 2)   # Readable only by HIGH
    read_attr(client, LN_CONFIG, 2)
    # Write
    write_attr(client, LN_ENERGY, 2, 4444)         # OK
    write_attr(client, LN_CONFIG, 2, 9999)         # OK (writable only by HIGH)
    read_attr(client, LN_CONFIG, 2)                # Read-back verification


def main():
    ipver = "IPv6" if USE_IPV6 else "IPv4"
    print("[Client] TCP {}:{} [{}] HIGH auth, client={}, server={}, pwd='{}'".format(
        SERVER_IP, TCP_PORT, ipver, CLIENT_ADDRESS, SERVER_ADDRESS, PASSWORD))

    if socket is None:
        print("[Client] socket unavailable on PC")
        return
    client = build_client()

    while True:
        try:
            fam = socket.AF_INET6 if USE_IPV6 else socket.AF_INET
            sock = socket.socket(fam, socket.SOCK_STREAM)
            # Use getaddrinfo to resolve a sockaddr recognized by QuecPython (a 4-tuple for IPv6)
            addr = socket.getaddrinfo(SERVER_IP, TCP_PORT, fam)[0][-1]
            sock.connect(addr)
            _, tcp_udp = build_tcp_setup()
            conn = build_connection(sock, tcp_udp)
            client.connect(conn)     # WRAPPER has no SNRM; AARQ + HLS (automatic)
            print("[Client] connected & associated! (HIGH auth)")
            run_once(client)
            break
        except Exception as e:
            print("[Client] connect/run failed: {}".format(e))
            utime.sleep(3)

    try:
        while True:
            utime.sleep(10)
            read_attr(client, LN_VOLT, 2)
            read_attr(client, LN_ENERGY, 2)
    except KeyboardInterrupt:
        pass
    finally:
        try:
            client.disconnect()
        except Exception:
            pass


if __name__ == "__main__":
    main()

```

### Connection Lifecycle Callbacks

All connection types share the following callbacks:

| Callback | Trigger point |
|------|----------|
| `on_connected` | Physical link established (HDLC link up, UDP socket bound, or `GenericConnection.connect()` called) |
| `on_disconnected` | Link down (timeout, transport error, or `disconnect()` called) |
| `on_send` | Raw bytes are about to be sent (a monitoring hook on C-driven connections; must be wired up in `GenericConnection` client mode) |
| `on_receive` | Raw bytes received (same function as `on_send`, in the opposite direction) |

- Callbacks of C-driven connections (`SerialConnection` / `OpticalConnection` / `MobileConnection`) are triggered in the C listener thread
- Callbacks of `GenericConnection` are triggered in the Python thread that called `connect()`
- Keep callbacks short to avoid blocking operations

## Server Configuration

This chapter explains how to assemble COSEM objects, security association objects, connections and a `Server` instance into a running DLMS server.

---

### Example

**Minimal skeleton**

```python
import dlms
from dlms import Conformance
import utime

# ============================ Configuration area ============================
UART_PORT   = 2        # UART port used by module A
BAUD        = 9600     # Baud rate; must match the client
CLIENT_SAP  = 0x10     # Client SAP allowed to connect (None authentication association)
FLAG_ID     = "GRX"    # Vendor code (3 characters)
SERIAL_NUM  = 12345    # Meter serial number (≤5 digits, set by set_serial_number in Python mode)
# Server address = serial number % 10000 + 1000
#   Python server mode: 12345 -> 2345 + 1000 = 3345
#   (Note: no longer 123456 -> 4456 as in built-in mode)
SERVER_ADDR = dlms.hdlc_server_address(SERIAL_NUM)   # = 3345, also used as the IecHdlcSetup device address
# ================================================================

# Python server mode (CONFIG_DLMS_BUILTIN_SERVER disabled): events.c takes effect,
# svr_isTarget reads SRV_SERIAL_NUMBER (set by this call),
# and the client server_address must == that value % 10000 + 1000.
dlms.set_serial_number(SERIAL_NUM)

# ============================ COSEM objects ============================
# Energy register: attribute 2 (value) is readable and writable — used to demonstrate client.write()
energy = dlms.Register(
    "1.0.1.8.0.255",
    default_value=12345,
    scaler=1,
    access={
        dlms.Authentication.NONE: {
            2: dlms.AccessMode.READ_WRITE,   # value: writable by clients
            3: dlms.AccessMode.READ,         # scaler/unit
        }
    }
)

# Voltage register: read-only — used to demonstrate client.read()
voltage = dlms.Register(
    "1.0.32.7.0.255",
    default_value=230,
    scaler=1,
    access={
        dlms.Authentication.NONE: {
            2: dlms.AccessMode.READ,
            3: dlms.AccessMode.READ,
        }
    }
)

# Extended register (ExtendedRegister, COSEM class 4):
#   value(2) / scaler-unit(3) / status(4) / capture_time(5)
# With status and capture time; commonly used for maximum demand and tariff energy. value is readable and writable.
ext_energy = dlms.ExtendedRegister(
    "1.0.1.8.1.255",
    value=500,
    scaler=0,
    unit=dlms.Unit.ACTIVE_ENERGY,
    status=0,
    access={
        dlms.Authentication.NONE: {
            2: dlms.AccessMode.READ_WRITE,   # value: writable by clients
            3: dlms.AccessMode.READ,         # scaler/unit
            4: dlms.AccessMode.READ,         # status
            5: dlms.AccessMode.READ,         # capture_time
        }
    }
)
# Set the capture time (6-tuple: year/month/day/hour/minute/second)
ext_energy.capture_time = (2026, 8, 19, 12, 0, 0)

# Parameter object: readable and writable
param = dlms.Data(
    "0.0.1.1.0.255",
    access={dlms.Authentication.NONE: {2: dlms.AccessMode.READ_WRITE}}
)
param.value = 42

# Logical device name LDN: read-only
ldn = dlms.Data(
    "0.0.42.0.0.255",
    access={dlms.Authentication.NONE: {2: dlms.AccessMode.READ}}
)
ldn.value = b"SN12345"

# ------------------ HDLC link-layer configuration ------------------
hdlc = dlms.IecHdlcSetup(
    "0.0.22.0.0.255",
    commSpeed=BAUD,          # Write the actual baud rate value directly
    windowSizeRx=1,
    windowSizeTx=1,
    maxInfoLenTx=128,
    maxInfoLenRx=128,
    timeout=120,             # Idle timeout (seconds)
    deviceAddr=SERVER_ADDR,  # Consistent with the derivation rule of the client server_address
)

# ------------------ Association object (None authentication) ------------------
assoc = dlms.AssociationLogicalName("0.0.40.0.1.255")
assoc.auth_mechanism = "None"
assoc.clientSAP = CLIENT_SAP
assoc.objects = [energy, voltage, param, ldn, hdlc, ext_energy]
assoc.context = dlms.DLMSContext(
    maxSendPduSize=128,
    maxReceivePduSize=128,
    # Including SET so clients can write; remove SET if read-only
    conformance=Conformance.GET | Conformance.SET,
)

# ============================ Server ============================
server = dlms.Server(serial_number=SERIAL_NUM, flag_id=FLAG_ID)
for obj in [energy, voltage, param, ldn, hdlc, ext_energy, assoc]:
    server.add_object(obj)

# SerialConnection: the C layer drives the UART; the server listens and replies automatically
serial_conn = dlms.SerialConnection(
    uart_port=UART_PORT,
    hdlc_setup=hdlc,
    flowcontrol=0,
    interface_type=dlms.InterfaceType.HDLC,  # Must be HDLC (same as the client)
    use_logical_name=True,
)

server.add_connection(serial_conn)
server.run()   # Non-blocking; connections are monitored in background threads
print("[Server] DLMS server running on UART{} @ {} baud".format(UART_PORT, BAUD))
print("[Server] Serial num={}, Server addr={} (serial%10000+1000), Client SAP=0x{:02X}".format(
    SERIAL_NUM, SERVER_ADDR, CLIENT_SAP))
print("[Server] Objects: energy(1.0.1.8.0.255) voltage(1.0.32.7.0.255) param(0.0.1.1.0.255)")

# ============================ Main loop ============================
# Simulate periodic meter sampling and update the register values (clients can read the changing voltage)
try:
    seq = 0
    while True:
        seq += 1
        v = 228 + (seq % 7)          # 230/229/... fluctuation, simulating real sampling
        voltage.value = v
        print("[Server] sample: voltage={} V".format(v))
        utime.sleep(5)
except KeyboardInterrupt:
    server.stop()
    print("[Server] stopped")


```

---

### Organizing Objects into Modules

Group by subsystem (energy, security, network, prepayment, etc.) for easy conditional compilation. If a board type does not support prepayment, simply omit the `setup_prepayment_objects()` call and the related objects never enter `add_object()`. No other part of the startup sequence needs to change.

---

### Multiple Connections

The server supports up to **8** simultaneous connections, each running in its own thread. SN and LN associations can coexist on the same server:

- One `SerialConnection` serves LN clients with `use_logical_name=True`
- Another `SerialConnection` serves SN clients with `use_logical_name=False` (on a different UART port)
- One `MobileConnection` can run alongside both

Each connection owns its UART exclusively. Two `SerialConnection` (or `GenericConnection`) instances **cannot share** the same UART port number.

---

### Event Codes and Event Logs

`server.set_event_code()` connects the C-layer internal event code tracking to two Python objects, so event code changes detected by the C layer are automatically reflected in the objects without polling on the Python side.

```python
import dlms

event_code = dlms.Data("0.0.96.11.0.255")
event_code.value = 0

event_log = dlms.ProfileGeneric(
    "0.0.99.98.0.255",
    capture_objects=[(clock, 2, 0), (event_code, 2, 0)],
    profile_entries=200,
)

server.set_event_code(event_code, event_log)
```

After startup, when `event_code.value` is written and the value changes, the server automatically captures one line into `event_log`:

```python
event_code.value = 255  # "power fail" — automatically captured into event_log
```

`server.set_event_code()` **must** be called before `server.run()`; calling it afterwards has no effect.

---

### RegisterMonitor and Background Monitoring

After `server.run()` starts, the server creates a background monitoring thread that wakes once per second to check all `RegisterMonitor` thresholds. When a threshold is triggered, the corresponding `ScriptTable` action is executed.

If the application updates the value of a monitored register and wants the threshold checked immediately (without waiting up to 1 second), it can call `server.monitor()`:

```python
energy_reg.value = read_energy_sensor()
server.monitor()  # Check immediately; execute the ScriptTable action if a threshold is triggered
```

- `server.monitor()` returns the number of connections checked
- A `RuntimeError` is thrown if monitoring returns an error
- It can be called safely from the main application thread and runs concurrently with the background monitoring thread

## Client

`dlms.Client` provides a synchronous interface for reading attributes, writing attributes and invoking methods on a remote DLMS/COSEM server. It supports all the same connection types as the server side: serial, optical and cellular. All client methods throw `RuntimeError` when communication fails, so production code should wrap the calls in `try/except`.

---

### Client and Server Addresses

A DLMS session is identified by a pair of addresses: the **client address** and the **server address**.

The **client address** is the DLMS SAP, which must match the `clientSAP` configured on the target server's `AssociationLogicalName`. Common conventional values:

| Value | Corresponding association |
|:--:|----------|
| `16` (`0x10`) | Public (no authentication) association |
| `18` (`0x12`) | High (challenge-response) authentication association |
| `1` | HighGMac (AES-GCM) association |

Any consistent value is acceptable; the above merely matches the defaults of common DLMS test tools.

The **server address** is derived from the device serial number. For HDLC connections (serial and optical), the formula is `serial % 10000 + 1000`. The helper function `dlms.hdlc_server_address(serial)` performs this calculation:

```python
import dlms

addr = dlms.hdlc_server_address(12345)  # Serial number 12345 → server address 3345
```

The same formula applies to cellular relay connections: the relay server uses the HDLC server address embedded in the frame to route packets to the correct device.

---

### Constructing a Client

`Client` constructor parameters:

| Parameter | Type | Default | Description |
|------|------|--------|------|
| `client_address` | `int` | `16` | DLMS SAP |
| `server_address` | `int` | `1` | HDLC server address |
| `authentication` | `int` | `Authentication.NONE` | Authentication level constant |
| `password` | `str` / `None` | `None` | Password for Low or High authentication; not needed for HighGMac |
| `use_logical_name` | `bool` | `True` | `True`=LN referencing, `False`=SN referencing |
| `system_title` | `bytes` / `None` | `None` | 8-byte client system title (required for HighGMac) |
| `authentication_key` | `bytes` / `None` | `None` | GAK (required for HighGMac) |
| `block_cipher_key` | `bytes` / `None` | `None` | GUEK (required for HighGMac) |
| `security` | `int` | `0` | `SecurityPolicy` value (required for HighGMac) |

**Public (no authentication) client**

```python
import dlms

client = dlms.Client(
    client_address=16,
    server_address=dlms.hdlc_server_address(12345),
)
```

**HighGMac client**

```python
import dlms

client = dlms.Client(
    client_address=1,
    server_address=dlms.hdlc_server_address(12345),
    authentication=dlms.Authentication.HIGH_GMAC,
    system_title=b'GRX00001',
    authentication_key=b'\xD0\xD1\xD2\xD3\xD4\xD5\xD6\xD7\xD8\xD9\xDA\xDB\xDC\xDD\xDE\xDF',
    block_cipher_key=b'\x00\x01\x02\x03\x04\x05\x06\x07\x08\x09\x0A\x0B\x0C\x0D\x0E\x0F',
    security=dlms.SecurityPolicy.AUTHENTICATED_ENCRYPTED,
)
```

---

### Minimal Client Skeleton Example


```python
import dlms
import utime

# ============================ Configuration area ============================
UART_PORT = 2        # UART port used by module B
BAUD      = 9600     # Baud rate; must match the server

# Server-side serial number — must match SERIAL_NUM in the server script!
# Currently configured for Python server mode (CONFIG_DLMS_BUILTIN_SERVER disabled),
# the server address is set by dlms.set_serial_number(12345):
#   server_address = 12345 % 10000 + 1000 = 3345
SERVER_SERIAL = 12345

CLIENT_ADDR = 0x10   # 16, must match the clientSAP of the server association object
# Server address = serial number % 10000 + 1000
#   Python server (CONFIG_DLMS_BUILTIN_SERVER disabled, current):
#     12345 -> 2345 + 1000 = 3345   ← use this
#   Built-in C server (CONFIG_DLMS_BUILTIN_SERVER=y):
#     123456 -> 3456 + 1000 = 4456  (hardcoded in C, cannot be changed from Python)
SERVER_ADDR = dlms.hdlc_server_address(SERVER_SERIAL)
AUTH        = dlms.Authentication.NONE

# Logical names of the demo objects
LN_ENERGY  = "1.0.1.8.0.255"    # Energy register (writable)
LN_VOLTAGE = "1.0.32.7.0.255"   # Voltage register (read-only)
LN_PARAM   = "0.0.1.1.0.255"    # Parameter Data (writable)
LN_ext_energy = "1.0.1.8.1.255"
# ================================================================

# ------------------ HDLC link-layer configuration (must match the server) ------------------
hdlc = dlms.IecHdlcSetup(
    "0.0.22.0.0.255",
    commSpeed=BAUD,
    windowSizeRx=1,
    windowSizeTx=1,
    maxInfoLenTx=128,
    maxInfoLenRx=128,
    timeout=120,
    deviceAddr=0x10,
)

serial_conn = dlms.SerialConnection(
    uart_port=UART_PORT,
    hdlc_setup=hdlc,
    flowcontrol=0,
    interface_type=dlms.InterfaceType.HDLC,  # Must be HDLC
    use_logical_name=True,
)

client = dlms.Client(
    client_address=CLIENT_ADDR,
    server_address=SERVER_ADDR,
    authentication=AUTH,
    use_logical_name=True,
)


def read_attr(ln, attr):
    """Read a single attribute; returns None and prints the error on failure."""
    try:
        val = client.read(ln, attr)
        print("[Read ] {} attr{} = {}".format(ln, attr, val))
        return val
    except Exception as e:
        print("[Read ] {} attr{} FAILED: {}".format(ln, attr, e))
        return None


def write_attr(ln, attr, value):
    """Write a single attribute; returns whether it succeeded."""
    try:
        client.write(ln, attr, value)
        print("[Write] {} attr{} = {} OK".format(ln, attr, value))
        return True
    except Exception as e:
        print("[Write] {} attr{} = {} FAILED: {}".format(ln, attr, value, e))
        return False


def run_once():
    """One test round: read all objects -> write energy -> read back to verify."""
    print("-" * 50)

    # 1) Read (simple mode: logical name + attribute number)
    voltage = read_attr(LN_VOLTAGE, 2)      # Voltage register value
    read_attr(LN_ENERGY, 2)                 # Energy register value
    read_attr(LN_ENERGY, 3)                 # scaler/unit
    read_attr(LN_PARAM, 2)                  # Parameter

    # 2) Write the energy register (attribute 2 value)
    new_energy = (voltage or 0) + 1000      # Demo: build a value based on the voltage read
    write_attr(LN_ENERGY, 2, new_energy)
    write_attr(LN_ext_energy, 2, new_energy)
    # 3) Write the parameter object
    write_attr(LN_PARAM, 2, 100)

    # 4) Read-back verification
    read_attr(LN_ENERGY, 2)
    read_attr(LN_PARAM, 2)


def main():
    print("[Client] Connecting to server via UART{} @ {} baud ...".format(UART_PORT, BAUD))
    print("[Client] client_addr=0x{:02X}, server_addr={}".format(CLIENT_ADDR, SERVER_ADDR))

    while True:
        try:
            client.connect(serial_conn)     # Blocks until association (AARQ/AARE) completes
            print("[Client] connected & associated!")
            run_once()
            break
        except Exception as e:
            print("[Client] connect/run failed: {}".format(e))
            utime.sleep(3)

    try:
        while True:
            utime.sleep(10)
            read_attr(LN_VOLTAGE, 2)        # Periodically read the voltage sampled by the server
            read_attr(LN_ENERGY, 2)
    except KeyboardInterrupt:
        pass
    finally:
        try:
            client.disconnect()
            print("[Client] disconnected")
        except Exception:
            pass


main()

```

**Session state attributes**

| Attribute | Description |
|------|------|
| `client.connected` | `True` after the physical transport is open |
| `client.associated` | `True` after the AARQ/AARE handshake succeeds and the DLMS session is active |
| `client.currentAssociation` | The `AssociationLogicalName` object of the currently active session; `None` when not connected, usable to inspect the negotiated conformance block and PDU size |

`client.disconnect()` sends RLRQ (release request), waits for RLRE, then closes the physical transport.

---

### Read and Write Operations

All read and write methods are synchronous: they block until the server responds or throw `RuntimeError`.

#### Reading a Single Attribute

```python
import dlms

clock = dlms.Clock("0.0.1.0.0.255")
t = client.read(clock, clock.idx('time'))  # Read attribute 2 (time)
print("Time: {}-{:02d}-{:02d} {:02d}:{:02d}:{:02d}".format(*t))
```

Using `obj.idx('attr_name')` instead of a bare integer makes the intent clear and readable.

#### Batch Reads

Passing `None` as the attribute index reads all persistent attributes in a single request:

```python
reg = dlms.Register("1.0.1.8.0.255", 0, scaler=-3)
client.read(reg, None)  # Read value and scaler
print("Energy: {} Wh".format(reg.value * (10 ** reg.scaler)))
```

#### Writing a Single Attribute

```python
client.write(clock, clock.idx('time_zone'), 60)  # Set UTC+1
```

#### Batch Writes

Passing `None` writes back to the server all attributes currently stored on the object:

```python
clock.time_zone = 120
client.write(clock, None)
```

#### Method Invocation

```python
client.method(disconnect_ctl, 1)         # Invoke remote_disconnect (method 1)
client.method(clock, 6, 30)              # shift_time(30 seconds)
```

#### Multi-attribute Batch Reads

`read_multiple` sends a single Get-Request-With-List and returns a list of values in the input order:

```python
objs = [(clock, clock.idx('time')), (reg, reg.idx('value'))]
vals = client.read_multiple(objs)
print("Time: {}, Energy: {}".format(vals[0], vals[1]))
```

---

### Reading Load Profiles

`client.read_profile(profile, start_index, count)` reads buffer rows from a `ProfileGeneric` object. The return value is a list of rows, where each row is itself a list whose elements match the declared `capture_objects`.

```python
import dlms

profile = dlms.ProfileGeneric(
    "1.0.99.1.0.255",
    capture_objects=[(clock, 2, 0), (reg, 2, 0)],
)

# Read rows 1–10
rows = client.read_profile(profile, start_index=1, count=10)
for row in rows:
    timestamp, energy = row[0], row[1]
    print("{}: {} Wh".format(timestamp, energy))

# Read all available rows
all_rows = client.read_profile(profile, start_index=1, count=0)
```

---

### Association View Discovery

When the target server is unknown or its object list may change (such as during debugging or interoperability testing), the client can query the server's association view instead of constructing objects locally.

#### `get_object_info()`

Retrieve the association view, returning a list of `(class_id, version, logical_name_str)` tuples:

```python
info = client.get_object_info()
for class_id, version, ln in info:
    print("class={:3d}  ver={}  ln={}".format(class_id, version, ln))
```

#### `get_objects()`

Perform an association view query, returning a list of live, typed DLMS objects. Class IDs not implemented in the `dlms` module are silently skipped.

```python
objects = client.get_objects()
print("Association contains {} objects".format(len(objects)))

# Find the first Clock and populate it
for obj in objects:
    if isinstance(obj, dlms.Clock):
        client.read(obj)  # Batch-read all persistent attributes
        print("Clock {}  time={}".format(obj.logical_name, obj.time))
        break
```

`get_objects()` performs one network round trip, so it should be called once per session and the result reused.

---

### Cellular Relay Client

When the server sits behind CGNAT and uses `relay_tcp_setup`, the client also connects through the relay. The relay identifies the target device by the HDLC server address embedded in the frame, so the client side needs no special configuration apart from using the correct server address:

```python
import dlms

relay_tcp = dlms.TcpUdpSetup("0.0.25.0.0.254", port=4060)
relay_tcp.ip_reference = ipv4_setup  # ipv4_setup.ipAddress = relay server IP

mobile = dlms.MobileConnection(
    tcp_udp_setup=dlms.TcpUdpSetup("0.0.25.0.0.255", port=4059),
    gprs_setup=gprs,
    gsm_diag=gsm,
    recv_buffer=bytearray(4096),
    relay_tcp_setup=relay_tcp,
)

client = dlms.Client(
    client_address=16,
    server_address=dlms.hdlc_server_address(12345),
)
client.connect(mobile)
value = client.read(reg, reg.idx('value'))
client.disconnect()
```

The relay maps frames to registered devices using the formula `serial % 10000 + 1000`. Two devices whose serial numbers are congruent modulo 10000 will collide; avoid this when assigning serial numbers.

## Persistence

The DLMS server on an embedded device must preserve object state across power cycles and restarts. The `dlms` module provides `BinarySerializer` as the primary persistence mechanism, along with `JsonSerializer` and a customizable `Serializer` base class.

---

### BinarySerializer

Each DLMS object is stored as a separate binary file whose name comes from the OBIS code (such as `1.1.33.25.0.255.bin`). The directory must be created in advance.

```python
import dlms

ser = dlms.BinarySerializer("/usr/dlms")
```

**Core methods**

| Method | Description |
|------|------|
| `ser.save_all(server)` | Serialize all registered objects on the server |
| `ser.load_all(server)` | Restore all objects; silently skipped when the `.bin` file does not exist (safe on first startup) |
| `ser.save(obj)` | Save a single object |
| `ser.load(obj)` | Restore a single object |
| `ser.get_size(server)` | Returns the total number of bytes occupied by saved files (without modifying files) |

**Typical startup flow**

```python
import dlms

# Create objects
reg   = dlms.Register("1.0.1.8.0.255", 0, scaler=-3)
clock = dlms.Clock("0.0.1.0.0.255")

server = dlms.Server(serial_number=12345, flag_id="GRX")
server.add_object(reg)
server.add_object(clock)

# Restore persisted state (no effect on first startup)
ser = dlms.BinarySerializer("/usr/dlms")
ser.load_all(server)

# Start the server
dlms.set_serial_number(12345)
dlms.set_flag_id("GRX")
server.run()
```

---

### Serialization Rules

`BinarySerializer` decides what to serialize based on attribute flags. Use `obj.attrs()` to see which attributes will actually be saved:

```python
reg = dlms.Register("1.0.1.8.0.255", 0)
for index, name in reg.attrs():
    print("attr {}: {}".format(index, name))
```

**Flags excluded automatically:**

| Flag | Description |
|------|------|
| `AttributeFlag.VOLATILE` | Attributes that change continuously (such as `Clock.time`, `GsmDiagnostic.status`) are excluded automatically |
| `AttributeFlag.COMPLEX` | Structured attributes (such as `ProfileGeneric.buffer`) are excluded automatically and require custom persistence |
| Read-only attributes | Such as Unit/Scaler; also excluded automatically |

---

### Ignoring Specific Attributes

`ser.ignore()` excludes specific attributes from serialization. Exclusion can be per class (all instances) or per instance.

```python
import dlms

ser = dlms.BinarySerializer("/usr/dlms")

# Skip the buffer attribute (attribute 2) for all ProfileGeneric objects
ser.ignore(dlms.ProfileGeneric, 2)

# Skip scaler/unit (attribute 3) for a specific Register
ser.ignore(my_special_reg, 3)
```

---

### ProfileGeneric Buffer Persistence

`ProfileGeneric.buffer` is excluded automatically because it is marked COMPLEX. Recommended pattern: append to a file when a new row is captured rather than serializing the whole buffer at once.

```python
import dlms
import utime

BUFFER_PATH = "/usr/dlms/1.0.99.1.0.255.buf"

def _encode_row(ts, energy):
    return "{},{}\n".format(ts, energy).encode()

def on_capture(profile, event):
    if event.index == 2:  # capture
        with open(BUFFER_PATH, "ab") as f:
            f.write(_encode_row(utime.time(), energy_reg.value))
    return True
```

Restore `entries_in_use` at startup by counting lines:

```python
def _count_entries(path):
    count = 0
    try:
        with open(path, "rb") as f:
            while f.readline():
                count += 1
    except OSError:
        pass  # The file does not exist yet
    return count
```

> **Note**: never load an entire large buffer file into a Python list to count or iterate it. Read it line by line, otherwise you may exhaust the heap.

---

### JsonSerializer

`JsonSerializer` is defined in `dlms_serializer.py` and stores data in JSON format, which is convenient for debugging and inspection.

```python
from dlms_serializer import JsonSerializer

ser = JsonSerializer("/usr/dlms")
ser.save_all(server)
```

**Limitation:** binary attributes (security keys, OCTET STRING, etc.) cannot be represented losslessly in standard JSON. Use `BinarySerializer` in production and restrict `JsonSerializer` to development and testing.

---

### Custom Serializers

You can subclass the `Serializer` base class to implement a custom backend (EEPROM, SD card, etc.).

```python
from dlms_serializer import Serializer

class EepromSerializer(Serializer):
    def save_all(self, server):
        for obj in server.object_registry:
            self.save(obj)

    def load_all(self, server):
        for obj in server.object_registry:
            self.load(obj)

    def save(self, obj):
        for index, name in obj.attrs():
            if self._is_ignored(obj, index):
                continue
            value = getattr(obj, name)
            self._dev.write(obj.logical_name, index, value)

    def load(self, obj):
        for index, name in obj.attrs():
            if self._is_ignored(obj, index):
                continue
            value = self._dev.read(obj.logical_name, index)
            if value is not None:
                setattr(obj, name, value)

    def _is_ignored(self, obj, index):
        for target, attr in self._ignored:
            if attr == index and (target is type(obj) or target is obj):
                return True
        return False
```

---

### File System Paths and Storage

| Path | Description |
|------|------|
| `/usr/` | Internal flash, always available; suitable for configuration and small object state |
| `/bak/` | Backup partition managed by the FOTA/OTA toolchain; **must not be written** |
| `/ext/` | SPI NOR flash (requires hardware support and enabling through QPyCOM) |
| `/sd/` | SD card, mounted at runtime |

The directory must be created before the first save:

```python
import uos

def _ensure_dirs():
    for path in ("/usr/dlms",):
        try:
            uos.mkdir(path)
        except OSError:
            pass  # Already exists

_ensure_dirs()
```

#### Mounting an SD Card (SPI, EC600N/EC800N series)

```python
import uos

cdev = uos.VfsFat(1, 0, 4, 1)  # SPI port 1, mode 0, 13 MHz, CS=GPIO1
uos.mount(cdev, '/sd')

with open('/sd/test.txt', 'w+') as f:
    f.write('hello')
uos.listdir('/sd')
```

#### Mounting an SD Card (SDIO, EC600U/EC200U/EC200A series)

```python
from uos import VfsSd
import uos

udev = VfsSd("sd_fs")
uos.mount(udev, '/sd')
udev.set_det(udev.GPIO10, 0)  # Optional: configure the card detect pin

with open('/sd/dlms/lp.jsonl', 'a') as f:
    f.write('[1714000000,12345]\n')
```

> **Capacity warning:** `/usr/` is the internal flash file system, shared with all application files and firmware scripts. Saving a large number of COSEM objects (especially ProfileGeneric logs) may exhaust the space. External storage is recommended.

## DLMS UDP Router

Purpose and CGNAT traversal

Cellular modules are assigned private IP addresses by the operator's CGNAT, so a head-end system cannot initiate inbound connections to the device's IP. The DLMS UDP router solves this as a rendezvous point with a public IP:

- The device initiates an **outbound** UDP connection to the router and registers itself
- The head-end system connects to a separate port on the router
- The router inspects the HDLC destination address embedded in the frame and forwards datagrams between the head end and the device

---

### Architecture and Address Mapping

The router listens on two separate UDP sockets:

| Socket | Default port | Connecting party | Purpose |
|--------|:--------:|--------|------|
| Board socket | `4059` | DLMS server devices | Device registration, device→client replies |
| Client socket | `4060` | Head end/DLMS clients | Client→device requests |

**Device registration:** the device sends `BOARD:<serial>\n` as its first UDP datagram to port 4059. For example, a device with serial number `METER-12345` sends:

```
BOARD:METER-12345\n
```

The router extracts the numeric part of the serial number (removing non-numeric characters) and then computes the HDLC destination address:

```
address = (numeric_serial % 10000) + 1000
```

The numeric part of `METER-12345` is `12345`, so `(12345 % 10000) + 1000 = 3345`. The valid address range is 1000–10999.

**Routing client datagrams:** when a datagram arrives on port 4060, the router parses the HDLC destination address in the frame header, looks up the matching registered device, and forwards the datagram to that device's UDP endpoint.

**Address collisions:** two devices whose serial numbers are congruent modulo 10000 (such as `12345` and `22345`) are assigned the same HDLC address. The router logs a warning and forwards traffic to the most recently registered device. Make sure the last four digits of all deployed serial numbers are unique.

---

### Running the Router

The router is a standalone Python 3.8+ package located in `dlms_udp_router/`.

```bash
# Run locally
cd dlms_udp_router
python -m pip install .
dlms-udp-router --host 0.0.0.0 --board-port 4059 --client-port 4060 --log-level INFO

# Docker
cd dlms_udp_router/docker
docker compose up --build

# systemd (Linux server)
sudo cp dlms_udp_router/etc/dlms_udp_router.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now dlms_udp_router.service
```

**Environment variable configuration**

| Variable | Default | Description |
|------|--------|------|
| `ROUTER_HOST` | `0.0.0.0` | Bind address |
| `ROUTER_BOARD_PORT` | `4059` | Device registration UDP port |
| `ROUTER_CLIENT_PORT` | `4060` | DLMS client UDP port |
| `ROUTER_LOG_LEVEL` | `INFO` | Log level |
| `ROUTER_SYSLOG_HOST` | (none) | Remote syslog host (UDP) |
| `ROUTER_SYSLOG_PORT` | (none) | Remote syslog port |

---

### Device-side Configuration

The device registers with the router through the `relay_tcp_setup` parameter of `MobileConnection`. `relay_tcp_setup` points to the router's board port (4059).

```python
import dlms

SERIAL    = 12345678
RELAY_IP  = "203.0.113.10"  # Public IP of the router server
RELAY_PORT = 4059            # Device registration port

tcp_udp = dlms.TcpUdpSetup("0.0.25.0.0.255", port=4059)

relay_setup = dlms.TcpUdpSetup("0.0.25.0.0.254", port=RELAY_PORT)
relay_setup.ipReference = ipv4_obj  # ipv4_obj.ipAddress = RELAY_IP

gprs     = dlms.GprsSetup("0.0.2.0.0.255")
gsm      = dlms.GsmDiagnostic("0.0.25.6.0.255")
recv_buf = bytearray(4096)

mobile = dlms.MobileConnection(
    tcp_udp_setup=tcp_udp,
    gprs_setup=gprs,
    gsm_diag=gsm,
    recv_buffer=recv_buf,
    relay_tcp_setup=relay_setup,
)
mobile.on_connected    = lambda: print("relay: connected")
mobile.on_disconnected = lambda: print("relay: disconnected")
server.add_connection(mobile)
```

After `server.run()` starts, the runtime automatically sends the `BOARD:<serial>\n` registration datagram on every (re)connection.

**Active push**

In relay mode, the device can actively push frames to the currently connected client:

```python
mobile.send(raw_dlms_frame_bytes)
```

Used for `PushSetup` notifications. A `RuntimeError` is thrown if the relay connection is not active.

---

### Client-side Usage

The router is transparent to standard DLMS/HDLC traffic. The client sends normal HDLC request frames to the router's client port (4060); the router reads the HDLC destination address in the frame and forwards it to the matching device.

#### Computing the Destination HDLC Address

```python
import dlms

BOARD_SERIAL = 12345678
server_address = dlms.hdlc_server_address(BOARD_SERIAL % 10000)
```

#### QuecPython Client over the Relay

```python
import dlms

BOARD_SERIAL = 12345678
RELAY_IP     = "203.0.113.10"
CLIENT_PORT  = 4060

tcp_udp = dlms.TcpUdpSetup("0.0.25.0.0.255", port=4060)
relay   = dlms.TcpUdpSetup("0.0.25.0.0.254", port=CLIENT_PORT)
relay.ipReference = ipv4_obj  # ipv4_obj.ipAddress = RELAY_IP

gprs     = dlms.GprsSetup("0.0.2.0.0.255")
gsm      = dlms.GsmDiagnostic("0.0.25.6.0.255")
recv_buf = bytearray(4096)

mobile = dlms.MobileConnection(
    tcp_udp_setup=tcp_udp,
    gprs_setup=gprs,
    gsm_diag=gsm,
    recv_buffer=recv_buf,
    relay_tcp_setup=relay,
)

client = dlms.Client(
    client_address=16,
    server_address=dlms.hdlc_server_address(BOARD_SERIAL % 10000),
    conn=mobile,
)
```

#### PC/Head-end Client

Any standard DLMS client library (such as Gurux DLMS.Net, gurux-dlms-python) can work with the relay. Point the transport at the router's public IP and client port (4060). The HDLC destination address in outbound frames must equal `(BOARD_SERIAL % 10000) + 1000`.

> **Firewall note:** make sure UDP ports 4059 and 4060 on the router server are open, allowing both inbound (from devices and clients) and outbound (reply) traffic.


## Best Practices

---

### Memory Management

Memory is the most constrained resource on QuecPython development boards, typically with only 200–400 KB of heap available.

**Pre-allocate receive buffers.** `MobileConnection` requires a `recv_buffer` bytearray passed to the constructor. Allocate it once and never create it repeatedly:

```python
recv_buf = bytearray(4096)  # Allocated at module level, before any thread starts
mobile = dlms.MobileConnection(
    tcp_udp_setup=tcp_udp,
    gprs_setup=gprs,
    gsm_diag=gsm,
    recv_buffer=recv_buf,
)
```

Avoid allocating `bytearray` objects inside callbacks or loops; repeated allocation fragments the heap and may cause `MemoryError` during long-running operation.

**Call `deinit()` on objects that hold C-side timers.** The following classes allocate background resources and must be explicitly released when the server shuts down or the object is no longer needed: `ProfileGeneric`, `PushSetup`, `ActivityCalendar`, `ScriptTable`, `SingleActionSchedule`. Failing to call `deinit()` leaks timers and prevents a clean restart.

**Persist state with `BinarySerializer`** rather than in-memory structures. Large dictionaries, historical reading lists or complete `ProfileGeneric` buffers should be kept on the file system rather than in the Python heap. Read the data needed for a request on demand (see the line-by-line pattern in section 9.4).

**Never load the entire capture buffer into a Python list.** Even a moderate 1440-entry load profile may exceed the available heap if deserialized all at once. In `on_before_read`, stream it line by line from the file.

---

### Security Hardening

**Change all default keys before deployment.** The runtime initializes cryptographic keys to known test values. Devices using these defaults can be read or controlled by anyone who knows them. Keys that must be changed:

- **GMAC_GUEK** — Global Unicast Encryption Key (encrypts data)
- **GMAC_GAK** — Global Authentication Key (authenticates frames)
- **GMAC_KEK** — Key Encryption Key (protects key-update wrapping)

Set them on the `SecuritySetup` object:

```python
security_setup.global_unicast_encryption_key = bytes.fromhex("YOUR_32_HEX_CHARS_GUEK")
security_setup.global_authentication_key     = bytes.fromhex("YOUR_32_HEX_CHARS_GAK")
```

The KEK is passed to the runtime once at startup through `dlms.set_kek()`.

**Store the KEK in protected storage.** The KEK is the most sensitive key because it wraps all other keys during key updates. It **must not** appear as a string literal in `config.py`. Use a Quectel protected flash partition or a hardware secure element. At minimum, store it in a partition file that is inaccessible in USB mass storage mode.

**Use HighGMac authentication for connections carrying real metering data.** `AuthenticationLevel.HIGH_GMAC` provides mutual cryptographic authentication and per-frame replay protection. Lower authentication levels (NONE, LOW) should be reserved for read-only diagnostic associations whose object lists are strictly limited.

**Restrict unauthenticated access to the smallest object set.** Any `AssociationLogicalName` with `auth_mechanism = 'None'` is publicly readable without credentials. Its access dictionary should expose at most a few identification objects (such as clock, firmware version). **Never** include writable or security-related objects in an unauthenticated association.

---

### Thread Safety

`SerialConnection` and `MobileConnection` run their I/O loops in C-managed background threads. Event handlers registered on COSEM objects are called from those threads. The main Python thread runs the application loop at the same time. This creates shared-state risks.

**Keep event handlers short and non-blocking.** A blocking event handler (sleep, waiting on a lock, a slow file system write) delays the connection thread and may cause client timeouts. If significant work must be done in response to an event, set a flag and handle it in the main loop:

```python
_capture_pending = [False]

def on_before_action_capture(profile, event):
    if event.index == 2:
        _capture_pending[0] = True
    return True

# In the main application loop:
while True:
    if _capture_pending[0]:
        _capture_pending[0] = False
        # ... handle the slow work here ...
    utime.sleep_ms(100)
```

**Protect shared state with a lock when both the handler and the main loop write to the same object.** MicroPython's `_thread.allocate_lock()` provides a simple mutex:

```python
import _thread

_lock = _thread.allocate_lock()
_shared_value = [0]

def on_before_write(obj, event):
    with _lock:
        _shared_value[0] = event.value
    return True

# In the main loop:
with _lock:
    v = _shared_value[0]
```

**Yield the CPU with `utime.sleep_ms(0)` in tight loops.** The MicroPython scheduler is cooperative for Python threads. A main loop iteration that does not yield for more than a few milliseconds can starve the connection thread. Insert `utime.sleep_ms(0)` (or a small positive value) in any tight polling loop.

---

### Connection Reliability

**Respond to disconnections through `on_disconnected`.** Every connection class exposes an `on_disconnected` callback. Register a handler that at least logs the event and optionally restarts the affected connection or triggers a modem reset:

```python
def _on_disconnected():
    print("connection lost; scheduling reconnect")
    _reconnect_pending[0] = True

mobile.on_disconnected = _on_disconnected
```

**Set `inactivity_timeout` on `IecHdlcSetup` to detect silent disconnections.** A client that disappears without sending a DISC frame leaves the server waiting indefinitely. Setting a non-zero `inactivity_timeout` (seconds) makes the runtime close and reopen the connection after the specified period without traffic:

```python
hdlc = dlms.IecHdlcSetup(
    "0.0.22.0.0.255",
    commSpeed=9600,
    deviceAddr=0x10,
    inactivity_timeout=120,  # Close after 2 minutes of silence
)
```

**Monitor `GsmDiagnostic.status` to check the cellular link.** Call `gsm_diag.update()` periodically in the main loop and check `gsm_diag.status`. A value of `1` (HOME_NETWORK) or `5` (ROAMING) means registration is active; other values mean the device is unreachable:

```python
import utime

STATUS_REGISTERED = (1, 5)  # HOME_NETWORK, ROAMING

while True:
    gsm_diag.update()
    if gsm_diag.status not in STATUS_REGISTERED:
        print("network lost; status={}".format(gsm_diag.status))
        # Wait for re-registration before attempting to reconnect
    utime.sleep_ms(60000)  # Check every 60 seconds
```

---

### Testing Without Hardware

End-to-end testing of DLMS server logic usually requires a physical development board and a DLMS client probe. `GenericConnection` provides an alternative: because its transport is entirely Python-driven, a loopback can be built within a single Python process, exercising the request-response cycle without any hardware.

The pattern is to create a server with a `GenericConnection` and a client, wiring the `on_send` and `on_receive` hooks back into `process_msg` in opposite directions:

```python
import dlms

# Minimal server
hdlc = dlms.IecHdlcSetup("0.0.22.0.0.255")
conn = dlms.GenericConnection(
    interface_type=dlms.InterfaceType.HDLC,
    hdlc_setup=hdlc,
)
server = dlms.Server(serial=99999, use_logical_name=True)
data_obj = dlms.Data("1.0.1.8.0.255")
data_obj.value = 42
server.add_object(data_obj)
server.add_connection(conn)
conn.connect()
server.run()

# A client that feeds frames directly into process_msg
client = dlms.Client(
    client_address=16,
    server_address=dlms.hdlc_server_address(99999),
    conn=conn,
)

def loopback_send(data):
    resp = conn.process_msg(data)
    if resp:
        conn.process_msg(resp)  # Feed the response back

client.on_send = loopback_send
client.connect()
value = client.read(data_obj, 2)  # Read attribute 2
print(value)                       # 42
client.disconnect()
```

This technique is very useful for validating attribute access control rules, confirming that `on_before_read` / `on_before_write` handlers return the right values, and checking serialization round trips — all on the Python side of a PC.

**Client methods** (`connect`, `read`, `write`, `action`) are synchronous and throw `RuntimeError` on failure. In production code, always wrap them in `try/except` blocks so disconnections or unexpected responses are handled gracefully instead of crashing the calling thread.

---

### Code Organization

Large deployments benefit from splitting the application into focused modules rather than keeping all code in `main.py`. The `server_example/objects/` directory demonstrates an effective layout:

```
config.py
    All deployment-specific constants: OBIS addresses, numeric serial numbers, APNs, cryptographic keys, port numbers.
    This is the only place that differs between firmware builds for different boards or customers.

objects/data_objects.py
    Data, Register and ExtendedRegister instances and their initial values.

objects/profile_objects.py
    ProfileGeneric instances, capture object lists, buffer persistence helpers.

objects/security_objects.py
    SecuritySetup, AssociationLogicalName, AssociationShortName, access dictionaries.

objects/connection_objects.py
    IecHdlcSetup、TcpUdpSetup、GprsSetup、MobileConnection、SerialConnection。

main.py
    Imports all of the above modules, calls server.add_object() and server.add_connection(),
    calls server.run(), then enters the application loop.
```

**Create storage directories at startup.** Never assume `/usr/dlms/` or `/sd/dlms/` already exists. Calling a helper once during startup, before instantiating any serializer, prevents an `OSError` on the first write:

```python
import uos

DIRS = ["/usr/dlms", "/usr/dlms/objects"]

def _ensure_dirs():
    for path in DIRS:
        try:
            uos.mkdir(path)
        except OSError:
            pass  # Already exists

_ensure_dirs()
```

**Keep `config.py` free of logic.** Configuration constants should be simple assignments. If a value must be computed (such as deriving the HDLC address from the serial number), compute it once — at import time if it is cheap, otherwise in an `init()` function called by `main.py`. Avoid conditional logic in `config.py` that depends on runtime state; that logic belongs in `main.py` or the relevant module.

## Glossary



**APDU (Application Protocol Data Unit)** — The topmost PDU in the DLMS stack. An APDU carries a COSEM service request or response and is passed to the transport layer for framing.



**Association** — A logical session established between a DLMS client and server. Each association has a negotiated authentication level, cipher suite and conformance bit set. In the `dlms` module, associations are represented by `AssociationLogicalName` (LN referencing) and `AssociationShortName` (SN referencing) objects.


**Authentication** — The process of verifying the identity of a connecting client. The `dlms` module supports levels ranging from `NONE` (open access) to `HIGH_GMAC` (AES-GCM mutual authentication). See Chapter 5.


**BinarySerializer** — A `dlms` serialization helper that saves COSEM object attribute state to binary files on the device file system and restores it. Attributes marked `AttributeFlag.COMPLEX` (such as `ProfileGeneric.buffer`) are excluded. See Chapter 9.


**CGNAT (Carrier-Grade NAT)** — A network address translation layer operated by mobile carriers that assigns private IP addresses to cellular devices, preventing devices from accepting direct inbound TCP connections. The DLMS UDP router provides a relay to work around this limitation. See Chapter 10.


**COSEM (Companion Specification for Energy Metering)** — The data model part of the IEC 62056 standard, defining the interface class catalog and its attributes. Each Python class in the `dlms` module corresponds to one COSEM interface class.

**Default behaviour** — The handling automatically performed by the server's C layer when no event handler intercepts a request. For GET requests this means serializing the current attribute value; for ACTION requests it means dispatching the built-in method implementation. Event handlers can observe or replace the default behaviour. See Chapter 4.

**DLMS (Device Language Message Specification)** — The protocol part of the IEC 62056 standard, defining how COSEM objects are serialized into APDUs and how APDUs are transported. "DLMS" commonly refers informally to the combined DLMS/COSEM standard.


**DLMSEvent** — The context object passed to every event handler. It carries the attribute or method index of the current request, the selector type, selector parameters and the action flag. See section 4.1.

**GAK (Global Authentication Key)** — A 16- or 32-byte AES key used to compute the GMAC authentication tag of DLMS frames in HighGMac security mode. Must be identical on the server and the client.


**GenericConnection** — A `dlms` connection class whose transport I/O loop is written in Python. The caller opens the physical channel, passes the received bytes to `process_msg()`, and writes the returned bytes back to the channel. Used for UART, SPI, MQTT, G3-PLC and hardware-free unit testing. See sections 6.4 and 11.5.

**GUEK (Global Unicast Encryption Key)** — A 16- or 32-byte AES key used to encrypt DLMS APDUs in HighGMac security mode. Sometimes written GMAC_GUEK. Must be identical on the server and the client.

**HDLC (High-Level Data Link Control)** — The data link framing layer used by DLMS over serial transports (RS-232, RS-485, optical port). It provides addressing, framing and flow control. The HDLC server address is derived from the device serial number by `dlms.hdlc_server_address()`.


**HighGMac** — The highest authentication level in the `dlms` module (`Authentication.HIGH_GMAC`). It uses AES-GCM to provide per-frame authentication and optional encryption. Requires a `SecuritySetup` object configured with `guek` and `gak` keys. See section 5.2.


**IEC 62056** — The international standard series for DLMS/COSEM. The Blue Book (IEC 62056-62) defines COSEM interface classes; the Green Book (IEC 62056-5-3) defines security; the Yellow Book covers conformance.


**Interface class** — The COSEM term for an object type. Each interface class has a numeric identifier (class ID) and defines a fixed set of attributes and methods. For example, `Register` is interface class 3 and `Clock` is interface class 8.


**Invocation counter** — A monotonically increasing 32-bit integer included in every GMAC-protected frame. The server rejects frames whose counter is not greater than the last accepted value, preventing replay attacks. The counter must be persisted across power cycles and restarts. See section 5.3.

**KEK (Key Encryption Key)** — The master key used to wrap (encrypt) GUEK and GAK during key updates. Set through `dlms.set_kek()` before starting the server. It must be stored in the device's protected storage. See section 5.4.


**LN referencing** — An addressing mode in which COSEM attributes are identified by OBIS code and attribute index. Used by `AssociationLogicalName`. This is the default mode in the `dlms` module.

**MobileConnection** — A `dlms` connection class that manages a C-driven cellular UDP socket. It supports direct mode (inbound UDP from any client) and relay mode (outbound registration with the DLMS UDP router). It requires a pre-allocated `recv_buffer`. See sections 6.3 and 10.4.

---

**OBIS code** — A six-group numeric identifier `A.B.C.D.E.F` that uniquely identifies a COSEM object instance on the device. Every `dlms` object constructor accepts an OBIS string as its first argument.

**PDU (Protocol Data Unit)** — A structured data unit at a particular protocol layer. It is an APDU at the DLMS application layer and an HDLC frame at the HDLC layer.

**ProfileGeneric** — COSEM interface class 7. The standard object for storing historical time-series data (load profiles, event logs). Its `buffer` attribute is marked COMPLEX and must be persisted separately from `BinarySerializer`. See sections 3.6 and 9.4.
**QuecPython** — The MicroPython 1.13 runtime embedded in Quectel cellular modules. The `dlms` module is a compiled C extension of that runtime.

**SAP (Service Access Point)** — A numeric identifier of a logical device or client in a DLMS system. The standard management client SAP is 16. The mapping from SAP to logical device is stored in `SapAssignment`.

**SecuritySetup** — COSEM interface class 64. It holds the cryptographic keys, security policy and system titles of one security context. Each association that uses HighGMac requires a SecuritySetup object. See section 5.3.

**SN referencing** — An alternative COSEM addressing mode that uses 16-bit short names instead of OBIS codes. Used by `AssociationShortName`. It is less common in modern deployments, where LN referencing is preferred.

**System title** — The 8-byte identifier of a DLMS entity, used as part of the GCM initialization vector. The usual format is a 3-byte ASCII flag identifier followed by a 5-byte serial number. Stored in `SecuritySetup.server_system_title` and `client_system_title`.

**WRAPPER** — A thin framing layer used to carry DLMS APDUs over UDP or TCP (IEC 62056-47). Unlike HDLC, it adds no addressing; routing is handled by the IP layer. Selected through `InterfaceType.WRAPPER` on `GenericConnection`.
