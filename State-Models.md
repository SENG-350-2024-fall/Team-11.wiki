Describe the stateful bahviour with a UML Statemachine. 

Make sure that the Statemachines can communicate with appropriate events (or messages) that are also consistent with your Sequence Diagrams and Activity Diagrams. There should be a minimum of **5** State Models. 

Please add a textual explanation (not just the diagrams).

## Login Function

<img src="https://github.com/SENG-350-2024-fall/Team-11/blob/e3cd4444eb549cee4027d6c410bd28dc6d32fd1e/Milestone2/Login_state.png" alt="Login-Picture-Error" width="300"/>

The diagram involves the following states:

1. Website Home State:
   - The process begins when the user lands on the Website Home page. Here, they have the option to start the login process by clicking the "Log In" button. This action transitions the system to the Log In Page.

2. Log In Page State:
   - Once in the Log In Page state, the user needs to enter their login credentials. First, they input their email address, moving the system to the EmailEntry state.
   - After entering their email, the user proceeds to input their password, which transitions the system to the PasswordEntry state.
   - Once both pieces of information are entered, the user clicks the "Log In" button, moving to the SubmitLogin state.

3. Verifying State:
   - At this point, the system enters the Verifying state, where it checks the provided credentials against the database.
   - There are two possible outcomes during this state:
     - If the credentials are correct, the state transitions to AccountAccess, indicating that the user has successfully logged in.
     - If the credentials are incorrect, the system moves to the ErrorState, indicating a login failure.

4. Account Access State:
   - If the verification is successful, the user gains access to their account, which leads to the AccountHome state. Here, the user can interact with various account features and settings.

5. Error State:
   - In the case of incorrect credentials, the ErrorState is activated. This state displays an error message to the user, encouraging them to try logging in again.
   - The user can then choose to return to the Log In Page to re-enter their credentials.

6. End State:
   - The flow concludes either when the user successfully accesses their account or decides to exit the login process from the AccountHome state.


## Virtual Triage Function
![Triage-Picture](https://github.com/SENG-350-2024-fall/Team-11/blob/079a8bad61b201bfed95c9f690e8c401a13f454b/Milestone2/triagestate.png)