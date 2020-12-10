DEPRECATED AS OF V 2.0.0


The "Database" folder in the source code contains all the logic for interacting with the SQLite database that the Room library provides. The database logic is broken down by: Entities, Database Access Objects (DAOs), Repository, ViewModels, and the actual Database class.

**Entities**

With the Room library, each entity corresponds to a unique table in the database. Currently, there are three entities: [WorkoutEntity](https://github.com/joshrap67/LiteWeight/wiki/WorkoutEntity), [MetaEntity](https://github.com/joshrap67/LiteWeight/wiki/MetaEntity), and [ExerciseEntity](https://github.com/joshrap67/LiteWeight/wiki/ExerciseEntity). Note the table names are different than the entity name since I feel a table should have a separate name from the entity. Each instance variable of these classes corresponds to a column in the corresponding table.

**DAOs**

The DAOs are interfaces that the Room library uses to directly query the DB. Many tutorials online highlight using a LiveData type for return values, but I found that for this application the LiveData was more trouble than it was worth. Consequently, most queries just return a List type instead.

**Repository**

The repository is a layer above the DAOs. It contains all the DAOs as instance variables and allows for the ViewModels to initiate any queries to the DB. For some queries like update, delete, or insert, asynchronous tasks are utilized here in the repository. This is to follow best practice since DB queries shouldn't be done on the main UI thread. However, some queries are not asynchronous here as the view itself handles the asynchronous call.

This is perhaps not best practice, but I found that the code is much cleaner this way since I can directly catch any errors in the fragment if something goes wrong. So, for example, the query to get all metadata is not asynchronous in the repository, the method just simply calls the DAO getAllMeta query. In the fragment, the ViewModel method that calls the repository method **is** in wrapped in an asynchronous task, and if it fails here I can easily display an error message.

**ViewModels**

The ViewModels are a layer above the repository and call the methods of the repository. The ViewModels are utilized by the fragments and the MainActivity class.

**Database**

The database class is very simple and boiler plate. It only needs to be updated by increasing the version number whenever a table's columns are modified, if a table is deleted or created from the DB.

Whenever the version number is increased, a migration must also be made and then added to the constructor of the database instance. The migration must handle whatever change was done. E.g. if a new column was added in the workout_table, the migration must perform a SQL alter table query. This ensures that old data won't be lost whenever the database is updated because without this migration, the table is wiped clean.