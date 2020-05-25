This fragment is only accessible by the [MyWorkoutsFragment.](https://github.com/joshrap67/LiteWeight/wiki/MyWorkoutsFragment)

The user is able to edit a workout by adding or removing exercises. The same limits apply as when creating it - you must have at least one exercise for each day. Currently you cannot remove or add entire days (and probably will never allow that because it would be a giant pain with the current DB schema).

The moment a change is detected, the save button appears. This is just to avoid needless saves and also because I think it looks cool.