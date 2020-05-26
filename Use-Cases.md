<img src = "https://i.ibb.co/VxxgCgn/Use-Case-Diagram1.jpg" />


**# 1- Name: Register**

*Brief description: signing up (new user).

*Actors: client and DB.

*Preconditions:
A valid phone number or email, and a password.

*Basic flow:
1. User choose the register button.

2. User choose to register via phone number.

3. Filling the needed information in the text fields.

4. Verification code is sent to the user (SMS).

5. The user put the verification code.


*Alternate flows:
Same steps as before the changes will be in step number: 2, 4.

2. User choose to register via phone number.

4. Verification code is sent to the user (email).

*Exception flow: 
In case there is any error in filling the information, a pop message appears telling the user the error.

*Post-conditions: new user is existed.

---------------------------------------------------------------------------------------------------------------------
**# 2- Name: Login**

*Brief description: signing in.

*Actors: client and DB.

*Preconditions:
Already existing account.

*Basic flow:

1. User choose the log in button.

2. Filling the username and password fields.

3. checking if the user existed in the database.

4. Main screen appears.

Alternative flow:

1. User choose the log in button.

2. clicks on “I forget my password”.

3. filling his username.

4. the app check how the user signed up (via email or phone number).

3. the app send an email or SMS to the user to restore his password.

*Exception flow: 
In case there is any error in filling the information, a pop message appears telling the user the error (wrong username/password).

*Post-conditions: user gain the right permissions to view the app.

---------------------------------------------------------------------------------------------------------------------

**# 3- Name: Create a group**

*Brief description:  add set of users to new group.

*Actors: users, DB

*Preconditions: an active user with privileges.

*Basic flow:
 
1. user click on “Create a new group” button.

2. filling the needed text fields (name of group, a brief description of the group).

3. select participants from the user list.

*Alternate flows: The brief description field of the group can be empty.

*Exception flow: (two flows).
If less than two members were added, an error message pops asking to add one more participant. 
If no title is inserted in the field, an error message pops “A title should be written”.

*Post-conditions: a group is created and added to the right place (in the section of GROUPS).

---------------------------------------------------------------------------------------------------------------------
**# 4- Name: create an event**

*Brief description: An event can be created via the calendar. It has two types (local and national events).

*Actors: users and DB.

*Preconditions: Active user with privileges.

*Basic flow: 

1. navigate to the calendar page. 

2. click on a date from the calendar.

3. user clicks on the “create an event” button.

4. choosing between national or a local event.

5. filling the required fields (a name for the event, a brief description, setting (time and location).

*Exception flow: ~in case there is already an event with the same ID; name, place, date.
 Pop message appears “This event is already created”.

*Post-conditions: a new event is created and can be seen by all the users.



