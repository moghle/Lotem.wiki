<img src = "https://i.ibb.co/VxxgCgn/Use-Case-Diagram1.jpg" />


**1- Name: Register or login**

*Brief description: this use case helps in signing up or signing in.

*Actors: client and DB.

*Preconditions:  
A valid phone number or email, and a password.


*Basic flow:
Client initiates the use case by opening the application
User clicks on the login button
A valid username and password need to be entered and verified.
The user is then taken to the main screen 


*Alternate flows:
If the client chooses the register button, a valid username and a password should be created 
A city must be chosen also as a part of registering.


*Exception flow:
If the username or the password entered are wrong and didn’t pass on the verification, a message pops “Wrong username or password entered!”


*Post-conditions: 
If ‘login’ was chosen, the user can move to the main  screen
If ‘register’ was selected, the user will have a new verified account and added to the DB

---------------------------------------------------------------------------------------------------------------------

**2- Name: Create a group**


*Brief description: the user can create a new group, or delete it. 


*Actors: users


*Preconditions: 
 The user creating the group and the members added must have a 
valid account and be an active user
At least two members should be added in addition to the admin (the group creator) in order for the group to be created

*Basic flow: 
The user clicks on “Create a new group” button
A page with a few fields is shown for the user to fill (name of group, a brief description of the group)
A list with the members of the super-group appears
The user can select participants from the list (to be added to the group)
The user clicks on the “Done” button when he finishes

*Alternate flows:
The brief description field of the group can be empty

*Exception flow:
If less than two members were added, an error message pops “A minimum of two members should be selected from the list”
If no title is inserted in the field, an error message pops “A title should be written”

*Post-conditions: a group is created

---------------------------------------------------------------------------------------------------------------------

**3- Name: create an event**

*Brief description: An event can be created via the calendar .It has two types (local and national events).

*Actors: users and DB.

*Preconditions:  the user should be logged in and active

*Basic flow: 
The user should navigate to the calendar page.
The user chooses a date from the calendar.
The user clicks on the “create  an event” button
The user selects if this is a national or a  local event  by clicking on their  buttons
The user should fill the required fields (a name for the event, a brief description, setting (time and location)

*Alternate flows:


*Exception flow:
The date chosen should be valid 
If an event with the same ID already exists, an error message appears “This event is already created”

*Post-conditions: 
The user can view the event on the calendar
A new group is created for the event
Every user in the location of the created event  will receive a request to join the event’s group.

