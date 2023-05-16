The timer and stopwatch both use similar logic to track their time. I did not use the built in chronometer since I didn't see clean ways of customizing it to fit my needs such as: having the timer show up on the current workout page as well as the bottom sheet dialog, being able to reset timer easily as it is running, and passing off data to the foreground services. It's possible I could have figured it out by sticking to the chronometer but I did this in college and it was an interesting problem to solve.

# Timer

There are two variables that need to be tracked. `startTimeAbsolute` and `initialTimeRemaining`. The variable `startTimeAbsolute` is the UTC timestamp when the timer starts (milliseconds). The variable `initialTimeRemaining` is as the name implies, it is initial time remaining on the timer in milliseconds. When the timer starts, this value is equal to the timer duration. But if the timer is paused at any time, `initialTimeRemaining` is set to the amount of milliseconds left on the timer. The actual time remaining to show on the timer is calculated by `initialTimeRemaining - currentTimeMillis - startTimeAbsolute`. The time remaining is set to a livedata property that any view can listen to.

![image](https://user-images.githubusercontent.com/36081235/232520421-0a91c08a-37f2-444d-93a4-88263e4201eb.png)

The image above shows how a 20 second timer might look if the user stops the timer and waits 30 seconds to start it again. When it first starts, the `initialTimeRemaining` is 20 seconds and the `startTimeAbsolute` is 0 seconds. It runs for 10 seconds and the user stops the timer - `initialTimeRemaining` is now set to 10. When the user starts it again, `startTimeAbsolute` is set to 40 seconds and the timer picks up where it left off at 10 seconds until it finishes 10 seconds later.

The timer runs on looper that runs every 500ms. It is not done every 1000ms to avoid potential delay in processing time - realistically I could do 900ms. This won't affect the timer since the timer has a precision only up to a single second so if the time remaining is 1200 and then 1700, it will still just show 1 second has elapsed.

# Stopwatch
The same general idea of the timer above only `initialTimeRemaining` is replaced with `initialElapsedTime` and the display time is calculated by adding the elapsed time to `initialElapsedTime`.
