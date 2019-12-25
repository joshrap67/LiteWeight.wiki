The "Database" folder in the source code contains all the logic for interacting with the SQLite database that the Room library provides. The database logic is broken down by: Entities, Database Access Objects (DAOs), Repository, ViewModels, and the actual Database class.

With the Room library, each entity corresponds to a unique table in the database. Currently, there are three entities: WorkoutEntity, MetaEntity, and ExerciseEntity. Note the table names are different than the entity name since I feel a table should have a separate name from the entity. Each instance variable of these classes corresponds to a column in the corresponding table.

TODO links