# Sign - In

Google Play Games Services Sign-In is the first and mandatory step required before using any other features provided by this plugin.

Before calling any Google Play Games Services API, the player must be signed in. If the user is not signed in, all features such as achievements, leaderboards, events and saved games will not work.

The sign-in process must be triggered at least once by calling the Sign In node. During the first sign-in, Google Play may display a native UI asking the user to choose or confirm an account. 

During the First launch the game automatically asks fom Google Play Sign in.

After a successful first sign-in, Google Play Games Services will automatically restore the signed-in state on subsequent app launches without requiring any additional developer actions.

## Manually Sign In

If the player is not signed in , the **GPS Google Sign In** node can be used to trigger a manual Google Play sign in.

![Images](../images/G-signin.png)


## Checking Player Sign In Status

The Sign in Status of the current player can be check by using the **GPS is Authenticated** node.

![Images](../images/GAuth.png)

### Parameters

**Success** - Event Trigger, executed if player is successfully signed in.

**Failed** - Event Trigger, executed if player is not signed in.
