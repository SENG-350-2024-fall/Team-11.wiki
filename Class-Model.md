This class diagram outlines the fundamental entities within the emergency department system, detailing their attributes, methods, and relationships. The diagram illustrates how these entities interact with one another, demonstrating the overall functionality and structure of the system. Each class plays a crucial role in facilitating efficient operations within the healthcare environment, ensuring a smooth flow of information and care processes.

![Error](https://github.com/SENG-350-2024-fall/Team-11/blob/e0917a07e299300b8fb414ab7179733a8da65514/Milestone2/Class_Diagram.png)

## Generalized Class: User

### Attributes
The User class serves as the foundation for all user-related entities in the system. Its attributes include:
- username: A unique identifier for each user.
- password: The user's authentication credential.
- email: The user's email address for communication and notifications.
- role: A UserRole that defines the type of user (e.g., Patient, Nurse, Admin).

### Methods
The methods associated with the User class are essential for user management and security:
- login(): Authenticates users to grant access to the system.
- logout(): Terminates the user session securely.
- passwordReset(): Facilitates the recovery or reset of user passwords.

## Specialized Class: Patient

### Inherits from
User

### Extra Methods
The Patient class extends the User class with additional functionalities necessary for patient interactions:
- register(): Enables patients to create an account and become part of the system.
- undergoVirtualTriage(): Allows patients to assess their health conditions remotely.
- chooseOptions(): Empowers patients to select appropriate treatment options based on their assessment results.
- receiveNotifications(): Notifies patients about their status and other pertinent information.
- viewTriageResults(): Provides patients access to their triage assessment outcomes.

### Relationships
Each Patient object is linked to multiple Medical Record objects, indicating the historical medical information related to the patient.

## Specialized Class: ED (Emergency Department)

### Attributes
The ED class encompasses the operational attributes of the emergency department:
- patient_queue: A list representing patients waiting for treatment.
- ed_status: A status indicator reflecting the current operational state of the ED.

### Extra Methods
The ED class includes methods crucial for patient management and operational oversight:
- managePatientFlow(): Orchestrates the movement of patients through the emergency care process.
- updateStatus(): Modifies the operational status of the ED based on current conditions.
- sendUpdateNotification(): Communicates status updates to patients in queue.
- generateReports(): Produces analytical reports on ED activities and patient care metrics.

## Specialized Class: Nurse

### Extra Methods
The Nurse class is tailored to support nursing activities and patient care:
- assistWithTriage(): Aids in the triage assessment of patients.
- followUpWithPatient(): Engages in follow-up care to monitor patient recovery.
- createAppointment(): Facilitates scheduling appointments for patients.
- updatePatientData(): Updates patient information based on new findings.
- checkWaitTime(): Assesses and communicates current wait times for patients.

## Specialized Class: Chemist

### Extra Methods
The Chemist class is focused on medication management and consultation:
- receivePrescription(): Processes prescriptions sent by healthcare providers.
- dispenseMedication(): Issues prescribed medication to patients.
- offerAdvice(): Provides counsel on medication use and potential side effects.
- filterPrescription(): Ensures that prescriptions comply with safety and legal standards.
- coordinateWithHealthcareProviders(): Collaborates with other healthcare professionals to optimize patient care.

## Specialized Class: Clinic

### Extra Methods
The Clinic class is designed for primary care interactions:
- receiveReferrals(): Accepts patient referrals from external healthcare providers.
- accessPatientHistory(): Retrieves comprehensive medical histories for ongoing care.
- provideCare(): Delivers primary healthcare services to patients.
- updatePatientHistory(): Incorporates new information into patient medical records.
- communicateWithED(): Maintains communication with the ED regarding patient status and referrals.

## Specialized Class: Admin

### Extra Methods
The Admin class oversees system administration and user management:
- viewUserAccount(): Accesses and reviews user account information.
- addUserAccount(): Creates new user accounts as needed.
- disableUserAccount(): Temporarily suspends user accounts when necessary.
- deleteUserAccount(): Permanently removes user accounts from the system.
- viewAuditLogs(): Reviews records of user actions to ensure accountability.
- updateSystemConfiguration(): Modifies system settings to enhance operational efficiency.

## Medical Record Object

### Attributes
The Medical Record object holds vital patient information:
- recordID: A unique identifier for each medical record.
- diagnosis: The medical diagnosis assigned to the patient.
- treatment: The treatment plan prescribed by healthcare providers.
- medications: A list detailing medications prescribed to the patient.
- doctorNotes: Observations and notes made by healthcare providers.
- dateOfEntry: The timestamp indicating when the record was created.

### Methods
The methods associated with Medical Record objects facilitate record management:
- addEntry(): Allows for the addition of new entries into the patient's medical record.
- updateRecord(): Updates existing information in the medical record.
- viewRecord(): Grants access to view the details of the medical record.

### Relationships
Each Patient object is linked to one or more Medical Record objects, ensuring a comprehensive history of the patient's medical background.

## Audit Log Object

### Attributes
The Audit Log object tracks user actions for security and accountability:
- logID: A unique identifier for each audit log entry.
- user: The User associated with the action performed.
- action: A description of the action taken by the user.
- timestamp: The date and time when the action occurred.

### Methods
The method associated with Audit Log objects supports action tracking:
- recordAction(): Captures and stores details of user actions within the system.
