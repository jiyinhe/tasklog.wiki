### Table of content
[Database](# How are things stored in the database?)

## How are things stored in the database?

There are 9 tables in the database. The detailed definition data type and constraints can be found in the files db/db_schema.mwb and tasklog.sql. Here, we document what each table/field is used for. 

**user**: information used to identify an unique user. 

* userid - the internal unique identifier of a user. 
* username - If the user would register, then this should be the email address of the user.
* password - If the user would register, then he/she can have a password.
* token - Apart from username/password we can generate a random token to store in the user's browser storage and use that as the identifier of the user. This would be useful if the user does not register.
* IP - Just some additional information used for identifying the user.
* role - The user can be an experiment subject, an admin person for the experiment, or an annotator, depending on the study.
* activated - This can be useful for example when a user forgets to turn off the logger after the experiment period, then we can set the user to be inactivated to stop the logging.

**user_profile**: further details of the users, e.g., from questionnaires.
* userid - a foreign key referred from the user table.
* name - the name of the user
* age - the age of the user
* education - the education level of the user
* profession - the profession of the user
* experienceSearch - how much experience the user has with search systems, likert scale.
* frequencySearch - how often the user uses search systems, 
* searchFor - what does the user usually search for? Free text.
* otherInfo - other information recorded per experiment. Free text.

_Foreign key: userid is a foreign key from the user table. Updates/deletes are cascade._

**task**

**task_hierarchy**

**query**

**searchLog**

**eventLog**

**anno_task_query**

**anno_relevance**
