# Events

Google Play Games Services Events provide a lightweight mechanism for tracking cumulative in-game actions such as completed matches, defeated enemies, collected items, or any other countable gameplay activity.

The Events module exposes Google Play Games event counters in Unreal Engine through a simple Blueprint API, allowing developers to increment event values and query their current state for the signed-in player.

!!! warning
    The player must be Signed In to use Events.


## Retrieving Events by ID

the **GPS Retrieve Events by IDs** node can be used to retrieve Events for your game that are published in the Google Play Console.

![Image](../images/RetEventID.png)

### Parameters

**IDs** - Array of String, must be non empty array , where each element is a valid Event ID.

**Event Delegate** - Event Trigger, executes when events are retrieved successfully, returns a Array of Events.

**Failed Delegate** - Event Trigger, executes when events are failed to retrieve, returns a String error message.

## Get All Events

By using the **GPS Retrieve Events** node we can return all the active events in the your game.

![Image](../images/RetEvent.png)

### Parameters

**Event Delegate** - Event Trigger, executes when events are retrieved successfully, returns a Array of Events.

**Failed Delegate** - Event Trigger, executes when events are failed to retrieve, returns a String error message.


## Submit a Event

You can increase the value of a event for the current player using the **GPS Submit Event** node.

![Image](../images/SubmitEvent.png)

### Parameters

**Event ID** - String, Must be the event id you want to increment in.

**Increment** - Integer, defined how much you want to increase the event.
