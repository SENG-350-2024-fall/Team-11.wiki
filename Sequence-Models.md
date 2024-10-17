Create a minimum of **five** extensive and detailed sequence diagrams to illustrate the interactions within the system. 

Each diagram should represent a specific user action or process. These diagrams should depict the sequence of events, interactions between objects, and flow of information at each stage, ensuring a comprehensive understanding of how the system operates during these critical functions. 

Please add a textual explanation (not just the diagrams).

## Login Function

![Login-Picture-Error](https://github.com/SENG-350-2024-fall/Team-11/blob/e3cd4444eb549cee4027d6c410bd28dc6d32fd1e/Milestone2/Login_Sequence.png)

The login feature’s sequence diagram illustrates the interaction between the Patient, the Mister Ed System, and the Database. The login process involves the following steps: <Br>

1. The Patient accesses the website and clicks the “Log In” button. <Br>
2. The Patient enters their email and password. <Br>
3. The Patient clicks the “Log In” button to submit their credentials. <Br>
4. The system verifies the credentials with the Database. <Br>
5. If the credentials are correct, the system grants the Patient access to their account. <Br>
6. If the credentials are incorrect, the system displays an error message. <Br>

## Triage Function
![triage-diagram](https://github.com/SENG-350-2024-fall/Team-11/blob/897b6d8369d0ce89f3df416847d822114707094a/Milestone2/triageseqv2.drawio.png)

The triage system sequence diagram shows the interactions between the Patient, the Mister Ed System, the Triage system, and the Database. This diagram assumes the patient is logged in when accessing the Mister Ed System. The triage process involves the following steps: <br>

1. The patient accesses the website and clicks the "Enter symptoms" button <br>
2. The system displays the symptom entering interface <br>
3. The patient enters their symptoms and clicks "Submit" <br>
4. The Ed system submits patient's symptoms to the Triage system <br>
5. The triage system retrieves triage criteria (algorithms, etc) from the Database <br>
6. The triage system processes the symptoms and sends results to the Ed system <br>
7. The Mister Ed system displays the triage results <br>
8. The patient selects from one or more care options
9. The Mister Ed system displays the facility and/or contact information for the chosen care option
