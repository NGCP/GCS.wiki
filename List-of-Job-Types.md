*This is the list of the jobs GCS can assign and command vehicles to perform. This supplements the [JSON Messages Documentation]*.

# Table of Contents
- [Introduction]
- [Unmanned Air Vehicle (UAV)]
- [Unmanned Ground Vehicle (UGV)]
- [Unmanned Underwater Vehicle (UUV)]
- [Vertical Takeoff And Landing (VTOL)]


# Introduction

When the user is operating with the GCS User Interface, the user chooses which jobs(s) to assign to which vehicles. The user also adds information for each job that is chosen. The user can confirm the job chosen with a simple click of a start button.

From there, GCS automatically assigns a job to a vehicle by sending it a **[start message](https://github.com/NGCP/GCS/wiki/GCS-JSON-Messages-(Official)#start-message-formatting)**. The vehicle will not start performing the job until the GCS gives it information about its job through the **[addMission message](https://github.com/NGCP/GCS/wiki/GCS-JSON-Messages-(Official)#addmission-message-formatting)**. GCS sending these messages is automatic, not done by the user at all.

There are many different types of jobs, which will all be listed below. A couple of important information to know:
- Even though GCS can command any vehicle to perform any job it wants, the vehicle is not subject to follow that command as it cannot perform all the mission listed. For example, UGV cannot do an underwater target rescue.
- We will not be including the `time`, `id`, `sid`, and `tid` fields in our JSON examples. Assume that all JSON examples provided below have these fields. To learn more about these fields, please check out the [JSON Messages Documentation].

The following will be all the missions, organized by team platform.

# Unmanned Air Vehicle (UAV)

## Takeoff

**Start message**
```js
{  
    "type": "start",
    "jobType": "takeoff"
}
```

**addMission message**
```js
{  
    "type": "addMission",
    "missionInfo": 
    {
        "lat": <float>,           // takeoff waypoint latitude
        "lng": <float>,           // takeoff waypoint longitude
        "alt": <float>,           // takeoff waypoint altitude
        "loiter":                 // loiter waypoint information, used for UAV's idle state
        {
            "lat": <float>,
            "lng": <float>,
            "alt": <float>,
            "radius": <float>,    // radius around loiter waypoint to fly around
            "direction": <float>  // direction to loiter
        }
    }
}
```

## ISR search
**Start message**
```js
{  
    "type": "start",
    "jobType": "isrSearch"
}
```

**addMission message**
```js
{  
    "type": "addMission",
    "missionInfo": 
    {
        "alt": <float>,           // altitude
        "waypoints":              // an array of three waypoints
        [
            {
                "lat": <float>,
                "lng": <float>
            },
            {
                "lat": <float>,
                "lng": <float>
            },
            {
                "lat": <float>,
                "lng": <float>
            }
        ]
    }
}
```

## Payload drop
**Start message**
```js
{  
    "type": "start",
    "jobType": "payloadDrop"
}
```

**addMission message**
```js
{  
    "type": "addMission",
    "missionInfo":
    {
        "waypoints":              // an array of two waypoints
        [
            {
                "lat": <float>,
                "lng": <float>,
                "alt": <float>
            },
            {
                "lat": <float>,
                "lng": <float>,
                "alt": <float>
            }
        ]
    }
}
```

## Land
**Start message**
```js
{  
    "type": "start",
    "jobType": "land"
}
```

**addMission message**
```js
{  
    "type": "addMission",
    "missionInfo":
    {
        "waypoints":              // an array of two waypoints
        [
            {
                "lat": <float>,
                "lng": <float>,
                "alt": <float>
            },
            {
                "lat": <float>,
                "lng": <float>,
                "alt": <float>
            }
        ]
    }
}
```

# Unmanned Ground Vehicle (UGV)

## Target retrieval
**Start message**
```js
{  
    "type": "start",
    "jobType": "retrieveTarget"
}
```

**addMission message**
```js
{  
    "type": "addMission",
    "missionInfo":
    {
        "lat": <float>,
        "lng": <float>
    }
}
```

## Target delivery
**Start message**
```js
{  
    "type": "start",
    "jobType": "deliverTarget"
}
```

**addMission message**
```js
{  
    "type": "addMission",
    "missionInfo":
    {
        "lat": <float>,
        "lng": <float>
    }
}
```

# Unmanned Underwater Vehicle (UUV)

## Target retrieval
**Start message**
```js
{  
    "type": "start",
    "jobType": "retrieveTarget"
}
```

**addMission message**
```js
{  
    "type": "addMission",
    "missionInfo":
    {
        "lat": <float>,
        "lng": <float>,
        "depth": <float>
    }
}
```

## Target delivery
**Start message**
```js
{  
    "type": "start",
    "jobType": "deliverTarget"
}
```

**addMission message**
```js
{  
    "type": "addMission",
    "missionInfo":
    {
        "lat": <float>,
        "lng": <float>,
        "depth": <float>
    }
}
```

# Vertical Takeoff And Landing (VTOL)

## Quick scan
**Start message**
```js
{  
    "type": "start",
    "jobType": "quickScan"
}
```

**addMission message**
```js
{  
    "type": "addMission",
    "missionInfo":
    {
        "lat": <float>,
        "lng": <float>,
        "innerRadius": <float>,
        "outerRadius": <float>
    }
}
```

## Detailed search
**Start message**
```js
{  
    "type": "start",
    "jobType": "detailedSearch"
}
```

**addMission message**
```js
{  
    "type": "addMission",
    "missionInfo":
    {
        "lat": <float>,
        "lng": <float>
    }
}
```

[JSON Messages Documentation]: https://github.com/NGCP/GCS/wiki/GCS-JSON-Messages-(Official)
[Introduction]: https://github.com/NGCP/GCS/wiki/List-of-Job-Types#introduction
[Unmanned Air Vehicle (UAV)]: https://github.com/NGCP/GCS/wiki/List-of-Job-Types#unmanned-air-vehicle-uav
[Unmanned Ground Vehicle (UGV)]: https://github.com/NGCP/GCS/wiki/List-of-Job-Types#unmanned-ground-vehicle-ugv
[Unmanned Underwater Vehicle (UUV)]: https://github.com/NGCP/GCS/wiki/List-of-Job-Types#unmanned-underwater-vehicle-uuv
[Vertical Takeoff And Landing (VTOL)]: https://github.com/NGCP/GCS/wiki/List-of-Job-Types#vertical-takeoff-and-landing-vtol