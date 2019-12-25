| id | timesCompleted | exerciseName | focus | url |  defaultExercise | currentWeight | minWeight | maxWeight |
| --- | --- | --- | --- | --- |  --- | --- | --- | --- |
| 34 | 3 | Barbell Curl | Biceps, Strength Training | https://www.youtube.com/watch?v=FAEWpmb9YQs |  true | 50 lb | 10 lb | 60 lb |

There is only one entity for each unique exercise. Default exercises are provided with the base application and cannot be deleted, but the video URLs may be altered. The focus describes the muscle groups that are worked or the type of exercise it is. If there are multiple, the value is comma delimited.

Note that all weight in the DB is stored in Imperial units, and any conversion is done in the fragments. When the user specifies that they wish to ignore weight, a sentinel value of -1 is put in the currentWeight column.