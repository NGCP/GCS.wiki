*This is the table of vehicle ids for all platforms. This supplements the [JSON Messages Documentation].*

# Introduction

Every message will contain a `time`, `id`, `tid`, and `sid` field. The implementation of `time` and `id` are discussed in the [JSON Messages Documentation]. The tables below will have the information neded for `tid` and `sid`.

Remember that `tid` stands for target id, the id of the vehicle that the message is going to. `sid` stands for source id, the id of the vehicle that the message is coming from. 

There will be two tables below. These tables will define how an id is assigned to each vehicle:
- **Platform ID**: Each platform (ex. GCS, UGV, ROV) will be assigned an id. We will probably never have more than 10 platforms so this id will be a 1-digit number 0-9.
- **Vehicle ID**: This table will show the vehicle number for each vehicle in a platform. To cover the case that a platform will have 10 or more vehicles in a mission, this id will be a 2-digit number 0-99.

The platform id and the vehicle number will create the vehicle id, the id assigned to the vehicle. The vehicle id will start with the platform id, and end with the vehicle number. Hence the vehicle id will be a 3-digit **unsigned** integer. The **Vehicle ID** table will display this information

### Platform IDs

| Platform ID | Vehicle Platform                  |
| :-------: | ----------------------------------- |
| 0         | Ground Control Station (GCS)        |
| 1         | Unmanned Air Vehicle (UAV)          |
| 2         | Unmanned Ground Vehicle (UGV)       |
| 3         | Unmanned Underwater Vehicle (UUV)   |
| 4         | Vertical Takeoff and Landing (VTOL) |
| 5         | Remotely Operated Vehicle (ROV)     |
| 6         | Blimp                               |

## Vehicle IDs

| Platform ID | Vehicle Number   | Vehicle ID | XBee MAC Address  | Vehicle Description         | 
| :-------:   | :--------------: | :--------: | ----------------- | --------------------------- |
| 0           | 00               | 0          |                   | GCS                         |
| 1           | 00               | 100        |                   | UAV                         |
| 2           | 00               | 200        |                   | UGV                         |
| 3           | 00               | 300        |                   | UUV                         |
| 4           | 00               | 400        |                   | VTOL 1                      |
| 4           | 01               | 401        |                   | VTOL 2                      |
| 5           | 00               | 500        |                   | ROV
| 6           | 00               | 600        |                   | Blimp                       |

Reminder that vehicle id will be used for `sid` and `tid` fields. The platform id and vehicle number are displayed on the table to show how the vehicle id is assigned.

[JSON Messages Documentation]: https://github.com/NGCP/GCS/wiki/GCS-JSON-Messages-(Official)