# Leaderboard

Google Play Games Services Leaderboards allow players to compete by comparing scores across different time ranges and social scopes, such as global and friends-only rankings.

The Leaderboards module provides full access to Google Play Games leaderboard features in Unreal Engine through a consistent Blueprint API, supporting score submission, metadata queries, and multiple ways of retrieving leaderboard results.


!!! warning
    The player must be Signed In to use Leaderboard.

## Opening Native Leaderboard

The native Google Play leaderboard can be opened using the **GPS Open Leaderboard** node.

![Image](../images/OpenLead.png)

### Parameters

**Leaderboard ID** - String, put the id for the leaderboard you want to open.

**Request ID** - Integer, is a request ID , default to 9003.


## Set Leaderboard Scores

If the player is Signed in , then the score for the current player can be set using the **GPS Set Leaderboard Score** node.

![Image](../images/SetLeadScore.png)

### Parameter

**Leaderboard ID** - String, put the id for the leaderboard you want to set the score in.

**Score** - Integer, This value will be set as the current players score for that specific leaderboard.

## Get Leaderboard Scores

If you want to make a custom leaderboard UI for your game instead of using the native Google one, you can use the **Get GPS Leaderboard Score** node to do so.

![Image](../images/GetLeadScore.png)

### Parameters

**Leaderboard ID** - String, put the id for the leaderboard you want to get the scores from.

**Is Centered** - Boolean, if true the returned data will be centered around the current player, else top scores.

**Span** - Enum, Defines the time for the scores, Possible values are Daily, Weekly, All time.

**Colleaction** - Enum, Defined the Collection for the scores, Possible values are Public, Friends.

**Max Result** - Integer, Sets the limit to how many score entries to be retrieved.

**Force Reload** - Boolean, If true, force reload the score data , else uses cached data.

**Success** - Event Trigger, executes the event when data is retrieved succesfully, returns an array of Leaderboard Scores.

**Failed** - Event Trigger, executes te event when failed to retrieve data, returns a string Error Message.
