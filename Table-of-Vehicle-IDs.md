*This is the table of vehicle IDs for all platforms. This supplements the [JSON Messages Documentation].*

# Quick Introduction

Every message will contain a `time`, `id`, `tid`, and `sid` field. The implementation of `time` and `id` are discussed in the [JSON Messages Documentation]. The table below will have the information eeded for `tid` and `sid`.

Remember that `tid` stands for target id, the id of the vehicle that the message is going to. `sid` stands for source id, the id of the vehicle that the message is coming from.

# Vehicle IDs

|  ID  | Vehicle                              |
| :---: | ----------------------------------- |
| 1     | Ground Control Station (GCS)        |
| 2     | Unmanned Air Vehicle (UAV)          |
| 4     | Unmanned Ground Vehicle (UGV)       |
| 6     | Unmanned Underwater Vehicle (UUV)   |
| 7     | Vertical Takeoff and Landing (VTOL) |
| 9     | Remotely Operated Vehicle (ROV)     |
| 10    | Blimp                               |

[JSON Messages Documentation]: https://github.com/NGCP/GCS/wiki/GCS-JSON-Messages-(Official)