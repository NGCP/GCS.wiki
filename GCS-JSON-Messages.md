_This is the official GCS documentation for the JSON messages used by GCS._

# Message Format

### Message Formatting Requirements

1. All messages must be in valid JSON.
2. All messages must include a `type`, `time`, `id` (unique message identifier), `sid` (source identifier), and `tid` (target identifier) field.
3. All messages must contain the required information for the message type.

_Messages not following requirements will be discarded, and the sender will be notified of bad input._

### What is JSON?
JSON stands for JavaScript Object Notation, and is a map of keys and values turned to a string. See [here](https://www.json.org/) for more information.

### About the Required Fields
There are 4 required fields for all messages: `type`, `id`, `sid` and `tid`. These fields identify the message from all other messages.
- `type : <string>` identifies the message kind.
- `id : <unsigned 32-bit integer>` identifies each message from a particular sender. This makes acknowledging messages easier for everyone.
- `sid : <unsigned 32-bit-integer` is the id of the vehicle that the message is coming from (source id). See the [Table of Vehicle IDs] for a complete list of vehicle ids.
- `tid : <unsigned 32-bit integer>` is the id of the vehicle that the message is coming to (target id). See the [Table of Vehicle IDs] for a complete list of vehicle ids.
- `time : <unsigned 64-bit integer>` is the number of seconds since the Epoch (Jan 1, 1970 @0:00 UTC).

### Why Include Time?
In an attempt to build for resiliency, each message should be able to be quickly identified as a duplicate, or old message or a brand new message. Specifically, the problem that this would address would be avoiding becoming affected by the spamming of messages by some malicious third party. Even with encrypted messages, it would still be possible for someone to intercept a message and naively resend it over and over, even if they have no way of modifying or reading the messages they are sending. By having a timestamp inside each message, even if a malicious third party attempts to spam messages, they would be unable to change the timestamp and a message can quickly be identified as 'old' and discarded.

<!-- TODO: Generating `id` and `time` fields section -->

# Protocol Features

### Acknowledging
This protocol must ensure that all messages are received by the target. To ensure this, the target must acknowledge (ack) each message to let the sender know that message has been received. This works in the following way:
1. The sender sends a message to the target.
2. The target receives the message and sends an `ack` message.
3. The sender receives the `ack` message.

This allows both the sender and target know that the other is connected. **All messages (except `ack` messages) must be acknowledged with an `ack` message.**

If the target does not acknowledge, or the `ack` message is never received by the sender, then the original message is continuously resent until acknowledged. If the message is not acknowledged in time, the sender and target will disconnect.

The `ack` message does not need to be acknowledged; simply having the original message no longer being resent is sufficient.

### Vehicle Disconnection
Vehicles need to be in constant communication with the GCS; failure to communicate within a certain amount of time will cause the communication to be considered dead. Communication is determined to have happened any time a message is received (since there is no guarantee a message sent is received). If no communication occurs for 20 seconds, the vehicles will disconnect from each other.

_The main way for vehicles to maintain communication is by sending `update` messages at regular intervals and accepting GCS `ack` messages._

Vehicles are expected to be able to enter a safe idle stage whenever the is a lapse in connection with the GCS. If the connection dies, vehicles are expected to have a predefined fail safe procedure to execute.

If a vehicle disconnects from the GCS, the vehicle must connect with the GCS again with the `connect` message. If it attempts to send mission related information or is in a status that indicates that it believes it is still active in a currently running mission, a `stop` message will be sent. This is because we cannot guarantee that a vehicle's status is correct (suppose the vehicle was grounded & rebooted, the vehicle should not take off to resume the mission).

**This should be enforced by both the vehicle and the GCS**

# Message types
## From GCS -> Vehicles

### Start message formatting:
```js
{  
    "type": "start",
    "time": <unsigned 64-bit integer>, // message timestamp
    "sid": <unsigned 32-bit-integer>,  // source vehicle id
    "tid": <unsigned 32-bit-integer>,  // target vehicle id
    "id": <unsigned 32-bit-integer>,   // unique message id
    
    "jobType": <string>,               // job to perform
    options: {
        // any other information the vehicle should have before performing the job
    }
}
```
Vehicle shall perform necessary start sequence. The optional `options` field, if populated, indicates additional vehicle settings for the vehicle. This message sets the vehicle to `active` in the mission, but the vehicle will not do anything until it receives information for the job through the `addMission` message.

All the different `jobType` fields can be found [here](https://github.com/NGCP/GCS/wiki/List-of-Job-Types).

### AddMission message formatting:
```js
{
    "type": "addMission",
    "time": <unsigned 64-bit integer>, // message timestamp
    "sid": <unsigned 32-bit-integer>,  // source vehicle id
    "tid": <unsigned 32-bit-integer>,  // target vehicle id
    "id": <unsigned 32-bit-integer>,   // unique message id
    
    "missionInfo": {  
        // information related to specific job
    }
}
```
This message specifies information about a job the vehicle must perform. All the information needed for `missionInfo` are found [here](https://github.com/NGCP/GCS/wiki/List-of-Job-Types).

### Pause message formatting:
```js
{
    "type": "pause",
    "time": <unsigned 64-bit integer>, // message timestamp
    "sid": <unsigned 32-bit-integer>,  // source vehicle id
    "tid": <unsigned 32-bit-integer>,  // target vehicle id
    "id": <unsigned 32-bit-integer>,   // unique message id
}
```

### Resume message formatting:
```js
{
    "type": "resume",
    "time": <unsigned 64-bit integer>, // message timestamp
    "sid": <unsigned 32-bit-integer>,  // source vehicle id
    "tid": <unsigned 32-bit-integer>,  // target vehicle id
    "id": <unsigned 32-bit-integer>,   // unique message id
}
```

### Stop message formatting:
```
{
    "type": "stop",
    "time": <unsigned 64-bit integer>, // message timestamp
    "sid": <unsigned 32-bit-integer>,  // source vehicle id
    "tid": <unsigned 32-bit-integer>,  // target vehicle id
    "id": <unsigned 32-bit-integer>,   // unique message id
}
```
Vehicle shall perform the necessary mission stop sequence. More specifically, this should deactivate the current mission for the vehicle. Vehicles are still considered to be active in the mission (even if they have completed their assigned jobs) until this message is sent.

Note that the vehicles should continue to send `update` messages to the GCS.

### ConnectionAck message formatting:
```
{  
    "type": "connectionAck",
    "time": <unsigned 64-bit integer>, // message timestamp, 
    "sid": <unsigned 32-bit-integer>,  // source vehicle id
    "tid": <unsigned 32-bit-integer>,  // target vehicle id
    "id": <unsigned 32-bit-integer>,   // unique message id
}
```
This message indicates to a vehicle that is has successfully been connected, and provides the timestamp (current GCS time) to use in future messages. Serves as a modified version of the `ack` message used specifically for responding to `connect` messages. The vehicles should use the `time` field as the timestamp to synchronize to.
 
## From Vehicle -> GCS

### Update message formatting:
```
{
    type: 'update',
    time: <timestamp>,
    sid: <sender identifier>,
    tid: <target identifier>,
    id: <unique message identifier>,
    
    lat: // latitude,
    lon: // longitude,
    status: // see comments,
    heading: // OPTIONAL, vehicle heading,
    battery: // OPTIONAL, battery level,
    errorMessage: // OPTIONAL, error message if in error state
}
```
This message send vehicle status information to GCS.

The vehicle status must be one of the following:
   - 'ready'   : Mission not active, and not performing any tasks
   - 'error'   : An error occurred. Vehicle is in an error state
   - 'waiting' : Mission active, but there are no active tasks
   - 'running' : Mission active, and actively performing assigned tasks
   - 'paused'  : Mission active, but vehicle entered paused state 

Not all information in the statuses must be provided; Optional ones may be omitted.

- lat: **double precision floating point number** - the latitude of the vehicle
- lng: **double precision floating point number** - the longitude of the vehicle
- status: **character string** - the current vehicle status
- heading: **null** or **double precision floating point number** - the heading of the vehicle
- battery: **null** or **single precision floating point number** - the battery level. Must be between 0 <= n <= 1
- errorMessage: **null** or **character string** - textual representation of the error

**Update shall require an `ack` response**

### POI message formatting:
```
{  
    type: 'POI',
    time: <timestamp>,
    sid: <sender identifier>,
    tid: <target identifier>,
    id: <unique message identifier>,
    
    lat: // latitude,  
    lon: // longitude  
}
```
Indicates that an event/detection happened at the given location. The handling of this message will be platform dependent.

- lat: **double precision floating point number** - the latitude of the vehicle
- lng: **double precision floating point number** - the longitude of the vehicle

**POI shall require an `ack` response**


### Complete message formatting:
```
{  
    type: 'complete',
    time: <timestamp>,
    sid: <sender identifier>,
    tid: <target identifier>,
    id: <unique message identifier>
}
```
Used to indicate that the vehicle has finished its current task and is awaiting new instruction/task

**Complete shall require an `ack` response**


### Connection message:
```
{
    type: 'connect',
    time: <timestamp>,
    sid: <sender identifier>,
    tid: <target identifier>,
    id: <unique message identifier>,
    
    jobsAvailable: // [] list of all the possible jobs that the vehicle can accept  
}
```
_This message has different behavior from the other messages!_
This message is sent by a vehicle seeking to connect with the GCS. The `jobsAvailable` field is used to tell the GCS all the different tasks that the vehicle can accept (in most cases, this should only be a list with a single item).
**Note**: because the vehicles do not have a reliable access to the current time, the `time` field will be diregarded for the `connect` message. It will be set to the GCS time by the `connectionAck` response.

- jobsAvailable: **character string** - a string representation of a JSON list object of strings.

**Connection shall require a `connectionAck` response**


## Other message types

### Acknowledgement messages
```
{  
    type: 'ack',  
    time: <timestamp>,
    sid: <sender identifier>,
    tid: <target identifier>,
    id: <unique message identifier>,
    
    ackid: // ID of message being acknowledged
}  
```
Used to acknowledge a message. Ack messages must respond with the `id` of message that is being ack'ed. This is so that the sender knows what message was ack'ed. *The `ack` message is never acknowledged*

- ackid: **unsigned 32-bit integer** - the id of the message being acknowledged

### Error messages
```
{  
    type: 'badMessage',      
    time: <timestamp>,
    sid: <sender identifier>,
    tid: <target identifier>,
    id: <unique message identifier>,
    
    error: // string describing error from parsing original message   
}
```
This message is mainly used for debugging and real time diagnostic purposes. This message is used to tell sender that message was in bad format/unreadable.
Since the message could not be read, there may not be any information as to what the type of the original message was. For this reason, when a badMessage is sent, the following should happen:
   1. Log an error on the vehicles (potentially with the last ~10 messages sent)
   2. Log an error on the GCS with the original message text
   3. Tell the user that a communication error happened that it could not recover from

This may help with diagnosing whether the error happened to data errors in transmission, or if the device sent an invalid message.

- error: **character string** - textual description of the error that occurred.

*This message should not expect an acknowledgement*

------
## Sample Mission Op (with multirotor)
1. Users sets up a new mission: the GCS sends each allocated vehicle role a `start` message.
   - The vehicle type is "multirotor-quick" for vehicles allocated to quicksearch
   - The vehicle type is "multirotor-detailed" for vehicles allocated to detailsearch
   - The vehicles are "active" but not running yet.
2. User starts the mission: the GCS sends an `addMission` message
   - The vehicles start running the mission specified
3. Vehicles send update messages as they move
4. Any point of interest detected will send a `POI` message
5. Detailed search vehicles are assigned to POIs as they are generated
   - They are sent `addMission` messages with the POI points
6. A complete message is received from quick and detailed vehicles when their search is completed
7. If a detail search vehicle sends a POI message, it is treated as being the target.
   - If completed is sent, then the point is assumed to be a false positive, and the vehicle is reassigned.