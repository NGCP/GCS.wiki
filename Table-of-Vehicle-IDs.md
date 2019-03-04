*This is the table of vehicle IDs for all platforms. This supplements the [JSON Messages Documentation].*

# Introduction

Every message will contain a `time`, `id`, `tid`, and `sid` field. The implementation of `time` and `id` are discussed in the [JSON Messages Documentation]. The table below will have the information neded for `tid` and `sid`.

Remember that `tid` stands for target id, the id of the vehicle that the message is going to. `sid` stands for source id, the id of the vehicle that the message is coming from.

Vehicle IDs are a combination of the vehicle group number, and the vehicle number. 
Vehicle groups and vehicle IDs are both 2 digits. (e.g. UAV (group 01), vehicle 02 gets Vehicle id 0102)

### Vehicle Groups

| ID Suffix | Vehicle Description                 |
| :-------: | ----------------------------------- |
| 00        | Ground Control Station (GCS)        |
| 01        | Unmanned Air Vehicle (UAV)          |
| 02        | Unmanned Ground Vehicle (UGV)       |
| 03        | Unmanned Underwater Vehicle (UUV)   |
| 04        | Vertical Takeoff and Landing (VTOL) |
| 05        | Remotely Operated Vehicle (ROV)     |
| 06        | Blimp                               |

## Vehicle IDs

| ID Prefix | ID Suffix | XBee MAC Addresses  | Description                         | 
| :-------: | --------- | ------------------- | ----------------------------------- |
| 00        | 00        | ?                   | Ground Control Station (GCS)        |
| 01        | 00        | ?                   | UAV 1                               |
| 04        | 00        | ?                   | VTOL 1                              |
| 04        | 01        | ?                   | VTOL 2                               |

*to be populated*


[JSON Messages Documentation]: https://github.com/NGCP/GCS/wiki/GCS-JSON-Messages-(Official)