This fragment is where workouts are created. First the user must provide info for the workout: a name, number of weeks in the workout, and number of days in each of those weeks.

A class called "InputValidator" was made to help validate any user input in this fragment, as well as sometimes in other fragments. Currently you can't have a workout with more than 10 weeks, 7 days, or one that has a name that's already been used before. Additionally, there is an upper limit of 50 for the number of workouts allowed to be made.

Once the input is validated, the user can then add exercises to the workout. Each day must have at least one exercise in it before able to be finalized and uploaded to the DB.