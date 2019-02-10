### Purpose

This guide is to describe how to create a mission implementation to work with the existing GCS code while allowing each mission to be as customisable and flexible to support each mission.

### A quick word on the Mission Objects

Each mission is controlled by a Mission Object. When the GCS begins a mission, it uses the functions defined in the mission object to control everything involved with the mission. This includes things such as: task creation, task allocation, mission setup and error handling. In order to minimize the amount of repeated code, there exists an abstract Mission object that implements many of the functions that are likely to be the same across the different Missions. This also has the advantage of allowing Mission Objects to overwrite the default functions if the specific mission requires a different default behavior. 
* * *

# 123 Start Guide

### Step 1

Get started by creating a new file in `GCS > src > main > control > Missions`, naming it `<CUSTOM>Mission.js` and copying the following code:

```JavaScript
import Mission from '../Mission';

export default class <CUSTOM>Mission extends Mission {
  constructor(completionCallback, vehicleList, logger) {
    super(completionCallback, vehicleList, logger);

    // See step 2 for what to write here
  }
}
```
Replacing all instances of `<CUSTOM>` with a unique name to identify your specific mission file.

### Step 2

You are **required** to add the following fields into the constructor. The expected values are described in further detail below:

```JavaScript
this.missionJobTypes = [...];
this.missionDataInformationRequirements = [...];
this.missionSetupTracker = {...};
```

* `missionJobTypes` should have a list of Strings of all of the jobs required by this mission. 
    * e.g `['Detailed_Search', 'Quick_Search']`
* `missionDataInformationRequirements` should have a list of Strings of fields required by the missionStart input object
    * e.g. `['lat', 'lng']`
* `missionSetupTracker` should be an object with all of the required missionSetup parameters, where each maps to the value false. (They will update to true once a value has been set for that particular key. A mission setup is considered complete when all values are `true`)
    * e.g. `{ plane_start_action: false, plane_end_action: false }`


Optional, but *highly encouraged*: See [Defining Custom Getters & Why](#defining-custom-getters--why)

### Step 3

Read **WHAT'S PROVIDED FOR YOU ALREADY** and implement everything required in the **WHAT YOU MUST DO sections**. 


This is all you need to implement to have a basic Mission ready to go. **Don't forget to write unit tests!**
* * *

# What's provided for you already

## MissionStart

### Definition

```JavaScript
/**
  * Starts the mission with the given mission data input. The input would be the
  * data that the previous mission has generated/found (e.g. a confirmed location)
  *
  * @param  {Object} missionData   Object containing the required input data
  */
missionStart(missionData) {...}
```

### What you must do

Nothing. 

*Do not call this function explicitly. It is done automatically by the GCS.*



## GenerateTasks

### Definition

```JavaScript
/**
 * Creates a Map for each of the job types to a list of Task objects. These tasks are
 * assigned to vehicles available. If there are leftover tasks or leftover vehicles,
 * they are stored into a queue until a task or vehicle becomes available.
 *
 * @param  {Object} missionData Object containing the required input data. Note
 *                              that the missionData object is unmodified from the
 *                              missionStart function.
 * @returns {Map} the jobs and the task list associated with it (String => Task[])
 */
generateTasks(missionData) {...}
```

### What you must do

You **must** implement the function. 

It should return a Map object where the job type is the key (String) and the 
value is a list of Task objects.

*Do not call this function explicitly. It is done automatically by the GCS.*



## MissionNewTask

### Definition

```JavaScript
/**
 * Used to add a task to a currently running mission. This function handles
 * the assigning of the task to a waiting vehicle if there are any. Otherwise, 
 * it saves the task into the waitingTasks until a vehicle becomes available.
 *
 * @param  {string} jobType   the vehicle job requirement for the new task
 * @param  {Task}   task      new task to insert
 */
missionNewTask(jobType, task) {...}
```

### What you must do
Nothing.

### What you can do (Optional)
Call this function to add a new task into the mission if you wish to add a new task while the mission is active. For instance, if a new POI is found, a new task would be generated for the detailed search and would then be inserted by calling this function.



## MissionUpdate

### Definition

```JavaScript
/**
 * Update the mission based on the information received in the message.
 * MissionUpdate happens when a message directly relating to the mission
 * is received and the mission must take reasonable measures to apply the 
 * information.
 *
 * @param {Object} mesg     received object
 * @param {Vehicle} sender  the vehicle object of the sender of the message.
 */
 missionUpdate(mesg, sender) {...}
```

### What you must do

The default implementation only handles the `COMPLETE` message, and does the automatic task reassignment. You must write the implementation for any other messages that come in (e.g. `POI`). The existing `missionUpdate()` function will return `true` if the message was of type `COMPLETE` and was processed. It will return false otherwise. You do not need to return anything in subclass implementations.

One possible implementation using the super function to handle complete messages would be as follows:

```JavaScript
missionUpdate(mesg, sender) {
  // handle 'complete' type messages
  if (super.missionUpdate(mesg, sender)) return;
  // handle custom type messages
  if (mesg.type === '...') {
    ...
  }
  ...
}
```



## MissionInit

### Definition

```JavaScript
/**
 * Initializes the mission. Does this by verifying that all settings are set
 * and complete. Does all pre-mission tasks (committing assigned vehicles &
 * sending intial messages to all the vehicles). It does not create the tasks as
 * tasks are only created at mission start time.
 * Essentially: does everything to prepare for the mission, but does not start.
 *
 * If the mission cannot be initialized, an exception will be thrown.
 */
missionInit() {...}
```

### *A note*

*The mission is only considered to be successfully initialized after all the vehicles enter the READY state. As a result there may be a delay after initialization. Although you should not be calling this function anyway, if you do, realize that just because this function has returned does **not** mean that the mission has successfully initialized.*

### What you must do

Nothing. 

*Do not call this function explicitly. It is done automatically by the GCS.*



## MissionTerminate

### Definition

```JavaScript
/**
 * Terminates the current mission by advancing the current mission state.
 * By default, this is only called when there are no more tasks for the
 * mission to consume, however it can be called at any time to immediately
 * enter the terminating condition.
 *
 * Calls the callback to trigger the Orchestrator to schedule the next mission.
 */
missionTerminate() {...}
```


### What you must do

Nothing. 

This function will automatically be called when the mission terminates, but you can
also terminate the mission at any time by calling this function (useful if the mission
can end even when there are still tasks to be done).



## GetTerminatedData

### Definition

```JavaScript
/**
 * Get the data at the end of the mission. This data is what is then forwarded
 * through the Orchestrator to the next mission (as the missionStart input data)
 *
 * This function should be overridden by the subclasses
 *
 * @returns {Object} the data generated by the mission
 */
getTerminatedData() {...}
```


### What you must do

You **must** implement the function.

This function is what gets called before the mission terminates. The value returned 
by this function is what gets then sent to the next mission as the missionStart parameter.

*Do not call this function explicitly. It is done automatically by the GCS.*



## MissionSetupComplete

### Definition

```JavaScript
/**
 * Checks to see if the mission is ready for initialization.
 * Checks that all data is complete and that the vehicle mapping is complete
 * and error-free.
 *
 * @returns {boolean|string} true   if the mission is valid and ready; 
 *                           String message indicating what went wrong otherwise
 */
missionSetupComplete() {...}
```

### What you must do

Nothing. 

*Do not call this function explicitly. It is done automatically by the GCS.*



### What you can do (Optional)

As of now, none of the setup input data undergoes logical/sanity checks; the data is only verified for completeness. If you wish to add optional sanity checks, you may implement this like such:

```JavaScript
missionSetupComplete() {
   // Do the superclass's completeness check. 
   // Remember that a string return value indicates failure
   const message = super.missionSetupComplete();
   if (message !== true) { // Because of JavaScript type conversion
      return message;
   }
   // Add your logic after here
   ...
}
```

**Remember that your implementation must use the same return types (String on failure, true on success).**


## SetMissionInfo

### Definition

```JavaScript
/**
 * Sets the mission variables with the given fields.
 *
 * @param {Object} setupData the data about the mission at hand.
 */
setMissionInfo(setupData) {...}
```

### What you must do

Nothing. 



## SetVehicleMapping

### Definition

```JavaScript
/**
 * Set the vehicle mapping: the vehicles and the jobs that are assigned to them.
 * Will check for validity before setting. Can only be done when the mission is in
 * the WAITING state.
 *
 * @param {Object} mapping of vehicle objects to an assigned job (Vehicle => String)
 */
setVehicleMapping(mapping) {...}
```

### What you must do

Nothing. 



## GetVehicleMapping

### Definition

```JavaScript
/**
 * Get a possible vehicle assignment for this particular mission.
 * Uses the mission data to filter all vehicles that are valid, returning a
 * vehicle to job mapping.
 * Note that this does NOT SET the vehicle jobs, it just returns a possible 
 * valid mapping.
 *
 * @returns {Object} mapping of vehicle to jobs (Vehicle => String)
 */
getVehicleMapping() {...}
```

### What you must do

Nothing.



## HandleUnresponsiveVehicle

### Definition

```JavaScript
/**
 * Handle when a vehicle gets flagged as being 'unresponsive'.
 * This can happen after a vehicle fails to send a message to the GCS after a
 * certain amount of time has passed.
 *
 * @param {Vehicle} vehc the vehicle object of the unresponsive vehicle
 */
handleUnresponsiveVehicle(vehc) {...}
```

### What you must do

Nothing.



* * *

# **Defining Custom Getters & Why**

One of the data structures specifically created for this is the ListDict structure. This structure is, at its core, simply a map from any key to a list of values. This data structure makes it easy to pop a single item when needed. For instance, when a vehicle become available, the mission simply does `waitingTasks.get('<job assigned to vehicle>')`  to get back a single task that can be assigned to this vehicle. *But how does the get method know what to return?*

By default, the `get` method returns items in FIFO order. This is sometimes not ideal (maybe we want to get an item based on the distance between the vehicle and the task). To remedy this, you can set a custom get method for each key type.

The get method must take at least one parameter (the list of all the items stored for the particular key) and must  return a single integer (the index of the value to return). The get method can additionally accept another parameter. This parameter allows for the event caller to forward additional context data to the get method.

Here is an example of how this would work:

```JavaScript
/* This would be in the constructor block */


/*
 * Example 1: algorithm for getting the closest task
 *
 * Note that for the waitingTasks, whenever the getter method 
 * is called, the data object always is structured as:
 * { vehicle: <ref to the vehicle object> }
 *
 * Also note that the data fields MAY be undefined!!
 * (I didn't actually test this code, let me know if it doesn't work)
 */
super.waitingTasks.setGetterForKey((array, data) => {
  let itemIndex = 0;
  let minDistance = Infinity;

  if ( data.vehicle !== undefined ) {
    // Get the vehicle longitudes and latitudes
    const vehc_lat = data.vehicle.lat;
    const vehc_lng = data.vehicle.lng;
    
    for (let i = 0; i < array.length; i++) {
      // Assuming the distance function is defined somewhere
      const currDistance = distance(vehc_lat, vehc_lng, array[i].lat, array[i].lng);
      if (currDistance < minDistance) {
        minDistance = currDistance;
        itemIndex = i;
      }
    }
    return itemIndex;
  } else {
    // No location data, so just pick any task
    return 0;
  }
}, 'Detailed_Search');


/*
 * Example 2: The data parameter is optional
 * 
 * Similar to example 1, but without a data parameter.
 * Note that similarly to example 1, this is a getterForKey
 * which means this getter method is only used when an event
 * of the key 'Detailed_Search' is triggered.
 */
super.waitingTasks.setGetterForKey(array => {
  // Example for a custom & complex algorithm 
  let itemIndex = 0;
  for (let i = 0; i < array.length; i++) {
    ...
    // Code to find the index of the value to return & set itemIndex to it
    ...
  }
  return itemIndex;
}, 'Detailed_Search');


/*
 * Example 3: Setting a global getter
 * 
 * A global getter will be used if a getterForKey is not defined.
 * The global getters control how the default get method works.
 * Just like key getters, global getters can have an optional
 * third 'data' parameter.
 */
super.waitingTasks.setGetter(array => {
  // Example for getting the last task that was added (LIFO)
  return array.length - 1;
});
```

For programmer convenience, some conditions are already handled by the ListDict data structure; namely the programmer can safely assume that if the get method gets run, there will at least be one item in the array. That is, it is always safe for a getter to return 0 without going out of bounds of the array.

However, erroneous getters (that return an index that is out of bounds of the array) may crash the program, or at the very least cause an `undefined` value to be returned.
