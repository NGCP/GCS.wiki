_This is the official GCS documentation for the JSON messages used by GCS._

# Message Format

## Message Formatting Requirements

1. All messages must be in valid JSON.
2. All messages must include a `type`, `time`, `id` (unique message identifier), `sid` (source identifier), and `tid` (target identifier) field.
3. All messages must contain the required information for the message type.

_Messages not following requirements will be discarded, and the sender will be notified of bad input._

## What is JSON?
JSON stands for JavaScript Object Notation, and is a map of keys and values turned to a string. See [here](https://www.json.org/) for more information.

## About the Required Fields
There are 4 required fields for all messages: `type`, `id`, `sid` and `tid`. These fields identify the message from all other messages.
- `type : <string>` identifies the message kind.
- `id : <unsigned 32-bit integer>` identifies each message from a particular sender. This makes acknowledging messages easier for everyone.
- `sid : <unsigned 32-bit-integer` is the id of the vehicle that the message is coming from (source id)
- `tid : <unsigned 32-bit integer>` is the id of the vehicle that the message is coming to (target id).
- `time : <unsigned 64-bit integer>` is the number of seconds since the Epoch (Jan 1, 1970 0:00:00 UTC).

## Why Include Time?
In an attempt to build for resiliency, each message should be able to be quickly identified as a duplicate, or old message or a brand new message. Specifically, the problem that this would address would be avoiding becoming affected by the spamming of messages by some malicious third party. Even with encrypted messages, it would still be possible for someone to intercept a message and naively resend it over and over, even if they have no way of modifying or reading the messages they are sending. By having a timestamp inside each message, even if a malicious third party attempts to spam messages, they would be unable to change the timestamp and a message can quickly be identified as 'old' and discarded.

It is important that the time in all messages are sent in terms of GCS time. See the `connect` and `connectionAck` messages to see how the vehicles obtain the GCS time from their own local time, as well as the section below.


## Implementing the Required Fields
`type` is always the variable that defines the type of message being sent/received. The documentation below talks about the different types of messages.

To implement `sid` and `tid`, see the [Table of Vehicle IDs] for a complete list of vehicle ids.

To implement `id`, it is easiest to start with 0 and increment for every different message sent. Most messages will require to be acknowledged, so the `id` should not be incremented until the sent message is acknowledged. Until the message is acknowledged, it is expected for the sender to keep sending the message until an acknowledgement is received.

Implementing the `time` field is the most complex of all the fields. The `time` field must always be in GCS time (for resiliency purposes, see the section above). The vehicle is able to obtain the GCS time by connecting to the GCS. After connecting to the GCS, the GCS will provide the time to the vehicle, which it then can use to create an offset. This offset between the vehicle local time and GCS time can be used to determine GCS time from vehicle time.

----

# Protocol Features

## Acknowledging
This protocol must ensure that all messages are received by the target. To ensure this, the target must acknowledge each message (by sending back an `ack` message) to let the sender know that message has been received. This works in the following way:
1. The sender sends a message to the target.
2. The target receives the message and sends an `ack` message.
3. The sender receives the `ack` message.

This allows both the sender and target know that the other is connected. **All messages (except `ack` and `connectionAck` messages) must be acknowledged with an `ack` message.**

If the target does not acknowledge, or the `ack` message is never received by the sender, then the original message is continuously resent until acknowledged. If the message is not acknowledged in time, the sender and target will disconnect.

The `ack` message does not need to be acknowledged; simply having the original message no longer being resent is sufficient.

## Vehicle Disconnection
Vehicles need to be in constant communication with the GCS; failure to communicate within a certain amount of time will cause the communication to be considered dead. Communication is determined to have happened any time a message is received (since there is no guarantee a message sent is received). If no communication occurs for 20 seconds, the vehicles will disconnect from each other.

_The main way for vehicles to maintain communication is by sending `update` messages at regular intervals and accepting GCS `ack` messages._

Vehicles are expected to be able to enter a safe idle stage whenever the is a lapse in connection with the GCS. If the connection dies, vehicles are expected to have a predefined fail safe procedure to execute.

If a vehicle disconnects from the GCS, the vehicle must connect with the GCS again with the `connect` message. If it attempts to send mission related information or is in a status that indicates that it believes it is still active in a currently running mission, a `stop` message will be sent. This is because we cannot guarantee that a vehicle's status is correct (suppose the vehicle was grounded & rebooted, the vehicle should not take off to resume the mission).

**This should be enforced by both the vehicle platforms and the GCS**

----

# Message types: from GCS to Vehicles

## Start message formatting:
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
**Requires an `ack` message response.**

Vehicle shall perform necessary start sequence. The optional `options` field, if populated, indicates additional vehicle settings for the vehicle. This message sets the vehicle to `active` in the mission, but the vehicle will not do anything until it receives information for the job through the `addMission` message.

All the different `jobType` fields can be found [here](https://github.com/NGCP/GCS/wiki/List-of-Job-Types).

## AddMission message formatting:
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
**Requires an `ack` message response.**

This message specifies information about a job the vehicle must perform. All the different `missionInfo` fields are found [here](https://github.com/NGCP/GCS/wiki/List-of-Job-Types).

## Pause message formatting:
```js
{
    "type": "pause",
    "time": <unsigned 64-bit integer>, // message timestamp
    "sid": <unsigned 32-bit-integer>,  // source vehicle id
    "tid": <unsigned 32-bit-integer>,  // target vehicle id
    "id": <unsigned 32-bit-integer>,   // unique message id
}
```
**Requires an `ack` message response.**

## Resume message formatting:
```js
{
    "type": "resume",
    "time": <unsigned 64-bit integer>, // message timestamp
    "sid": <unsigned 32-bit-integer>,  // source vehicle id
    "tid": <unsigned 32-bit-integer>,  // target vehicle id
    "id": <unsigned 32-bit-integer>,   // unique message id
}
```
**Requires an `ack` message response.**

## Stop message formatting:
```js
{
    "type": "stop",
    "time": <unsigned 64-bit integer>, // message timestamp
    "sid": <unsigned 32-bit-integer>,  // source vehicle id
    "tid": <unsigned 32-bit-integer>,  // target vehicle id
    "id": <unsigned 32-bit-integer>,   // unique message id
}
```
**Requires an `ack` message response.**

Vehicle shall perform the necessary mission stop sequence. More specifically, this should deactivate the current mission for the vehicle. Vehicles are still considered to be active in the mission (even if they have completed their assigned jobs) until this message is sent.

Note that the vehicles should continue to send `update` messages to the GCS.

### ConnectionAck message formatting:
```js
{  
    "type": "connectionAck",
    "time": <unsigned 64-bit integer>, // message timestamp
    "sid": <unsigned 32-bit-integer>,  // source vehicle id
    "tid": <unsigned 32-bit-integer>,  // target vehicle id
    "id": <unsigned 32-bit-integer>,   // unique message id
}
```
**Should not be acknowledged.**

This message indicates to a vehicle that is has successfully been connected, and provides the timestamp (current GCS time) to use in future messages. Serves as a modified version of the `ack` message used specifically for responding to `connect` messages.

The vehicles should use the `time` field as the timestamp to synchronize to, as all future messages are expected to be sent in GCS time. The implementation for this is to create an offset between the local vehicle time and GCS time and use that offset to determine GCS time from vehicle time.

# Message Types: from Vehicle to GCS

## Update message formatting:
```js
{
    "type": "update",
    "time": <unsigned 64-bit integer>, // message timestamp
    "sid": <unsigned 32-bit-integer>,  // source vehicle id
    "tid": <unsigned 32-bit-integer>,  // target vehicle id
    "id": <unsigned 32-bit-integer>,   // unique message id

    "lat": <float>,
    "lng": <float>,
    "status": <string>,
    "alt": <float>,                    // optional
    "heading": <float>,                // optional
    "battery": <float>,                // optional, values from 0 < x <= 1
    "errorMessage": <string>           // optional, sent only if status = error
}
```
**Requires an `ack` message response.**

This message sends vehicle status information to GCS.

The `status` field must be one of the following:
   - `ready`   : Mission not active, and not performing any jobs.
   - `error`   : An error occurred. Vehicle is in an error state.
   - `waiting` : Mission active, but there are no active jobs.
   - `running` : Mission active, and actively performing assigned jobs.
   - `paused`  : Mission active, but vehicle entered paused state.

If the vehicle is in an error state, the `errorMessage` field will have details of the error. The details will be printed in the GCS log.

## Point of Interest (POI) message formatting:
```js
{  
    "type": "poi",
    "time": <unsigned 64-bit integer>, // message timestamp
    "sid": <unsigned 32-bit-integer>,  // source vehicle id
    "tid": <unsigned 32-bit-integer>,  // target vehicle id
    "id": <unsigned 32-bit-integer>,   // unique message id

    "lat": <float>,                    // latitude of point of interest
    "lng": <float>                     // longitude of point of interest
}
```
**Requires an `ack` message response.**

Indicates that an event/detection happened at the given location. The handling of this message will be platform dependent.

## Complete message formatting:
```js
{  
    "type": "complete",
    "time": <unsigned 64-bit integer>, // message timestamp
    "sid": <unsigned 32-bit-integer>,  // source vehicle id
    "tid": <unsigned 32-bit-integer>,  // target vehicle id
    "id": <unsigned 32-bit-integer>,   // unique message id
}
```
**Requires an `ack` message response.**

Used to indicate that the vehicle has finished its current job and is awaiting a new job.

## Connection message formatting:
```js
{
    "type": "connect",
    "time": <unsigned 64-bit integer>, // message timestamp
    "sid": <unsigned 32-bit-integer>,  // source vehicle id
    "tid": <unsigned 32-bit-integer>,  // target vehicle id
    "id": <unsigned 32-bit-integer>,   // unique message id

    jobsAvailable: [
        // list of all the different jobs the vehicle is capable of doing
    ]
}
```
**Requires an `connectionAck` message response.**

This message is sent by a vehicle seeking to connect with the GCS. The `jobsAvailable` field is used to tell the GCS all the different jobs that the vehicle can accept.

**Note**: because the vehicles do not have a reliable access to the current GCS time, the vehicle can simply put their local time in the time. When the GCS sends the `connectionAck` message back, the vehicle is expected to adjust its time to GCS time (either through an offset or actually changing its own time).

# Other message types

## Acknowledgement (ack) message formatting:
```js
{  
    "type": "ack",  
    "time": <unsigned 64-bit integer>, // message timestamp
    "sid": <unsigned 32-bit-integer>,  // source vehicle id
    "tid": <unsigned 32-bit-integer>,  // target vehicle id
    "id": <unsigned 32-bit-integer>,   // unique message id

    "ackid": <unsigned 32-bit-integer> // id of message being acknowledged
}  
```
**Should not be acknowledged.**

Used to acknowledge a message. `ack` messages must respond with the `id` of message that is being acknowledged. This is so that the sender knows what message was acknowledged.

If an `ack` message for a message with a specific `id` is not received, the sender should keep sending the message until the `ack` message is received.

## BadMessage message formatting:
```js
{
    "type": "badMessage",
    "time": <unsigned 64-bit integer>, // message timestamp
    "sid": <unsigned 32-bit-integer>,  // source vehicle id
    "tid": <unsigned 32-bit-integer>,  // target vehicle id
    "id": <unsigned 32-bit-integer>,   // unique message id

    "error": <string>                  // description of error
}
```
**Should not be acknowledged.**

This message is mainly used for debugging and real time diagnostic purposes. This message is used to tell sender that message was in bad format/unreadable.
Since the message could not be read, there may not be any information as to what the type of the original message was. For this reason, when a `badMessage` message is sent, the following should happen:
   1. Log an error on the vehicles (potentially with the last ~10 messages sent).
   2. Log an error on the GCS with the original message text.
   3. Tell the user that a communication error happened that it could not recover from.

This may help with diagnosing whether the error happened to data errors in transmission, or if the device sent an invalid message.

[Table of Vehicle IDs]: https://github.com/NGCP/GCS/wiki/Table-of-Vehicle-IDs

<!-- PUT THIS IN MISSION EXAMPLES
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

-->
