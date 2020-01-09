This is the landing fragment of the app loaded by the MainActivity. It displays the workout that the user is currently working on as specified by the My Workout fragment. The user can cycle through all of the days of the workout and mark any exercises as completed, view any videos that the exercise has, or update the current weight of an exercise.

The workout can be reset by either reaching the last day, or by holding down the "Next" button. When the workout is reset, all the workout entities are set to be incomplete, and any statistics are updated in the corresponding MetaEntity.

The exercises are displayed on a table layout using a pre-defined XML layout for each row. A separate class, "Exercise", was made for these rows just for readability purposes and handles all of the logic for updating the entity and displaying any Android views.

There is also a simple stopwatch that the user can use to either time an exercise or keep track of time between reps. This can be enabled or disabled in the Settings fragment.