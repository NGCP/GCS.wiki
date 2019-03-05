*These are various examples of how missions are going to flow in chronological order. The purpose of this is to show developers what messages are being sent when and their applications. This supplements the [JSON Messages Documentation]*.

# Table of Contents

- [Notes]
- [UAV ISR search]

# Notes

We will not be including the `time`, `tid`, `sid`, and `id` fields in the JSON message examples. The implementation of these are discussed in the [JSON Messages Documentation].

The previous paragraph said that no example will have the `time` field, but very few examples will have the `time` field. There will be a note under them that explains that field is included, as the purpose of the `time` field in that specific JSON message is different from the normal expected `time` field.

For any acknowledgement messages, we will not be including the `ackid` field. Remember that the `ackid` field will consist of the `id` of the message it is acknowledging.

# UAV takeoff mission

For this example, lets assume that the user wants the UAV to connect to GCS then perform takeoff.

<!-- BEGIN UAV ISR SEARCH TABLE OF JSON MESSAGES -->
<table>
  <tr>
    <th>Messages from GCS</th>
    <th>Message from UAV</th>
  </tr>

  <tr>
    <td></td>
    <td>
<pre lang="js">
{
    "type": "connect",
    "time": &lt;unsigned 64-bit integer&gt;,
    "jobsAvailable": ["takeoff", "isrSearch", "payloadDrop", "land"]
}
</pre>

UAV requests to connect to GCS with the `connect` message

*`jobsAvailable` are the list of missions the UAV is capable of performing.*

*`time` is an unsigned 64-bit integer, not a string. For all messages **except** this one, `time` should be sent in GCS's local time. Since UAV does not have GCS's local time, it can send its own time instead. Note that the GCS will disregard the `time` field. So in reality any number can be put in here, as it will be disregarded. Its purpose of being in this message is because all messages require a `time` field or else it will not be processed by GCS.*
    </td>
  </tr>

  <tr>
    <td>
<pre lang="js">
{
    "type": "connectionAck",
    "time": &lt;unsigned 64-bit integer&gt;
}
</pre>

GCS acknowledges UAV's connection message with a `connectionAck` message.

*`time` is an unsigned 64-bit integer, not a string. UAV can use the time GCS sends it to determine the difference between GCS and UAV time. The difference is then used to obtain the GCS time from UAV time. GCS expects all future messages from UAV to come in GCS time. This is for [resiliency purposes](https://github.com/NGCP/GCS/wiki/GCS-JSON-Messages-(Official)#why-the-time).*
    </td>
    <td></td>
  </tr>

  <tr>
    <td></td>
    <td>
<pre lang="js">
{
    "type": "update",
    "lat": &lt;float&gt;,
    "lng": &lt;float&gt;,
    "alt": &lt;float&gt;,
    "heading": &lt;float&gt;,
    "battery": &lt;float&gt;,
    "status": "ready"
}
</pre>

UAV will be sending GCS `update` messages while it is connected. This will let GCS know that UAV is still connected. 

*This type of `update` message is sent while UAV is not assigned a mission.*

*If GCS does not receive anything from UAV for 20 seconds, GCS will disconnect itself from UAV. UAV will need to connect to GCS again through the `connect` message.*
    </td>
  </tr>

  <tr>
    <td>
<pre lang="js">
{
    "type": "ack"
}
</pre>

GCS acknowledges the message by sending an `ack` message back. This will let UAV know that GCS is still connected to it.

*If UAV does not receive anything from GCS for 20 seconds, UAV will disconnect itself from GCS and will try to connect again through the `connect` message.*
    </td>
    <td></td>
  </tr>

  <tr>
    <td>
<pre lang="js">
{
    "type": "start",
    "jobType": "takeoff"
}
</pre>

GCS lets the UAV know that it will be performing takeoff with the `start` message.

*The UAV will not take off yet, since it has no information of where to take off to. This information will be provided in the `addMission` message.*
    </td>
    <td></td>
  </tr>

  <tr>
    <td></td>
    <td>
<pre lang="js">
{
    "type": "ack"
}
</pre>

UAV acknowledges the message by sending an `ack` message back.
    </td>
  </tr>

  <tr>
    <td></td>
    <td>
<pre lang="js">
{
    "type": "update",
    "lat": &lt;float&gt;,
    "lng": &lt;float&gt;,
    "alt": &lt;float&gt;,
    "heading": &lt;float&gt;,
    "battery": &lt;float&gt;,
    "status": "waiting"
}
</pre>

*This type of `update` message is sent while UAV is assigned a mission but is waiting for information about the mission.*
    </td>
  </tr>

  <tr>
    <td>
<pre lang="js">
{
    "type": "ack"
}
</pre>
    </td>
    <td></td>
  </tr>

  <tr>
    <td>
<pre lang="js">
{
    "type": "addMission",
    "missionInfo": 
    {
        "lat": &lt;float&gt;,
        "lng": &lt;float&gt;,
        "alt": &lt;float&gt;,
        "loiter":
        {
            "lat": &lt;float&gt;,
            "lng": &lt;float&gt;,
            "alt": &lt;float&gt;,
            "radius": &lt;float&gt;,
            "direction": &lt;float&gt;
        }
    }
}
</pre>

GCS lets the UAV know the information it needs for the takeoff mission with the `addMission` message.

*The UAV will begin to takeoff.*
    </td>
    <td></td>
  </tr>

  <tr>
    <td></td>
    <td>
<pre lang="js">
{
    "type": "ack"
}
</pre>
    </td>
  </tr>

  <tr>
    <td></td>
    <td>
<pre lang="js">
{
    "type": "update",
    "lat": &lt;float&gt;,
    "lng": &lt;float&gt;,
    "alt": &lt;float&gt;,
    "heading": &lt;float&gt;,
    "battery": &lt;float&gt;,
    "status": "running"
}
</pre>

*This type of `update` message is sent while UAV is performing a mission.*
    </td>
  </tr>

  <tr>
    <td>
<pre lang="js">
{
    "type": "ack"
}
</pre>
    </td>
    <td></td>
  </tr>

  <tr>
    <td></td>
    <td>
<pre lang="js">
{
    "type": "complete",
}
</pre>

UAV lets GCS know that it has finished takeoff mission with the `complete` message.

*UAV will have to default to an idle state while it awaits next mission from GCS. The way the UAV will idle while in the air is for the UAV software developers to implement.*
    </td>
  </tr>

  <tr>
    <td>
<pre lang="js">
{
    "type": "ack"
}
</pre>
    </td>
    <td></td>
  </tr>
</table>
<!-- END UAV ISR SEARCH TABLE OF JSON MESSAGES -->


[JSON Messages Documentation]: https://github.com/NGCP/GCS/wiki/GCS-JSON-Messages-(Official)
[Notes]: https://github.com/NGCP/GCS/wiki/Mission-Examples#notes
[UAV ISR search]: https://github.com/NGCP/GCS/wiki/Mission-Examples#uav-isr-search