*The following are various examples of how missions are going to flow. The purpose of this is to show developers what messages are being sent when and their applications. This supplements the [JSON Messages Documentation]*.

# Quick Notes

We will not be including the `time` and `id` fields in the JSON message examples. The implementation of these are discussed in the [JSON Messages Documentation].

The previous paragraph said that no example will have the `time` field, but very few examples will have the `time` field. There will be a note under them that explains that field is included, as the purpose of the `time` field in that specific JSON message is different from the normal expected `time` field.

# Table of Contents

# UAV ISR search

For this example, lets assume that the user wants the UAV to perform takeoff, then ISR search, then landing. The user wants to command the UAV to do the three separately. Hence, the user will first command the UAV to perform takeoff. When the UAV accomplishes this, the user will command the UAV to perform ISR search. When the UAV accomplishes this, the user will command the UAV to perform landing.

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
    "time": "&lt;unsigned 64-bit integer&gt;",
    "sid": 2,
    "tid": 1,
    "jobsAvailable": ["takeoff", "isrSearch", "payloadDrop", "land"]
}
</pre>

UAV requests to connect to GCS with the `connect` message

*`jobsAvailable` are the list of missions the UAV is capable of performing.*

*`time` is an unsigned 64-bit integer, not a string. This is the time in UAV's system. This field is included, as its implementation will be different in all future messages. See the message returned from GCS.*
    </td>
  </tr>

  <tr>
    <td>
<pre lang="js">
{
    "type": "connectionAck",
    "time": "&lt;unsigned 64-bit integer&gt;",
    "sid": 1,
    "tid": 2
}
</pre>

GCS acknowledges UAV's connection message with a `connectionAck` message.

*`time` is an unsigned 64-bit integer, not a string. UAV can use the time GCS sends it to determine the difference between GCS and UAV time. The difference is then used to obtain the GCS time from UAV time. GCS expects all future messages from UAV to come in GCS time. This is for [resiliency purposes](https://github.com/NGCP/GCS/wiki/GCS-JSON-Messages-(Official)#why-the-time).*
    </td>
    <td></td>
  </tr>
</table>
<!-- END UAV ISR SEARCH TABLE OF JSON MESSAGES -->


[JSON Messages Documentation]: https://github.com/NGCP/GCS/wiki/GCS-JSON-Messages-(Official)
[List of Mission Types]: https://github.com/NGCP/GCS/wiki/List-of-Mission-Types