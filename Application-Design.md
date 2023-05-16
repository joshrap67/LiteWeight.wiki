Below is the general design of the application. There is a static UserAndWorkout that tracks the current user and workout. A provider was created to make it feel less gross to use a static global variable. This also should make testing easier if I wanted to do that in the future as this provider is injected to the activities/fragments so it could be mocked easily instead of having to set a global variable for the tests. The provider is the only class that should be setting or reading the static UserAndWorkout variable. 

![image](https://user-images.githubusercontent.com/36081235/232541475-0e18641c-e682-40a5-a683-c1da0243532b.png)

The general idea is that the view should never actually update the User/Current workout. It is not a glitch but a feature that the views/manager point to the same memory address for the current user/workout. This prevents me from having to make API calls constantly which would make the app feel less smooth. So the view calls the manager and "awaits" (not really await in Java but just a callback is posted) the result of the manager. The manager then calls the repository which makes the request to the server. The repository then passes the server's result to the manager and the manager does any appropriate business logic to the current user/workout. The result is then passed to the view and the view can then assume the models are updated so the view can reload what is necessary. If there is an error, the manager will signal such and the view can display something.

This is kind of a poor man's MVVM since I was not really aware of MVVM when I created this app. I don't really have a desire at this time to rewrite the entire app in MVVM so this is the next best thing. If I ever did decide to move, I would think this pattern would make it a lot easier to make the migration.

The pattern only breaks in the event of a "blind send" - that is, an API request where I don't want to await the result and show a loading dialog. One such example is marking all workouts as seen. That is not something I want to make the user wait on. So in those instances, the view technically will be updating the user model since it will be setting the workouts to sent so the UI can immediately update. But since it holds the same reference to the global user object, it is duplicating the logic in the manager. I can admit this leaves a bad taste in my mouth but I'm not sure what can realistically be done at this time. I experimented with forcing the UI to update without actually setting the model (such as manually setting all workouts as seen in the UI) but the issue with this is if for some reason the API call takes too long, when you come back to the page it would appear that your action did not take place.

The fragments are relatively self-documenting so I am omitting those from this wiki. Below are the three activities of the app.

https://github.com/joshrap67/LiteWeight/wiki/Login-Flow

* [LandingActivity](https://github.com/joshrap67/LiteWeight/wiki/LandingActivity)

* [MainActivity](https://github.com/joshrap67/LiteWeight/wiki/MainActivity)

* [SignInActivity](https://github.com/joshrap67/LiteWeight/wiki/SignInActivity)