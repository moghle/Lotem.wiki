<img src = "https://i.ibb.co/kHHkcXn/Screenshot-112.png" />
1. **Name: Register or login**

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


