Welcome to the Team-11 wiki!


![Medical information System use case diagram drawio](https://github.com/SENG-350-2024-fall/Team-11/blob/7cd72ef57fbe6b5f47fc4a78bfed3a7e3877d810/Medical%20information%20System%20use%20case%20diagram.drawio.png)

[Edit diagram](https://app.diagrams.net/?mode=github#HSENG-350-2024-fall%2FTeam-11%2Fmain%2FMedical%20information%20System%20use%20case%20diagram.drawio.png)

# **1. System Description**


# **2. Use Case View**

## **Primary Actors**
- **Patient**

- **Emergency Department (ED)**

- **Primary Care Clinic (GP)**

- **Nurse**

- **Chemist**

- **Admin**

---

Patient
Register: Sign up for the Mister Ed system to create a personal profile.
Undergo Virtual Triage (VT): Complete an online assessment to determine the urgency of their condition.
Choose Options: Based on the VT results, decide whether to visit the ED, go to a GP, take over-the-counter medication, or contact a nurse/clinician hotline.
Log In/Log Out: Access the system to update personal information, check triage results, and log out when done.
Receive Notifications: Get alerts about the best time and location to visit the ED if necessary.


| Use Case     | 1.1 Patient registers account                                                                                                                                                                                                                                                                                      |
|--------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Description  | Patient creates an account with Mister MD                                                                                                                                                                                                                                                                          |
| Actors       | Patient                                                                                                                                                                                                                                                                                                            |
| Assumptions  | Patient lives in an area serviced my Mister MD Patient is alive Patient has an internet connection Patient has an email                                                                                                                                                                                            |
| Steps        | 1. Patient accesses website  <br>2. Patient clicks “create account” button <br>3. Patient inputs their name <br>4. Patient inputs their location <br>5. Patient inputs their email <br>6. Patient inputs their password <br>7. Patient confirms their password (second input) <br>8. Patient submits account creation request <br>9. Patient receives successful confirmation |
| Variations   | Patient may receive an unsuccessful account creation message in case of invalid information                                                                                                                                                                                                                        |
| NF           | Fault Tolerance: Patients' data must remain secure.                                                                                                                                                                                                                                                                |
| Issues       | Can a patient input a phone number in case they do not have reliable wifi or if it is a more reliable method of contact?                                                                                                                                                                                           |


| Use Case     | 1.2 Patient logs in                                                                                                                                                    |
|--------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Description  | Patient logs into their account                                                                                                                                        |
| Actors       | Patient                                                                                                                                                                |
| Assumptions  | Patient has an account Patient has internet connection                                                                                                                 |
| Steps        | 1. Patient accesses website <br>2. Patient clicks “log in” button <br>3. Patient inputs email <br>4. Patient inputs password <br>5. Patient clicks new “log in” button <br>6. Patient accesses their account |
| Variations   | N/A                                                                                                                                                                    |
| NF           | N/A                                                                                                                                                                    |
| Issues       | What if the system is down? What if something happens to the internet connection during the log in process?                                                            |


| Use Case     | 1.3 Patient needs care                                                                                                                                                                                                                                                                                                                         |
|--------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Description  | Patient needs care, and will be using the website to determine what degree of care they need                                                                                                                                                                                                                                                   |
| Actors       | Patient, anyone for end goal                                                                                                                                                                                                                                                                                                                   |
| Assumptions  | Patient is in need of care or aid. Patient has access to the website. Patient has an account The website is running.                                                                                                                                                                                                                           |
| Steps        | 1, Patient accesses website  <br>2. Patient logs in <br>3. Patient logs symptoms <br>4. Patient submits symptoms to system <br>5. Patient clicks “Triage” <br>6. Patient is given suggestion(s) for care, **or** Patient is given an estimated wait time for care suggestions                                                                                                             |
| Variations   | N/A                                                                                                                                                                                                                                                                                                                                            |
| NF           | List of non-functional requirements that the use case must meet.                                                                                                                                                                                                                                                                               |
| Issues       | What happens if patient lies, exaggerates,or excludes symptoms? How can we take input of symptoms? How can we assure all symptoms are treated, even bizarre ones? How can we ensure patients are inputting symptoms in a uniform enough way (ie describing something as “buzzing” vs “ringing” vs etc)? How do we account for medical history? |


| Use Case     | 1.4 Patient chooses care options                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
|--------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Description  | Allow patient to make an informed decision on which care option is the best for them at the time.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| Actors       | Patient                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| Assumptions  | Patient has submitted a virtual triage Patient fulfills all requirements outlined in 1.3 Patient is logged into their account                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| Steps        | 1. Patient views their virtual triage results <br>2. Patient views recommended options <br>3. Patient decides what option to take <br>&nbsp;&nbsp;&nbsp;&nbsp;IF (one option given AND patient chooses an option)<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Patient goes to suggested care facility<br>&nbsp;&nbsp;&nbsp;&nbsp;ELSE IF (multiple options given AND patient chooses an option)<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Patient chooses which care facility to go to<br>&nbsp;&nbsp;&nbsp;&nbsp;ELSE IF (patient is not in need of further care)<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Patient remains as they are<br>&nbsp;&nbsp;&nbsp;&nbsp;ELSE IF (patient chooses none of the options)<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;IF (patient chooses a different care facility)<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Patient is responsible for dealing with that themselves<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ELSE IF (patent chooses to do nothing)<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Patient remains where they are, as they are<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;END<br>&nbsp;&nbsp;&nbsp;&nbsp;END<br>5. Patient waits at home for notification to go to care facility, orPatient heads to care facility to wait there |
| Variations   | Use case may end in step 4 if patient chooses none of the given options                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| NF           | N/A                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| Issues       | Can we provide an estimated wait time for each care option?                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |


| Use Case     | 1.5 Patient logs out                                                                                         |
|--------------|--------------------------------------------------------------------------------------------------------------|
| Description  | 1.5 Patient logs out of their account                                                                        |
| Actors       | Patient                                                                                                      |
| Assumptions  | Patient has an account Patient has internet connection Patient is currently logged into their account        |
| Steps        | 1. Patient clicks on log out button<br>2. Patient is logged out                                              |
| Variations   | N/A                                                                                                          |
| NF           | N/A                                                                                                          |
| Issues       | What if the system is down? What if something happens to the internet connection during the log out process? |

**Use Case**  
5.1 Chemist_Log_in

**Description**  
Process for a Chemist/Pharmacist to securely log into the Mister Ed system to access patient prescriptions and other essential data.

**Actors**  
Chemist (primary)

**Assumptions**  
- Chemists have valid credentials and accounts within the Mister Ed system.  
- Multi-factor authentication (MFA) is enabled for enhanced security.  
- The system is accessible and functioning properly.

**Steps**  
1. Chemist navigates to the Mister Ed system login page.  
2. Chemist enters their username and password.  
3. The system verifies the credentials.  
4. **IF the credentials are correct THEN**  
   4.1 The system prompts for MFA (e.g., an authentication code sent via SMS or an authenticator app).  
   4.2 Chemist enters the authentication code.  
   4.3 The system grants access to the Chemist’s dashboard, showing options such as "View Prescriptions" or "Filter Prescriptions."  
5. **IF the credentials or MFA code are incorrect THEN**  
   5.1 The system displays an error message and allows the Chemist to retry.  
   5.2 The Chemist may select the "Forgot Password" option to reset their password if needed.

**Variations**  
- If MFA is disabled or not required, the system will proceed directly to the dashboard after credential verification.  
- The Chemist may attempt to log in multiple times if they fail, and after a number of failed attempts, the system may temporarily lock the account for security reasons.  
- Password reset functionality may send an email to the Chemist with instructions for resetting their password.

**Non-Functional Requirements**  
- Security: All login credentials and authentication codes must be transmitted over encrypted connections (e.g., HTTPS).  
- Performance: The login process, including MFA, should take no longer than 10 seconds.  
- Availability: The system should be accessible 24/7.

**Issues**  
- How should the system handle repeated failed login attempts?  
- What should happen if the Chemist does not have access to their MFA device?  
- Should the system alert Chemists if there are login attempts from unknown locations or devices?

---

**Use Case**  
5.2 Chemist_Log_Out

**Description**  
Chemist/Pharmacist logs out of the Mister Ed system to securely end their session and prevent unauthorized access.

**Actors**  
Chemist (primary)

**Assumptions**  
- The Chemist is logged into the system and has completed their tasks.  
- The system requires an explicit logout to end the session.

**Steps**  
1. Chemist selects the “Logout” option from the system’s menu.  
2. The system ends the active session and logs out the Chemist.  
3. The system redirects the Chemist to the login page.  
4. The system ensures that no session data or personal information is stored on the device or browser, clearing cookies and temporary data.  
5. Chemist receives confirmation that the logout was successful.

**Variations**  
- The Chemist may be automatically logged out after a period of inactivity (e.g., 15 minutes of no activity).

**Non-Functional Requirements**  
- Security: Logout actions must completely clear session information and prevent re-access without a new login.  
- Performance: The logout process should take no longer than 5 seconds.

**Issues**  
- What happens if a Chemist forgets to log out and leaves the system active on a shared device?

---

**Use Case**  
5.3 Receive_Prescriptions

**Description**  
Receive prescriptions from Primary Care Clinics or Emergency Departments for the patients after they have undergone virtual triage.

**Actors**  
- Primary Actor: Chemist/Pharmacist  
- Secondary Actor: Primary Care Clinics, Emergency Departments

**Assumptions**  
- Chemists have access to the Mister Ed System and the ability to view electronic prescriptions.

**Steps**  
1. **IF Chemist has logged into the system THEN**  
   1.1 The system sends a notification to the Chemist when a new prescription is generated.  
   1.2 Chemist clicks on Notification.  
2. **ELSE**  
   1.3 Chemist selects the login option.  
   1.4 System prompts the Chemist to enter their account credentials.  
   1.5 Chemist provides the account credentials.  
   1.6 The system authenticates the Chemist.  
   1.7 Chemist selects “View Prescriptions” option.  
   1.8 Chemist selects the relevant prescription.  
3. The system opens the prescription details, including medication, dosage, and patient information.

**Variations**  
- The Chemist may receive the notification via email, mobile app, or in-system alert, depending on their preferred method of communication.  
- A mobile or desktop version of the notification might vary in how it displays information.

**Non-Functional Requirements**  
- Performance: Notifications must be received within 5 minutes of the prescription generation.  
- Fault Tolerance: The system must handle network or system failures and allow the Chemist to resume the session without data loss.

**Issues**  
- What protocol should be followed if the prescription requires immediate modification (especially for urgent medications)?

---

**Use Case**  
5.4 Dispense_Medication

**Description**  
Dispenses medication after reviewing and approving a prescription received via the Mister Ed system.

**Actors**  
- Primary Actor: Chemist/Pharmacist  
- Secondary Actor: Primary Care Clinics, Emergency Departments, Patient

**Assumptions**  
- Chemist has access to the Mister Ed System and is logged in.  
- Prescriptions received through the system are valid and approved by a healthcare provider.

**Steps**  
1. Chemist selects “View Prescriptions” option.  
2. The System shows the list of prescriptions.  
3. **REPEAT**  
   3.1 Chemist selects the specific patient’s prescription to review.  
   3.2 Chemist checks for the availability of the medication in stock.  
   3.3 **IF medication is available THEN**  
      3.3.1 Chemist prepares the medication for dispensing.  
      3.3.2 Chemist logs the action in the system and confirms the dispensing.  
      3.3.3 The system notifies the patient that the medication is ready for pickup.  
   3.4 **ELSE**  
      3.3.4 Chemist notifies the patient and healthcare provider about the unavailability of the medication and suggests alternatives.  
   **UNTIL all prescriptions are processed.**

**Variations**  
- Patients may request the delivery of medications instead of pickup.  
- Prescription adjustments may be required in cases of allergies.

**Non-Functional Requirements**  
- Performance: Medication dispensing must be confirmed within 2 minutes of preparation.  
- Reliability: System logging of dispensed medications must be 100% accurate to ensure compliance with healthcare regulations.

**Issues**  
- How should the system handle medication stock discrepancies between physical inventory and system data?

---

**Use Case**  
5.5 Offer_Advice

**Description**  
Give advice on over-the-counter medications and their proper use after patients have undergone Virtual Triage.

**Actors**  
- Chemist (primary)  
- Patient

**Assumptions**  
- Both the Chemist and the patient have access to and are logged into the Mister Ed system.  
- The Virtual Triage system has assessed the patient’s condition and determined that OTC medication may be an appropriate treatment option.

**Steps**  
1. Patient clicks on “My Prescriptions” and selects the “Advice Needed” option.  
2. Chemist receives in-app notification that prescription status has changed for this particular prescription.  
3. Chemist selects “View prescriptions” and chooses this particular prescription.  
4. Chemist adds advice in the comment section and clicks the “send advice to patient” option.  
5. The system notifies the patient that advice has been received and updates the record.

**Non-Functional Requirements**  
- Performance: All advice requests should be addressed within 5 minutes for urgent cases.  
- Security: All communications and advice logs must be encrypted and stored securely.

**Issues**  
- What should the protocol be if the patient disagrees with or has questions about the Chemist’s advice?

---

**Use Case**  
5.6 Filter_Prescriptions

**Description**  
Chemist/Pharmacist can filter and organize prescriptions based on various criteria (e.g., urgency, medication type, or prescription status) within the Mister Ed system to prioritize tasks and ensure efficient prescription management.

**Actors**  
Chemist (primary)

**Assumptions**  
- Chemists and EDs/Clinics have access to the Mister Ed System and are logged in.

**Steps**  
1. Chemist logs into the Mister Ed system.  
2. Chemist selects the “View Prescriptions” section.  
3. The system displays the list of all active, pending, and resolved prescriptions.  
4. Chemist clicks the “Filter” option.  
5. The system shows a variety of filtering criteria such as:  
   - Urgency, Medication Type, Prescription Status, ready to dispense, Date of Prescription, Medication Availability, Patient Name, and Prescription Received Date.  
6. Chemist selects one or more filter criteria to organize prescriptions and selects “Sort Prescriptions.”  
7. The system displays the filtered list of prescriptions based on the selected criteria.

**Variations**  
- The Chemist may save a custom filter for repeated use, especially for commonly used criteria like "Urgent Prescriptions."  
- The Chemist may apply multiple filters simultaneously (e.g., prescriptions for patients over a certain age or for a specific medication).

**Non-Functional Requirements**  
- Performance: The filtering process should take no more than 2 seconds to apply and display results.  
- Usability: Filters must be easily configurable and customizable to accommodate various workflow preferences.  
- Scalability: The system should handle large volumes of prescriptions without performance degradation.

**Issues**  
- Should the system recommend filters based on time-sensitive prescriptions or Chemist preferences?

---

**Use Case**  
5.7 Coordinate_with_Healthcare_providers

**Description**  
Chemist communicates with EDs or Clinics to resolve issues related to prescriptions or medication availability.

**Actors**  
- Chemist (primary)  
- Primary Care Clinics  
- Emergency Departments

**Assumptions**  
- Chemists and EDs/Clinics have access to the Mister Ed System and are logged in.  
- The system supports secure, real-time communication between Chemists and healthcare providers.

**Steps**  
1. Chemist selects “View prescriptions” and chooses a particular prescription that requires clarification with healthcare providers.  
2. Chemist selects the "Coordinate with Provider" option from the prescription review screen of that prescription.  
3. The system displays a list of healthcare providers associated with the patient’s prescription.  
4. Chemist selects the appropriate provider to communicate with.  
5. The system opens a secure communication window for messaging or video calls.  
6. Chemist composes a message or initiates a call to discuss prescription details (e.g., clarify dosage, confirm allergies, or suggest alternatives).  
7. **IF the provider responds THEN**  
   7.1 Chemist reviews the provider’s response and updates the prescription accordingly.  
8. **ELSE**  
   7.2 The system prompts the Chemist to follow up or try an alternative communication method (e.g., phone or email).  
9. Chemist finalizes the prescription and notifies the patient of any updates, if necessary.

**Variations**  
- Providers may send updates to the prescription without requiring a Chemist's initial communication.

**Non-Functional Requirements**  
- Availability: The system should operate 24/7 for emergency situations and time-sensitive communications.  
- Reliability: The communication system must ensure secure and uninterrupted messaging or video calls.  
- Performance: Provider responses should be logged in the system within 1 minute of receipt.

**Issues**  
- What if the provider is unavailable due to scheduling or time zone differences?  
- What backup communication methods should be integrated in case the system fails?


**Use Case**  
6.1 Admin_Log_in

**Description**  
Process for an Admin to securely log into the Mister Ed system to access patient prescriptions and other essential data.

**Actors**  
Admin (primary)

**Assumptions**  
- Admin has valid credentials and accounts within the Mister Ed system.  
- Multi-factor authentication (MFA) is enabled for enhanced security.  
- The system is accessible and functioning properly.

**Steps**  
1. Admin navigates to the Mister Ed system login page.  
2. Admin enters their username and password.  
3. The system verifies the credentials.  
4. **IF** the credentials are correct **THEN**  
   4.1 The system prompts for MFA (e.g., an authentication code sent via SMS or an authenticator app).  
   4.2 Admin enters the authentication code.  
   4.3 The system grants access to the Admin’s dashboard.  
5. **IF** the credentials or MFA code are incorrect **THEN**  
   5.1 The system displays an error message and allows the Admin to retry.  
   5.2 The Admin may select the "Forgot Password" option to reset their password if needed.

**Variations**  
- If MFA is disabled or not required, the system will proceed directly to the dashboard after credential verification.  
- The Admin may attempt to log in multiple times if they fail, and after a number of failed attempts, the system may temporarily lock the account for security reasons.  
- Password reset functionality may send an email to the Admin with instructions for resetting their password.

**Non-Functional Requirements**  
- Security: All login credentials and authentication codes must be transmitted over encrypted connections (e.g., HTTPS).  
- Performance: The login process, including MFA, should take no longer than 10 seconds.  
- Availability: The system should be accessible 24/7.

**Issues**  
- How should the system handle repeated failed login attempts?  
- What should happen if the Admin does not have access to their MFA device?  
- Should the system alert Admins if there are login attempts from unknown locations or devices?

---

**Use Case**  
6.2 Admin_Log_Out

**Description**  
Admin logs out of the Mister Ed system to securely end their session and prevent unauthorized access.

**Actors**  
Admin (primary)

**Assumptions**  
- The Admin is logged into the system and has completed their tasks.  
- The system requires an explicit logout to end the session.

**Steps**  
1. Admin selects the “Logout” option from the system’s menu.  
2. The system ends the active session and logs out the Admin.  
3. The system redirects the Admin to the login page.  
4. The system ensures that no session data or personal information is stored on the device or browser, clearing cookies and temporary data.  
5. Admin receives confirmation that the logout was successful.

**Variations**  
- The Admin may be automatically logged out after a period of inactivity (e.g., 15 minutes of no activity).

**Non-Functional Requirements**  
- Security: Logout actions must completely clear session information and prevent re-access without a new login.  
- Performance: The logout process should take no longer than 5 seconds.

**Issues**  
- What happens if an Admin forgets to log out and leaves the system active on a shared device?

---

**Use Case**  
6.3 Manage_User_Accounts

**Description**  
Admin manages user accounts, including viewing, editing, or deleting accounts within the Mister Ed system.

**Actors**  
- Primary Actor: Admin  
- Secondary Actor: Primary Care Clinics, Emergency Departments, Patient, Nurse, Chemist

**Assumptions**  
- Admin is logged into the system with the necessary permissions.  
- Admin has access to the user management module.

**Steps**  
1. Admin logs into the Mister Ed system.  
2. Admin navigates to the “User Management” section.  
3. Admin views the list of user accounts.  
4. **IF** Admin wants to add a new user **THEN**  
   4.1 Admin clicks “Add New User.”  
   4.2 Admin fills in the required and optional fields in the new user form (e.g., username, role, contact information) and hits “Submit” when done.  
   4.3 System validates the information and adds the new user.  
   4.4 System confirms the user has been successfully added.  
5. **ELSE IF** Admin wants to view or edit an existing user **THEN**  
   5.1 Admin selects a specific user account from the list.  
   5.2 Admin clicks “Edit” beside the user account.  
   5.3 Admin views the user details and makes any necessary edits (e.g., role changes, contact updates).  
   5.4 Admin clicks “Save Changes” to update the user details.  
   5.5 System confirms the changes have been successfully saved.  
6. **ELSE IF** Admin wants to delete or disable an existing user **THEN**  
   6.1 Admin selects the specific user account from the list.  
   6.2 Admin clicks “Delete” or “Disable” beside the user account.  
   6.3 System prompts the Admin to confirm the action (e.g., “Are you sure you want to delete/disable this user?”).  
   6.4 **IF** Admin confirms **THEN**  
      6.4.1 System deletes or disables the user account.  
      6.4.2 System confirms the action has been successfully completed.

**Variations**  
- Admin may filter users by role, status (active/inactive), or other criteria to streamline the management process.  
- The Admin might encounter validation errors when adding or editing users (e.g., missing required fields, invalid email format).

**Non-Functional Requirements**  
- Security: Only authorized Admins should have access to user management features.  
- Audit: All actions, including additions, edits, and deletions, must be logged for tracking and compliance.  
- Performance: Actions should be processed within a few seconds to avoid delays in user management.

**Issues**  
- Is there any way for conflict resolution when multiple Admins are managing user accounts simultaneously?

---

**Use Case**  
6.4 View_Audit_logs

**Description**  
Admin views audit logs to monitor user activities and system changes.

**Actors**  
Primary Actor: Admin

**Assumptions**  
- Admin has access to audit logs and is logged in.

**Steps**  
1. Admin navigates to the “Audit Logs” section.  
2. Admin selects filters (e.g., date range, user type) to narrow down the logs.  
3. Admin reviews the logs, looking for specific actions or anomalies.  
4. **IF** suspicious activity is detected **THEN**  
   4.1 Admin marks the activity for further review.  
   4.2 Admin may initiate follow-up actions (e.g., password reset, user suspension).

**Variations**  
- Admin can export logs for offline review or compliance purposes.

**Non-Functional Requirements**  
- Performance: Logs should be accessible with minimal delay, even for large data sets.  
- Security: Only authorized Admins should be able to view or export logs.

**Issues**  
- How to handle logs that become too large over time? Archival or auto-cleanup policies may be needed.

---

**Use Case**  
6.5 Monitor_System_Performance

**Description**  
Admin monitors system performance, load, and user activity to ensure smooth operation.

**Actors**  
Primary Actor: Admin

**Assumptions**  
- Admin is logged into the system with performance monitoring access.

**Steps**  
1. Admin navigates to the “Performance Monitoring” dashboard.  
2. Admin reviews system metrics, including response times, server load, and user activity.  
3. **REPEAT**  
   3.1 Admin identifies any performance issues or bottlenecks.  
   3.2 **IF** performance drops below thresholds **THEN**  
      3.2.1 Admin initiates corrective actions.  
   **UNTIL** all performance checks are complete.

**Variations**  
- Admin can configure performance alerts.

**Non-Functional Requirements**  
- Real-Time Data: The dashboard must reflect near real-time data for effective monitoring.  
- Scalability: The system must handle high traffic without significant degradation.

**Issues**  
- Need to set thresholds for alerts if performance drops below acceptable levels.

---

**Use Case**  
6.6 Update_System_Configuration

**Description**  
Admin updates system settings, including notification preferences, user roles, and triage protocols.

**Actors**  
Primary Actor: Admin

**Assumptions**  
- Admin is logged in and has permissions to modify system settings.

**Steps**  
1. Admin accesses the “System Configuration” menu.  
2. Admin selects the module to update (e.g., Notifications, Triage Protocols).  
3. **REPEAT**  
   3.1 Admin makes the required changes (e.g., update notification frequency).  
   3.2 Admin reviews and validates the changes.  
   3.3 Admin saves the changes.  
   3.4 The system confirms the update was successful.  
   **UNTIL** all desired configurations are updated.

**Variations**  
- Some settings may require a system restart or refresh to take effect.

**Non-Functional Requirements**  
- Reliability: Configuration changes should not disrupt ongoing system operations.  
- Traceability: All changes should be logged with timestamps for audit purposes.

**Issues**  
- Managing potential conflicts when multiple Admins update configurations simultaneously.

# **3. Contributions**

