The firebase messaging service overrides the Google "FirebaseMessagingService". There is one method overloaded which will execute whenever the app receives a notification. The backend only sends data notifications instead of push notifications, so this service is responsible for actually building the notifications to put onto the tray. This was to make it easier to handle the states of the app being in the foreground, focused, or terminated.


Main thing to really note here is just that all data is standardized by the backend to be put into the json payload of the notification. The notification is then created and has a pending intent to the MainActivity with a flag that won't kill the activity but will cause onNewIntent to be called. Some notification are "silent" in that data is broadcasted to the activity, but no push notification is actually shown.


Another thing to note is that the pending intents for the notifications must have unique request codes in order for weird stuff to not happen with pending intents getting replaced [see here](https://developer.android.com/reference/kotlin/android/app/PendingIntent).