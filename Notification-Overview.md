Notifications are probably the most complex part of this app. Notifications can come from either push notifications (sent from Google Firebase) or from foreground services like the timer or stopwatch.

There are 3 different flows for push notifications.

1. App is terminated
When the app is terminated, the concept of a "silent" notification is moot. Those silent notifications are to update models on the frontend. If the app is terminated, obviously nothing can be set and when the user re launches the app they will get the latest data from the server.

I won't list every notification that can be initiated from this state as to not make this wiki stale in case in the future I add more. Instead I will just focus on one to explain the flow: New Workout.

The push notification gets sent to the phone and a notification is created with a pending intent to the workout activity. This pending intent has an extra with the value of action of the notification (in this case NewWorkout). I didn't want to use the literal action field on the intent since I worried that could screw me over in the future since you can only have one action on an intent, but multiple extras.

As the result of a really satisfying refactor in 2.4.0, this is now remarkably simpler and has basically no spaghetti. 

Now comes probably the hackiest part of this app. When the notification is clicked when the app is terminated, it will launch the activity from the pending intent (WorkoutActivity). But, this bypasses the LandingActivity! So there is no data of the current user. So, what I do is detect if that NotificationClicked is part of the action. If it is, I then launch the LandingActivity and set _that_ flag to be the actual action of NewWorkout. When the WorkoutActivity is reloaded, the action is no longer NotificationClicked and I detect that there is an action and will route the user to the appropriate page automatically (note that the LandingActivity guarantees all data is up to date so no need to pass any data).

This is obviously not the cleanest thing in the world. The problem is it becomes a catch 22 situation since if I make it launch the LandingActivity then the flow for when the app is not terminated will not work properly.

I recall when first doing this in 2020 that I tried to do stuff with flags on the intent to the LandingActivity that would make it so it would work in the non terminated state but could never figure it out. Honestly, it could even just be better to not do the landing activity and instead have a method for getting the user/workout inside the WorkoutActivity. On the rare case that the user cannot sign in, then I fall back to the landing activity (note that when the user logs out, their token gets cleared so they should no longer receive notifications).