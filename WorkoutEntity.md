| id | day | workout | exercise | status |
| --- | --- | --- | --- | --- |
| 22 | 0 | Josh's Workout | Barbell Curl | false |

Every time a user creates a workout, workout entities are created for each exercise in the workout and placed in this table. The workout name column thus serves as a secondary key when pulling all exercises from a given workout. Note that the day values start at 0, so e.g. if a workout only has 1 day, then the only day index in that workout will be 0. The status column corresponds to whether the given exercise on that day has been completed or not.