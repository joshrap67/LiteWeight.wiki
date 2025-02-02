LiteWeight is a lightweight workout manager that allows for workouts to be created and managed. Default exercises are provided, and users can create exercises as needed. There are also social aspects to the app where you can add friends and send workouts to other LiteWeight users.

The basic idea is you have a single workout that you are working on - your "Current Workout". It is not supposed to be a static workout - it is a living and breathing piece of data. You initially create it with exercises and can set their weights/sets/reps, and when actually doing the workout you can directly edit those values on the CurrentWorkout page while you actually do the workout. So maybe on your first iteration of the workout on Week 1 Day 1 you did 20lb for a bicep curl, but when restarting you find you can change it to 25lb. It's my belief that it is really satisfying to update the weight to be higher as it shows you are making progress. This is different from the v1 version where when you update the weight for one exercise the weight is updated everywhere due to the way the workouts were setup (pointing to a single exercise record in a DB). Also having the exercise be a new instance per day allows for more fine tuned workouts where one day you might want more weight.

Below is an architectural diagram of the app/API.
![image](https://github.com/joshrap67/LiteWeight/assets/36081235/87671f8e-1d15-4efa-9071-46f5a4799132)


LiteWeight is intended to run only on Android devices at this time.

* [API](https://github.com/joshrap67/LiteWeight/wiki/API)

* [Application Design](https://github.com/joshrap67/LiteWeight/wiki/Application-Design)

* [Clocks](https://github.com/joshrap67/LiteWeight/wiki/Clocks)

* [Push Notifications](https://github.com/joshrap67/LiteWeight/wiki/Push-Notifications-Overview)

* [Services](https://github.com/joshrap67/LiteWeight/wiki/Services)


Google Play Contact 

binary0010productions@gmail.com