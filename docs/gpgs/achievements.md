# Achievements

Google Play Games Services Achievements provide a structured way to reward player progress, encourage exploration, and increase long-term engagement by unlocking predefined goals during gameplay.

The Achievements module exposes the full Google Play Games achievements system in Unreal Engine through a simple and predictable Blueprint API, supporting both standard and incremental achievements with full state tracking.


!!! warning
    The player must be Signed In to use Achievements.
    
## Showing the Achievements UI

The **GPS Open Achivements** node can be used to dispay a native achievements Ui for your games.

![Images](../images/OpenAch.png)

## Parameters
**Request ID** - Integer, Request id is a interger value default set to 9009.

## Unlocking a Achievement

The **GPS Unlock Achievement** node can be used to Unlock a Standard achievement. The achievement ID variable must be passed while unlocking a achievements. If wrong or Invalid Achievement Id is passed , no achievement will be unlocked.

![Image](../images/UnlockAch.png)

### Parameters
**Acheievement ID** - String, Must be the achievement ID for that specific achievement.

## Incrementing a Achievement
The **GPS Increament Achievement** node can be used to increase the step of a Incremental type achievement. The variables passed are 

![Image](../images/IncAch.png)

### Parameters
**Acheievement ID** - String, Must be the achievement ID for that specific achievement.

**Steps** - Integer, Defined how many steps a achievement must increment.

Upon reaching the required steps for a achievement the achievement is automatically unlocked.

## Loading all Achivements
The **GPS Get Achievements** node can be used to return the achievement data for the current player that can be used to to display a custom in-game achievement UI for the player.

![Image](../images/GetAch.png)

### Parameters

**Force Reload** -  Boolean , If true force reload the whole achievement data , else uses cached achievement data.

**Success** - Event Trigger, executes when successfully retrieved achievement data, returns an Array of Achievements.

**Failed** - Event Trigger , executes when failed to retrieve achievement data, returns a string Error Message.
