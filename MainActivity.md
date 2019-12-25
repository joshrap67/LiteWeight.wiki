The MainActivity is currently the only activity in this application - it is the entry point of the app. It contains a fragment manager that holds all the fragments that are available. Only one fragment can be loaded in the container at a time. The MainActivity also has a toolbar that all the fragments can interact with in order to enable or disable the loading animation or to change the toolbar title.

The first thing the activity does is check the shared preferences to see if the app has already been loaded at least once. If not, then the default exercises are copied from the assets folder to the exercise table. This is to avoid needless queries to the DB.

Once the exercise table is guaranteed to be populated with default exercises, then the navigation pane is initialized.

A couple of methods are overridden, such as the onBackPressed to ensure that a user doesn't exit the app when creating a workout. A stack was created to keep track of fragments that have been pressed to provide a more intuitive back button. E.g. if user clicks fragments in this order: 1->2->3->1->3 then pressing the back button will take the user through fragments in this order: 1->2. 