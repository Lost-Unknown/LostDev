# Saved Games

Google Play Games Services Saved Games provide cloud-based storage for player progress, allowing game state to persist across devices and installations using the player’s Google account.

The Saved Games module exposes the Google Play Games Snapshots API in Unreal Engine through a structured Blueprint interface, supporting save, load, deletion, conflict handling, and native UI integration.


!!! warning
    The player must be Signed In to use Saved Games.

## Opening Saved Games UI

The **GPS Open Saved Games UI** node can be used to open the native Google Play saved games ui.

![Image](../images/OpenSaveUI.png)

### Parameters

**Request ID** - Integer, defined the request ID, default to 9004.

**Save Game Count** - Integer, defined the maximum no. of saves to be showed in the native UI.

**Allow Ad** - Boolean, If true allow the player to create a new save inside the native UI.

**Allow Delete** - Boolean, If true allow player to delete a save inside the native UI.

## Writing Saved Game

Player data cen be stored to the cloud using the **GPS Write Saved Game** node.

![Image](../images/WriteSave.png)

### Paramters

**Save Name** - String, defined the name of the save.

**Save Data** - SaveGame Object, is a blueprint class of type savegame.This is the actual data to be saved to the cloud.

**Desc** - String, is the description of that specific save.

**Played Time Milli** - Long(Integer64), must be set to the current players played time, is used to resolve conflicts.

**Progress Value** - Long(Integer64), can be used to track the overall progress of the player in that specific save.

**Conflict Policy** - Enum, defined what conflict policy to be used for writing the save.

**Success** - Event Trigger, executes when the data is saved to the cloud successfully.

**Failed** - Event Trigger, executes when the data failed to save to cloud.

## Reading The Saved Game

To retrieve the saved cloud data, the **GPS Read Saved Game** node can be used.

![Image](../images/ReadSave.png)

### Parameters

**Save Name** - String, must be the name of the save you want to retrieve.

**Conflict Policy** - Enum, defines the conflict policy used while retieving the saved data.

**Success** - Event Trigger, exectes when data is retieved successfully, returns a String Save Game Name and an Array of bytes Data.

**Failed** - Event Trigger, executes when there is issue while retrieving data. return a String Error Message.


## Converting Cloud Data to Blueprint

When data is retrieved successfully its in the form of an array of bytes. To convert the array into a blueprint to retieve the actual data you must use the **GPS Convert Save Game to Class** node. This node returns a blueprint object of the class selected in the parameter.

![Image](../images/ConvertSave.png)

### Parameter

**Save Game Class** - Save Game Class, must the be same class that is been used to save the data, the same class is then returned in the output.

**Save Data** - Array of Byte, must be the output from the Success pin from the **GPS Read Saved Game** node.
