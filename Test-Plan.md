### Control Interface Test Plan:

* Create the database.
* Try to instantiate one user with wrong inputs in ID, beginWeekDay, endWeekDay, beginTime, endTime, one at a time.
* Try to instantiate one user with missing inputs.
* Create 4 users successfully.
* Try to create one user that already exists.
* Read first, middle and last user successfully.
* Try to read user that don't exist with an id that one existing user contains in his id.
* Update first, middle and last user successfully.
* Try to update one user that don't exist with an id that one existing user contains in his id.
* Checkin with first, middle and last user successfully.
* Try to checkin with one user that don't exist with an id that one existing user contains in his id.
* Try to checkin with one user that already is checked in.
* Try to checkin with one user with wrong pass.
* Delete first, middle and last user successfully.
* Try to delete one user that don't exist with an id that one existing user contains in his id.
* Try to read deleted users to confirm they were deleted.