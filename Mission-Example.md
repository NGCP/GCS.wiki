*The following are various examples of how missions are going to flow. The purpose of this is to show developers what messages are being sent when and their applications. This supplements the [JSON Messages Documentation]*.

**Quick note**: We will not be including the `time` and `id` fields in the JSON packets. The implementation of these are discussed in the [JSON Messages Documentation].

# Table of Contents

# UAV ISR search
For this example, lets assume that the user wants the UAV to perform takeoff, then ISR search, then landing. The user wants to command the UAV to do the three separately. Hence, the user will first command the UAV to perform takeoff. When the UAV accomplishes this, the user will command the UAV to perform ISR search. When the UAV accomplishes this, the user will command the UAV to perform landing.

| Messages from GCS                | Messages from UAV |
| -------------------------------- | ---------------------- |
|                                  | `json` |
|                                  | `{` |
|                                  | `}` |

[JSON Messages Documentation]: https://github.com/NGCP/GCS/wiki/GCS-JSON-Messages-(Official)