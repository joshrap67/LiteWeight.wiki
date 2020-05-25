| id | workoutType | timesCompleted | completedSum | totalSum | currentDay | maxDayIndex | totalDays | workoutName | dateLast | dateCreated | mostFrequentFocus | percentageExercisesCompleted | currentWorkout |
| --- | --- | --- | --- | --- | --- | --- |  --- | --- | --- | --- | --- | --- | --- |
| 3 | FixedWorkout | 0 | 34 | 65 | 1 | 4 | 5 | Josh's Workout | 2019-08-17T16:52:49 | 2019-08-17T16:52:49 | Legs | 52.3% | true |

Note that I made a poor naming decision with the "totalDays" column. I should have called it "daysPerWeek".

The MetaEntity contains metadata about a specific workout. It is created when a user creates a new workout and is periodically updated throughout the application whenever the user interacts with the workout. Most of the columns are pretty self explanatory, to promote brevity only a few will be explained. The completedSum and totalSum are used to calculate the percentageExercisesCompleted. This may seem a little unnecessary to have two separate columns just for an arithmetic mean calculation, but since the user can add and remove exercises, this is the only clean way of ensuring the percentage is accurate. The dateLast is the date the workout was last selected, and is currently used for sorting functionality. The currentWorkout value is either true or false to indicate if it is the workout the user is currently doing.

Currently there are two "workoutTypes": FixedWorkout and FlexibleWorkout