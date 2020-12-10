Both run in the foreground.

Both are practically identical in their logic so I will focus on the timer one.

The timer object attached to the MainActivity has two important variables: startTimeAbsolute and initialTimeOnClock. With these two variables we are able to make a timer in a pretty elegant fashion. When you start the timer, you immediately save the current time in milliseconds to startTimeAbsolute and the initialTimeOnClock to be whatever the time is in milliseconds when you start the clock (e.g. if you have a 10 second timer and you are starting it from the top, then initialTimeOnClock is 10000). Locally, a handler runs every 500 milliseconds (did it this way just to make sure it is precise and doesn't skip display times to the user) and calculates the difference between now and the startTimeAbsolute. That difference is then subtracted from the initialTimeOnClock to display the time on the timer.

The timer service requires those two variables, initialTimeOnClock and startTimeAbsolute, to be passed to them in the initial intent when they are created. You can think of these services as like passing the torch to the next runner; the service will just pick up right where the timer left off using those two variables and no time loss will occur. It will display the timer ticking in the notification for the user and they can click on the notification to be brought back to the timer.

I chose to also keep the local timer running even while the service is running to avoid having to use broadcast receivers (doing it this way would have the timer on the current workout tab flash for half a second while it was getting the data from the service, since the user would have to rebuild that current workout tab). My reasoning is that it's not that expensive of an operation to just be subtracting a value. Granted I should probably do some real battery analysis on that or find a way to hand the current workout tab the two variables back without having that flash.

The moment the local timer goes invisible (i.e. the fragment changes or the app goes into the foreground) it launches the timer service. The moment the current workout tab gains visibility back, it kills the service.

The stopwatch works in the exact same way except instead of subtracting from the initialTimeOnClock it adds the elapsed time from now and the startTimeAbsolute.