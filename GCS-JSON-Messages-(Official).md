_This is the official GCS documentation for the JSON messages used by GCS._


Format for the messages to be accepted by GCS

1. All messages shall be in proper and valid JSON.
2. All messages shall be identified by a "type" and an "id" field.
3. All messages shall contain the required information for the message type.
4. All messages shall contain a unique identification number (the "id" field). Each subsequent message ID shall be larger than the last message's ID. (More about this at the end)
5. All messages shall contain a "vehicleID" field, specifying the source vehicle (the Vehicle the message was sent from). This is so that replies may be sent to the correct vehicle.

Messages not conforming to the spec will be discarded, and the sender will be notified of bad input.

------

NOTE: As of now, the messages are assumed to come from a known sender, as such, the vehicle does not need to send any additional information about its type after the initial connection message. This information should be tracked by the GCS.  

NOTE: This formatting guide is a work in progress and is subject to change. Please check back regularly for updates.

# Message types
## From GCS -> Vehicles

### Start message formatting:
```
{  
    type: 'start',
    jobType: // job type. Must be a job that the vehicle is capable of accepting  
}
```
- Start shall require an `ack` response
- Vehicle shall perform necessary start sequence
- jobType is a string of the job type that it will be performing (ex. quickScan, detailedSearch, etc.)
- Set to "active" in mission but will not do anything until a task is assigned with a mission message


### Mission message formatting:
```
{
    type: 'addMission',
    missionInfo:  
    {  
        // changes based on vehicle type  
    }
}
```
- Mission shall require an `ack` response
- For multirotor, missionInfo will contain:
   - VTOL vehicles/quick search types: a point (lat, lon), inner radius, outer radius
   - quadcopters/detailed search: a point (lat, lon)
- More information needed for the other teams


### Pause message formatting:
```
{
    type: 'pause'
}
```
- Pause shall require an `ack` response


### Resume message formatting:
```
{
    type: 'resume'
}
```
- Resume shall require an `ack` response


### Stop message formatting:
```
{
    type: 'stop'
}
```
- Stop shall require an `ack` response
- Vehicle shall perform the necessary mission stop sequence
- More specifically, this should 'deactivate' the current mission for the vehicle
   - Vehicles are still considered to be active in the mission (even if they have completed their assigned tasks) until this message is sent.
- Note that the vehicle should continue to send `update` information to the GCS


## From Vehicle -> GCS

### Update message formatting:
```
{
    type: 'update',
    jobType: // string with the active jop type,
    lat: // latitude,
    lon: // longitude,
    status: // see comments,
    heading: // OPT, vehicle heading,
    battery: // OPT, battery level,
    errorMessage: // OPT, error message if in error state
}
```
- Send information to GCS about the vehicle's vehicle status
- The status shall be one of the following:
   - 'ready'   : Mission not active, and not performing any tasks
   - 'error'   : An error occurred. Vehicle is in an error state
   - 'waiting' : Mission active, but there are no active tasks
   - 'running' : Mission active, and actively performing assigned tasks
- Battery must be a number 0 <= N <= 1
- If a vehicle fails to send an update message in 20 seconds, the GCS will consider it "dead" and will reassign its task to another vehicle.
   - If the vehicle reconnects after this grace period, the GCS will send it a `stop` message


### POI message formatting:
```
{  
    type: 'POI',  
    lat: // latitude,  
    lon: // longitude  
}
```
- POIs shall require an `ack` response and will be continued to be sent until acknowledged


### Complete message formatting:
```
{  
   type: 'complete'  
}
```
- Complete shall require an `ack` response and will be continued to be sent until acknowledged
- Used to indicate that the vehicle has finished its current task and is awaiting new instruction


### Connection message:
```
{
    type: 'connect',  
    vehicleType: // vehicle type,  
    jobsAvailable: // [] list of all the possible jobs that the vehicle can accept  
}
```
- Connection shall require an `ack` response.
- Used to indicate that the vehicle is seeking to connect to the GCS
   - This is used for dynamic connection to the GCS so that vehicles are automatically added to GCS
- jobsAvailable will tell the GCS all the different tasks that the vehicle can accept
   - In many cases, this should only be a list with a single item


## Other message types

### Acknowledgement messages
```
{  
    type: 'ack',  
    ackType: // type of message received being acknowledged  
    ackID: // ID of message being acknowledged
}  
```
- Used to acknowledge a reply request
- Must respond with the type AND ID of message being ack'ed. This is so that the sender knows what message was ack'ed


### Error messages
```
{  
    type: 'badMessage',  
    error: // string describing error from parsing original message   
}
```
- Used to tell sender that message was in bad format/unreadable
- Since the message could not be read, there may not be any information as to what the type of the original message was. For this reason, when a badMessage is sent, the following should happen:
   1. Log an error on the vehicles (potentially with the last ~10 messages sent)
   2. Log an error on the GCS with the original message text
   3. Tell the user that a communication error happened that it could not recover from

This may help with diagnosing whether the error happened to data errors in transmission, or if the device sent an invalid message.

------
## Sample Mission Op (with multirotor)
1. GCS sends each vehicle with a quickscan role a start message.
   The vehicle type is "multirotor-quick"
2. Vehicles will send update messages as they move
3. Any point of interest detected will send a POI message
4. Detailed search vehicles are assigned POIs as they are generated
   The vehicle type is "multirotor-detail"
5. A complete message is received from quick and detailed vehicles when their search is completed
   GCS will re-assign quick to detailed by sending start messages with "multirotor-detail"
6. If a detail search vehicle sends a POI message, it is treated as being the target.
   If completed is sent, then the point is assumed to be a false positive, and the vehicle is reassigned.

------
Why does each message have to have a unique identifier?

In an attempt to build for resiliency, each message should be able to be quickly identified as a duplicate, or old message or a brand new message. Specifically, the problem that this would address would be avoiding becoming affected by the spamming of messages by some malicious third party. Even with encrypted messages, it would still be possible for someone to intercept a message and naively resend it over and over, even if they have no way of modifying or reading the messages they are sending. By having a unique identifier, even if a malicious third party attempts to spam messages, they would be unable to change the identifier and a message can quickly be identified as 'old' and discarded.