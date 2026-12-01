# poc - Intercom Service

This library is connected to the Bernardi intercom platform, and can only be used with firmware that supports PoC.

The module models that support PoC are as follows:

| Series   | Model                                                        |
| :----- | :----------------------------------------------------------- |
| EC600M | EC600MCN_LA, EC600MCN_LE, EC600MCN_LF, EC600MEU_LA, EC600MLA_LA |
| EC800M | EC800MCN_LA, EC800MCN_LE                                     |
| EC600U | EC600UEU_AB                                                  |
| EC800G | EC800GCN_LD                                                  |

> 💡 **Tips**
> - For non-commercial testing, please contact Quectel sales ( li.bao@quectel.com ) to apply for a Bernardi **chip platform** test account.
> - For commercial applications, please follow the business process.

Visit the [GitHub repository](https://github.com/QuecPython/solution-POC/tree/EC600MCNLE-Demo) to obtain the [sample code](https://github.com/QuecPython/solution-POC/tree/EC600MCNLE-Demo/code), [usage instructions](https://github.com/QuecPython/solution-POC/blob/EC600MCNLE-Demo/README.zh.md) and [applicable firmware](https://github.com/QuecPython/solution-POC/releases/).


## Import the `poc` Module

**Example**

```python
import poc
```

## Initialization

### `poc.init(init_cb)`

This method initializes poc.

**Parameter**

- `init_cb` - Initialization callback function, fun type. It is used to notify the user whether PoC is initialized successfully.
  Function prototype: `init_cb(msg)`.
  - `msg` indicates the initialization result.
    - `1` - Initialization is successful;
    - `0` - Initialization fails.

**Example**

```python
def init_cb(msg):
    if msg:
        print("poc init successfully.")
    else:
        print("poc init failed.")

poc.init(init_cb)
```

### `poc.get_init_status()`

This method gets the initialization status.

**Return Value**

- `1` - Initialized;
- `0` - Not initialized.

## Parameter Setting

### `poc.set_solution(solution)`

This method sets the solution name.

**Parameter**

- `solution` - Solution name, str type.
  The solution name records the specific name of this solution and can be defined by the user.

**Return Value**

- `0` - Successful;
- Others - Failed.

### `poc.set_solution_version(version)`

This method sets the solution version number.

**Parameter**

- `version` - Solution version number, str type.
  The solution version number records the version of this solution and can be defined by the user.

**Return Value**

- `0`- Successful;
- Others - Failed.

### `poc.set_productInfo(productInfo)`

This method sets the product information.

**Parameter**

- `productInfo` - Product information, str type.
  The product information records the specific information of the intercom product and can be defined by the user.

**Return Value**

- `0`- Successful;
- Others - Failed.

### `poc.set_manufacturer(manufacturer)`

This method sets the manufacturer information.

**Parameter**

- `manufacturer` - Manufacturer information, str type.
  The manufacturer information records the manufacturer of the intercom solution and can be defined by the user.

**Return Value**

- `0` - Successful;
- Others - Failed.

### `poc.set_notify_mode(value)`

This method sets the notification mode.

**Parameter**

- `value` - Notification mode to be set, int type.
  - `0` - VOICE;
  - `1` - TTS.

**Return Value**

- `0` - Successful;
- `-1` - Failed.

### `poc.set_ptt_status(status)`

This method sets the PTT status.

**Parameter**

- `status` - The status value of PTT to be set, int type.

**Return Value**

- `0` - Successful;
- `-1` - Failed.

### `poc.speak_mode(mode)`

This method sets/queries the voice processing mode.

#### Set the Mode

**Parameter**

- `mode` - Voice processing mode to be set, int type.
  - `0` - Processed by the user;
  - `1` - Processed by the callback.

**Return Value**

- `0` - Successful;
- `-1` - Failed.

#### Query the Mode

**Parameter**

None.

**Return Value**

The currently set voice processing mode.
- `0` - Processed by the user;
- `1` - Processed by the callback.

### `poc.log(value)`

This method enables/disables the log.

**Parameter**

- `value` - Log mode to be set, int type.
  - `0` - Disable the log;
  - `1` - Enable the log.

**Return Value**

None.

### `poc.change_logininfo(account, pwd)`

This method updates the login information.

**Parameter**

- `account` - User login account, str type;
- `pwd` - User login password, str type.

**Return Value**

- `0` - Successful;
- `-1` - Failed.

## Parameter Query

### `poc.member_getbyid(uid)`

This method queries the user information.

**Parameter**

- `uid` - ID of the user to be queried, int type.
  If it is `0`, the information of the current user is queried.

**Return Value**

List: `[uid, user_name, online_sta, index]`
- `uid` - ID of the user to be queried, int type;
- `user_name` - Name of the user to be queried, str type;
- `online_sta` - Online status of the user to be queried, int type;
  - `1` - Online;
  - `2` - Offline;
  - `3` - Online and in a group.
- `index` - Index number of the user to be queried, int type.

### `poc.get_loginstate()`

This method queries the online status of the current user.

**Return Value**

- `1` - Online;
- `2` - Offline;
- `3` - Online and in a group.

### `poc.get_logininfo()`

This method gets the login information.

**Return Value**

Tuple: `(account, pwd)`
- `account` - User login account, str type;
- `pwd` - User login password, str type.

### `poc.get_version()`

This method gets the version information of the intercom platform.

**Return Value**

The obtained version information, str type.

### `poc.ptt_cfg()`

This method gets the PTT button information that the user uses to make a call.

**Return Value**

List: `[key_type, gpio_num, level]`
- `key_type` - Button type of the PTT button, int type;
  - `1` - Normal GPIO button;
  - `2` - Keyboard button.
- `gpio_num` - GPIO pin number of the PTT button, int type;
- `level` - Level status of the pin of the PTT button, int type.
  - `0` - Low level;
  - `1` - High level.

### `poc.current_zone_time(zone)`

This method gets the current time of a certain time zone.

**Parameter**

- `zone` - Time zone for which the time is obtained, int type.

**Return Value**

Tuple: `(year, month, day, hour, minute, second, millisecond, zone)`
- `year` - Year;
- `month` - Month;
- `day` - Day;
- `hour` - Hour;
- `minute` - Minute;
- `second` - Second;
- `millisecond` - Millisecond;
- `zone` - Time zone of the queried time.

### `poc.send_ping()`

This method sends a ping request.

**Return Value**

- `0` - Successful;
- Others - Failed.

## Log In to the Intercom Platform

### `poc.login(login_cb)`

This method logs in to the intercom platform.

**Parameter**

- `login_cb` - Login status callback function, fun type. It is used to notify the user whether the login to the intercom platform is successful.
  Function prototype: `login_cb(msg)`.
  - `msg` indicates the login result.
    - `1` - Logged in;
    - `0` - Not logged in.

**Return Value**

- `0` - Successful;
- Less than `0` - Failed.

## Log Out of the Intercom Platform

### `poc.logout()`

This method logs out of the intercom platform.

**Return Value**

- `0` - Successful;
- Others - Failed.

## Call

### `poc.speak(ctrl)`

This method calls users in the group.

**Parameter**

- `ctrl` - Controls the call behavior within the group.
  - `1` - Call;
  - `0` - Quit the call.

**Return Value**

- `0` - Successful;
- Others - Failed.

### `poc.calluser(uid, cb)`

This method calls a specified user.

**Parameter**

- `uid` - ID of the other party, int type.
- `cb` - Single call callback, fun type.
  Function prototype: `cb(msg)`.
  - `msg` indicates whether the call to the specified user is successful.
    - `1` - The call is successful;
    - `0` - The call fails.

**Return Value**

- `0` - Successful;
- Others - Failed.

## Group Management

### `poc.jiongroup(gid)`

This method makes the device join a group.

**Parameter**

- `gid` - Group ID, int type.

**Return Value**

- `0` - Successful;
- Others - Failed.

### `poc.leavegroup()`

This method makes the device leave the current group.

**Return Value**

- `0` - Successful;
- Others - Failed.

### `poc.get_groupcount()`

This method gets the number of groups.

**Return Value**

The number of groups, int type.

### `poc.get_grouplist(index_begin, count)`

This method queries the group information.

**Parameter**

- `index_begin` - Start index of the query, int type;
- `count` - Number of items to be queried, int type.

**Return Value**

- `-1` - Failed;
- Tuple - Successful, defined as: `(gid, group_name, group_type, index)`
  - `gid` - ID of the group to be queried, int type;
  - `group_name` - Name of the group to be queried, str type;
  - `group_type` - Type of the group to be queried, str type;
  - `index` - Index number of the group to be queried, int type.

### `poc.group_getbyindex(index)`

This method queries the group information by index.

**Parameter**

- `index` - Index number of the group to be queried, int type.

**Return Value**

List: `[gid, group_name, group_type, index]`
- `gid` - ID of the group to be queried, int type;
- `group_name` - Name of the group to be queried, str type;
- `group_type` - Type of the group to be queried, str type;
- `index` - Index number of the group to be queried, int type.

### `poc.group_getbyid(gid)`

This method queries the group information by group ID.

**Parameter**

- `gid` - Group ID, int type.
  If it is `0`, the information of the current group is queried.

**Return Value**

List: `[gid, group_name, group_type, index]`
- `gid` - ID of the group to be queried, int type;
- `group_name` - Name of the group to be queried, str type;
- `group_type` - Type of the group to be queried, str type;
- `index` - Index number of the group to be queried, int type.

### `poc.get_membercount(gid)`

This method queries the number of members in a group.

**Parameter**

- `gid` - Group ID, int type.

**Return Value**

The number of members, int type.

### `poc.get_memberlist(gid, index_begin, count)`

This method gets the list of members in a group.

**Parameter**

- `gid` - Group ID, int type;
- `index_begin` - Start index of the query, int type;
- `count` - Number of items to be queried, int type.

**Return Value**

- `-1`- Failed;
- Tuple - Successful, defined as: `(uid, user_name, online_sta, priority, index)`
  - `uid` - ID of the user in the group, int type;
  - `user_name` - Name of the user in the group, str type;
  - `online_sta` - Online status of the user in the group, int type.
    - `1` - Online;
    - `2` - Offline;
    - `3` - Online and in a group.
  - `priority` - Call priority of the user in the group, int type.
  - `index` - Index number of the user, int type.

## Audio Playback Management

### `poc.get_audiostate()`

This method gets the current audio status.

**Return Value**

- `0` - Idle;
- `1` - Call starts;
- `2` - Calling;
- `3` - Call stops;
- `4` - Answering starts;
- `5` - Answering;
- `6` - Answering stops;
- `7` - TTS playback starts;
- `8` - TTS playback stops;
- `9` - Tone playback starts;
- `10` - Tone playback stops;
- `11` - Recording starts;
- `12` - Recording ends.

### `poc.set_tts_enable(enable)`

This method enables TTS.

**Parameter**

- `enable` - Whether to enable TTS, int type.
  - `1`: Enable;
  - `0`: Disable.

**Return Value**

- `0` - Successful;
- `-1` - Failed.

### `poc.play_tts(tts_str, interrupt)`

This method plays TTS.

**Parameter**

- `tts_str` - TTS content to be played, str type.
- `interrupt` - Whether the current TTS playback can be interrupted, int type.
  - `1`: Interrupt the current TTS playback;
  - `0`: Do not interrupt the current TTS playback.

**Return Value**

- `0` - Successful;
- Others - Failed.

### `poc.set_vol(type, vol)`

This method sets the volume.

**Parameter**

- `type` - Type of the volume to be set, int type.
  - 0 - VOICE;
  - 1 - TTS;
  - 2-  TONE.
- `vol` - Volume, int type.

**Return Value**

- `0` - Successful;
- `-1` - Failed.

### `poc.get_vol(type)`

This method gets the volume.

**Parameter**

- `type` - Type of the volume to be obtained, int type.
  - 0 - VOICE;
  - 1 - TTS;
  - 2-  TONE.

**Return Value**

The volume, int type.

## Callback Registration

### `poc.register_join_group_cb(cb)`

This method registers the group joining callback.

**Parameter**

- `cb` - Group joining callback. The trigger sources include active joining and passive joining, fun type. It is used to notify the user whether the device joins the group successfully.
  Function prototype: `cb(msg)`.
  - `msg` is a list: `[group_name, gid]`.
    - `group_name` - Name of the current group;
    - `gid` - ID of the current group.

### `poc.register_audio_cb(poc_audio_cb)`

This method registers the audio callback.

**Parameter**

- `poc_audio_cb` - Audio callback, fun type. It is used to notify the user of the current audio information.
  Function prototype: `poc_audio_cb(msg)`.
  - `msg` is a list: `[state, uid, name, flag]`.
    - `state` - Current voice status: listening/speaking/TTS/TONE;
    - `uid` - ID of the current operating user, which is 0 for speaking/TTS/TONE;
    - `name` - Name of the current operating user, which is NULL for speaking/TTS/TONE;
    - `flag` - If state is BND_LISTEN_START, a flag of `1` indicates that the local device can interrupt the speech of the other party, and a flag of `0` indicates that it cannot.

### `poc.register_listupdate_cb(poc_listupdate_cb)`

This method registers the data update callback.

**Parameter**

- `poc_listupdate_cb` - Callback function for data changes, fun type. It is used to notify the user of the current data changes.
  Function prototype: `poc_listupdate_cb(msg)`.
  - `msg` indicates the object whose list changes.
    - `1` - The group list changes;
    - `2` - The member list changes.

### `poc.register_upgrade_cb(cb)`

This method registers the upgrade callback.

**Parameter**

- `cb` - Upgrade callback function, fun type. It is used to notify the user whether an upgrade is required.
  Function prototype: `cb(msg)`.
  - `msg` indicates whether an upgrade is required.
    - `1` - Upgrade is required;
    - `0` - Upgrade is not required.

### `poc.register_cell_location_change_cb(cb)`

This method registers the location information change callback.

**Parameter**

- `cb` - Location information change callback, fun type. It is used to notify the user that the location information has changed.
  Function prototype: `cb(msg)`.
  - `msg` is a list: `[location_switch, report_rate]`.
    - `location_switch` - Status of the location switch, int type;
    - `report_rate` - Reporting rate, int type.

### `poc.register_error_cb(cb)`

This method registers the exception error information callback.

**Parameter**

- `cb` - Exception error information callback, fun type. It is used to notify the user of exception errors.
  Function prototype: `cb(info)`.
  - `info` is the exception error information.

### `poc.register_recv_report_sos_ack_cb(cb)`

This method registers the SOS acknowledgement callback.

**Parameter**

- `cb` - SOS acknowledgement callback, fun type. It is used to notify the user of the acknowledgement result of the SOS request.
  Function prototype: `cb(result)`.
  - `result` is the acknowledgement result.
    - `0` - Successful;
    - Others - Failed.

### `poc.register_recv_report_sos_ack_timeout_cb(cb)`

This method registers the SOS timeout callback.

**Parameter**

- `cb` - SOS timeout callback, fun type. It is used to notify the user of the SOS request reply timeout.
  Function prototype: `cb(msg)`.
  - `msg` is the timeout information.

### `poc.register_recv_sos_alarm_cb(cb)`

This method registers the SOS alarm callback.

**Parameter**

- `cb` - SOS alarm callback, fun type. It is used to notify the user that a certain user is sending an SOS request.
  Function prototype: `cb(msg)`.
  - `msg` is a list: `[uid, uuid, lon, lat, gid]`.
    - `uid` - User ID, that is, the ID of the requester, int type;
    - `uuid` - Unique SOS identifier, int type;
    - `lon` - Longitude, double type;
    - `lat` - Latitude, double type;
    - `gid` - Group ID, that is, the group the requester is currently in, int type.

### `poc.register_recv_sos_info_cb(cb)`

This method registers the SOS request information callback.

**Parameter**

- `cb` - SOS request information callback, fun type. It is used to notify the user of the sent SOS request information.
  Function prototype: `cb(msg)`.
  - `msg` is a list: `[name, timestamp, lon, lat]`.
    - `name` - Requester name, str type;
    - `timestamp` - Request time, in timestamp format, str type;
    - `lon` - Longitude, double type;
    - `lat` - Latitude, double type.

### `poc.register_request_invite_ack_cb(cb)`

This method registers the invite request callback.

**Parameter**

- `cb` - Invite request callback, fun type. It is used to notify the user of the result of the invite request.
  Function prototype: `cb(msg)`.
  - `msg` is a list: `[invite_id, result, invites, invites_count, reason]`.
    - `invite_id` - Invite ID, used to uniquely identify an invite request, int type;
    - `result` - Invite result, int type;
      - `0` - Rejected normally;
      - `1` - Invite accepted;
      - `2` - Do not disturb.
    - `invites` - An array containing multiple invite IDs;
    - `invites_count` - Number of elements in the invites array, int type;
    - `reason` - Rejection reason of the other party, int type.
      - `2` - Not supported by the other party;
      - `1` - The other party is speaking, or the other party does not allow being called, etc.

### `poc.register_sos_status_cb(cb)`

This method registers the SOS status change callback.

**Parameter**

- `cb` - SOS status change callback, fun type. It is used to notify the user of the SOS status.
  Function prototype: `cb(state)`.
  - `state` is the SOS status.
    - `0` - Successful;
    - `1` - Error;
    - `2` - Timeout;
    - `3` - SOS request is not enabled.

### `poc.register_recv_broadcast_info_cb(cb)`

This method registers the broadcast information callback.

**Parameter**

- `cb` - Broadcast information callback, fun type. It is used to broadcast TTS information.
  Function prototype: `cb(msg)`.
  - `msg` is a list: `[flag, tts]`.
    - `flag` - Controls the broadcast, int type;
      - `1` - Start the broadcast;
      - `0` - Stop the broadcast.
    - `tts` - TTS information to be broadcast, str type.

### `poc.register_recv_enclosure_alarm_cb(cb)`

This method registers the receive alarm callback.

**Parameter**

- `cb` - Receive alarm callback, fun type. It is used to notify the user of the alarm information.
  Function prototype: `cb(msg)`.
  - `msg` is a list: `[alarm, tips]`.
    - `alarm` - Alarm type, int type;
      - `1` - Out of bounds;
      - `0` - Removed.
    - `tips` - Alarm prompt information, str type.

## SOS Function & Location Information

### `poc.sos_start(lon, lat)`

This method starts the SOS function. It is applicable to the domestic Bernardi platform.

**Parameter**

- `lon` - Longitude, double type;
- `lat` - Latitude, double type.

**Return Value**

- `0` - Successful;
- `-1` - Failed.

### `poc.report_sos(lon, lat, time, alt, speed, dirang)`

This method sends an SOS. It is applicable to overseas Bernardi platforms and domestic and overseas management platforms.

**Parameter**

- `lon` - Longitude, double type;
- `lat` - Latitude, double type;
- `time` - Time, str type;
- `alt` - Altitude, double type;
- `speed` - Speed, double type;
- `dirang`- Direction, double type.

**Return Value**

- `0` - Successful;
- `-1` - Internal error;
- `-2` - SOS is sent too frequently.

### `poc.query_sos_map(w, h, lon, lat)`

This method queries the SOS map.

**Parameter**

- `w` - Width, int type;
- `h` - Height, int type;
- `lon` - Longitude, double type;
- `lat` - Latitude, double type.

**Return Value**

- `0` - Successful;
- `-1` - Failed.

### `poc.send_gpsinfo(lon, lat, time, alt, speed, dirang)`

This method sends the positioning information.

**Parameter**

- `lon` - Longitude, double type;
- `lat` - Latitude, double type;
- `time` - Positioning time, including (year, month, day, hour, minute, second, millisecond), str type;
- `alt` - Altitude, double type;
- `speed` - Speed, double type;
- `dirang`- Direction, double type.

**Return Value**

- `0` - Successful;
- `-1` - Failed.

### `poc.request_lbs_info(w, h, lon, lat)`

This method requests the location information.

**Parameter**

- `w` - Width, int type;
- `h` - Height, int type;
- `lon` - Longitude, double type;
- `lat` - Latitude, double type.

**Return Value**

- `0` - Successful;
- `-1` - Failed.
