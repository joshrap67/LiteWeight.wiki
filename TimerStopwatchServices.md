Both of these services run in the foreground and show the moment the CurrentWorkoutFragment is no longer visible (either because the app is put in the background or the user navigates to a different page). Clicking on the notifications will route back to the CurrentWorkoutFragment.

The logic for running them is identical to the timer/stopwatch in the app itself [wiki article](https://github.com/joshrap67/LiteWeight/wiki/Clocks). The only main difference is instead of broadcasting the time remaining/elapsed it updates a notification. The appropriate variables needed are sent in via the intent used to start the service.

The timer notification does have an added feature which is that when the timer is finished the user can restart the timer from the timer finished notification. Doing this will send an EventBus message to the MainActivity to restart its timer as well to ensure the service is still in sync with the timer in the app.


I chose to keep the MainActivity timer/stopwatch running even while the service is running to avoid having to use broadcast receivers. My reasoning is that it's not that expensive of an operation, and with broadcasts there could be a small but noticeable delay when going back to the CurrentWorkoutFragment where the old time would flash for a second before the event is consumed.