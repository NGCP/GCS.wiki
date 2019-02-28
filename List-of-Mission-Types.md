*This is the list of the missions GCS can assign and command vehicles to perform.*

# Quick Introduction

The GCS assigns a mission to a vehicle by sending it a **[start message]**. The vehicle will not start performing the mission until the GCS gives it information about its mission through the **[addMission message]**

There are many different types of missions, which will all be listed below. A couple of important information to know:
- Even though GCS can command any vehicle to perform any mission it wants, the vehicle is not subject to follow that command as it cannot perform all the mission listed. For exampple, UGV cannot do an underwater target rescue.
- We will not be including the `time`, `id`, `sid`, and `tid` fields in our JSON examples. Assume that all JSON examples provided below have these fields. To learn more about these fields, please check out the [JSON Messages Documentation].

The following will be all the missions, organized by team platform.

# Unmanned Air Vehicle (UAV)

## Takeoff

**Start message**
```
{  
    "type": "start",
    "jobType": "takeoff"
}
```

**addMission message**
```
{  
    "type": "addMission",
    "missionInfo": 
    {
        "lat": <float>,           // default target latitude,
        "lng": <float>,           // default target longitude,
        "alt": <float>,           // default target altitude
        "loiter":
        {

            "lat": <float>,       // loiter latitude,
            "lng": <float>,       // loiter longitude,
            "alt": <float>,       // loiter altitude
            "radius": <float>,    // loiter radius
            "direction": <float>, // loiter direction
        }
    }
}
```

[start message]: https://github.com/NGCP/GCS/wiki/GCS-JSON-Messages-(Official)#start-message-formatting
[addMission message]: https://github.com/NGCP/GCS/wiki/GCS-JSON-Messages-(Official)#addmission-message-formatting
[JSON Messages Documentation]: https://github.com/NGCP/GCS/wiki/GCS-JSON-Messages-(Official)