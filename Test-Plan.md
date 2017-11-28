# Main control with WLAN sockets:

This simulates a user calling the server with various ids and doing all the main functions testing for common error cases.

Call: a socket connection between the user and the server in which the user send a request.

Response: a socket connection between the user and the server in which the server send a response.

Try: every test that begins with Try must fail and send an error code expected by the test.

Successfully: every test that has successfully must be successful and receive an output expected by the test.

All these tests were ran in succession and there is a file called control/serverClient/testClient.cpp with the test.


### Call with wrong inputs:
* Try to call with input missing id and password
	* Response: Missing id and password
* Try to call with input missing password
	* Response: Missing password
* Try to call with non-existing command
	* Response: Wrong command

### Create user:
* Try to create first user 487 with wrong id format
	* Response: Input line in the wrong format

* Try to create first user 487 with wrong week day format
	* Response: Invalid input format

* Try to create first user 487 with wrong time format
	* Response: Invalid input format

* Try to create first user 487 with missing inputs
	* Response: Input line in the wrong format

* Get all users successfully. The list is empty
	* Response: 

* Try to create first user 487 which isn't admin
	* Response: First user isn't admin

* Create successfully first user 487
	* Response: User created

* Try to create user 487 which already exists with user 487 before checking in (in case of server failure)
	* Response: User already exists

* Create successfully user 123 which isn't admin
	* Response: User created

* Try to create user 456 with user 123 which isn't admin before checking in (in case of server failure)
	* Response: No permission to create user

* Get all users successfully. The list is 123 and 487
	* Response: 123,Rafael,+554898888-8888,rafael@alevato.com\n487,John,+554898888-8888,john@doe.com\n

* Checkout successfully with user 487
	* Response: Checked-out with success

* Checkout successfully with user 123
	* Response: Checked-out with success


### Read user:
* Read user 487 successfully with user 487 before checking in (in case of server failure)
	* Response: 487,pass,1,John,+554898888-8888,john@doe.com,Sunday,Saturday,08:30,23:30\n

* Read user 123 successfully with user 487
	* Response: 123,456,0,Rafael,+554898888-8888,rafael@alevato.com,Sunday,Saturday,08:30,23:30\n

* Try to read user 837 which doesn't exist with user 487
	* Response: User not found

* Try to read user 487 with user 123 which isn't admin before checking in (in case of server failure)
	* Response: No permission to read user

* Read user 123 successfully with user 123 which isn't admin
	* Response: 123,456,0,Rafael,+554898888-8888,rafael@alevato.com,Sunday,Saturday,08:30,23:30\n

* Get all users successfully. The list is 123 and 487
	* Response: 123,Rafael,+554898888-8888,rafael@alevato.com\n487,John,+554898888-8888,john@doe.com\n

* Checkout successfully with user 487
	* Response: Checked-out with success

* Checkout successfully with user 123
	* Response: Checked-out with success

### Update user:
* Try to update user 487 with wrong id format
	* Response: Input line in the wrong format

* Try to update user 487 with wrong week day format
	* Response: Invalid input format

* Try to update user 487 with wrong time format
	* Response: Invalid input format

* Try to update user 487 with missing inputs
	* Response: Input line in the wrong format

* Get all users successfully. The list is empty.
	* Response: 

* Update user 487 successfully with user 487 before checking in (in case of server failure)
	* Response: User updated

* Try to update user 837 which doesn't exist with user 487
	* Response: User not found

* Try to update user 487 with user 123 which isn't admin before checking in (in case of server failure)
	* Response: No permission to update user

* Update user 123 successfully with user 123 which isn't admin
	* Response: User updated

* Get all users successfully. The list is 123 and 487.
	* Response: 123,Kupas,+554898888-8888,ygor@kupas.com\n487,Ruan,+554898888-8888,ruan@molgero.com\n

* Update user 123 successfully with user 487
	* Response: User updated

* Get all users successfully. The list is 123 and 487.
	* Response: 123,Rafael,+554898888-8888,rafael@alevato.com\n487,Ruan,+554898888-8888,ruan@molgero.com\n

* Checkout successfully with user 487
	* Response: Checked-out with success

* Checkout successfully with user 123
	* Response: Checked-out with success

### Checkin:
* Try to checkin with non-existing user
	* Response: User not found

* Try to checkin with wrong password
	* Response: Password do not match

* Get all users successfully. The list is empty.
	* Response: 

* Checkin successfully with user 487
	* Response: Checked-in with success,admin

* Checkin successfully with already checked-in user 487
	* Response: Checked-in with success,admin

* Checkin successfully with user 123
	* Response: Checked-in with success,user

* Get all users successfully. The list has user 123 and 487.
	* Response: 123,Rafael,+554898888-8888,rafael@alevato.com\n487,Ruan,+554898888-8888,ruan@molgero.com\n

### Checkout:
* Checkout successfully with user 487
	* Response: Checked-out with success

* Checkout successfully with user 123
	* Response: Checked-out with success

* Get all users successfully. The list is empty.
	* Response: 

* Checkout successfully with user 487 before checking in (in case of server failure)
	* Response: Checked-out with success

* Try to checkout with user 487 before checking in (in case of server failure) with non-existing id
	* Response: User not found

* Try to checkout with user 487 before checking in (in case of server failure) with wrong password
	* Response: Password do not match

* Get all users successfully. The list is empty.
	* Response: 

### Open door:
* Open door successfully with user 487 before checking in (in case of server failure)
	* Response: Door opened

* Get all users successfully. The list has user 487.
	* Response: 487,Ruan,+554898888-8888,ruan@molgero.com\n

* Checkout successfully with user 487
	* Response: Checked-out with success

* Get all users successfully. The list is empty.
	* Response: 

* Try to open door with non-existing user before checking in (in case of server failure) with non-existing id
	* Response: User not found

* Try to open door with user 487 before checking in (in case of server failure) with wrong password
	* Response: Password do not match

* Get all users successfully. The list is empty.
	* Response: 

* Checkin successfully with user 487
	* Response: Checked-in with success,admin

* Open door successfully with user 487
	* Response: Door opened

* Get all users successfully. The list has user 487.
	* Response: 487,Ruan,+554898888-8888,ruan@molgero.com\n

* Checkout successfully with user 487
	* Response: Checked-out with success

### Delete user:
* Try to delete user 837 which doesn't exist with user 487 before checking in (in case of server failure)
	* Response: User not found

* Try to delete user 487 with user 123 which isn't admin before checking in (in case of server failure)
	* Response: No permission to delete user

* Get all users successfully. The list has user 123 and 487.
	* Response: 123,Rafael,+554898888-8888,rafael@alevato.com\n487,Ruan,+554898888-8888,ruan@molgero.com\n

* Delete user 123 successfully with user 487
	* Response: User deleted

* Checkout successfully with user 123
	* Response: Checked-out with success

* Try to checkin with user 123. This will fail because user don't exist anymore
	* Response: User not found

* Get all users successfully. The list has user 487.
	* Response: 487,Ruan,+554898888-8888,ruan@molgero.com\n

* Create successfully user 123 again
	* Response: User created

* Delete user 123 successfully with user 123
	* Response: User deleted

* Delete user 487 successfully with user 487
	* Response: User deleted

* Create successfully first user 487 again
	* Response: User created


### Test Performance

The runtime of this test in the raspberry pi is 0.046512 seconds.


# Integration betweeen server and smartphone:

As the tests above were ran, the following tests are just to mainly test the app and the connection with the server.

The tests above must be ran in succession.

* Get all active users
* Try to checkin with a user with a non-existing id
* Try to checkin with wrong password
* Checkin successfully with a common user
* Open door successfully
* Checkout successfully
* Checkin successfully with an admin user
* Try to create a user with wrong input
* Create a user successfully
* Read the created user successfully
* Update the created user successfully
* Read the created user successfully
* Delete the created user successfully
* Read the created user successfully
* Open door successfully
* Checkout successfully