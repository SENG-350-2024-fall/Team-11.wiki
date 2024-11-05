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

## Update patient data Function
![Update-patient data](https://github.com/SENG-350-2024-fall/Team-11/blob/main/Milestone2/Sequence_diagram.png)

The update-patient data sequence diagram shows interactions between the Mister ED system, patient records and database. The update-patient data process involves the following steps:<br>
1.	The nurse accesses the Mister ED website and clicks "Login."<br>
2.	The system verifies the login credentials (authentication).<br>
3.	After successful verification, the nurse enters the patient’s name.<br>
4.	The system queries the database to check if the patient is already registered.<br>
5.	If the patient exists, the system retrieves the patient’s record.<br>
6.	The nurse is able to view the patient’s report.<br>
7.	The nurse clicks "Update" to make changes to the report.<br>
8.	The nurse enters the new information and clicks "Save."<br>
9.	The system stores the new changes in the database.<br>
10.	Confirmation of successful data storage is sent back to the system.<br>
11.	The system displays the updated patient record.

## Update Patient Priority Function
![Error](https://github.com/SENG-350-2024-fall/Team-11/blob/c678979b557e2f3e2c7045658586a7deaeaac427/Milestone2/patient_update.png)

The Manage Patient Flow process in the "Mister Ed" system enables authorized ED workers to efficiently manage patient information and prioritize care based on urgency.

1. **Login**: Authorized users log into the Mister Ed website.
2. **Patient List**: Users view the patient queue, displaying priority levels based on urgency.
3. **Patient Details**: Users select a patient to view detailed information (symptoms, medical history, priority).
4. **Edit Queue**: Users can update the urgency level by clicking "Edit Priority" or cancel edits to return to the details view.
5. **Wait Time Update**: The system recalculates estimated wait times for patients after queue updates.
6. **End Process**: The process ends when users finish managing patients or exit the system.

## Create Appointments Function
![Error](https://github.com/SENG-350-2024-fall/Team-11/blob/main/Milestone2/newSequencediagram.drawio.png)
