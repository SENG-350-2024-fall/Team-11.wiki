Create an Entity-Relationship Diagram (ERD) to represent the system's data structure visually. 

Identify and define the system's key entities, attributes, and relationships. 

Ensure that primary and foreign keys are marked to demonstrate how data is related across different entities. 

Additionally, indicate the cardinality of the relationships (one-to-one, one-to-many, many-to-many) to clarify how entities interact with one another. This ERD will provide a solid foundation for understanding the system's database design and data flow. 

Please add a textual explanation (not just the diagrams).

![ER_diagram](https://github.com/SENG-350-2024-fall/Team-11/blob/main/Milestone2/ER_diagram.drawio.png)

Entities:
1.	Patient
o	Attributes:
	Patient_username (Primary Key)
	Patient_email
	Patient_password
2.	Medical Records 
o	Attributes:
	Diagnosis
	Medication
	Treatment
	recordID (Primary Key)
	dateOfEntry
	doctorNotes
3.	Nurse
o	Attributes:
	nurse_username (Primary Key)
	nurse_email
	nurse_password
4.	Admin
o	Attributes:
	admin_username (Primary Key)
	admin_email
	admin_password
5.	Audit Log (Associated with Admin)
o	Attributes:
	Timestamp
	Action
	logID (Primary Key)
	user (The user whose action is logged)
6.	Clinic
o	Attributes:
	clinic_username (Primary Key)
	clinic_email
	clinic_password
7.	Chemist
o	Attributes:
	chemist_username (Primary Key)
	chemist_email
	chemist_password
8.	Emergency Department
o	Attributes:
	Patient_queue 
	Ed_status
Relationships:
1.	Patient "has" Medical Records
o	Type: One-to-One
o	Description: Each patient has one associated medical record, and each medical record belongs to only one patient.
2.	Nurse "attends to" Patients
o	Type: Many-to-Many
o	Description: Multiple nurses can attend to the same patient, and each nurse can attend to multiple patients.
3.	Chemist "provides medication" to Patients
o	Type: One-to-Many
o	Description: A chemist can provide medication to multiple patients, but each patient can receive medication from only one chemist at a time.
4.	Admin "manages" Patients
o	Type: One-to-Many
o	Description: An admin manages multiple patient accounts, but each patient account is managed by one admin.
5.	Patient "consults with" Clinic
o	Type: Many-to-One
o	Description: Multiple patients can visit a clinic, but each patient visits only one clinic at a time.
6.	Clinic "has" an Emergency Department
o	Type: One-to-One
o	Description: Each clinic has one associated emergency department, and each emergency department belongs to only one clinic.
7.	Admin "maintains" Audit Logs
o	Type: One-to-Many
o	Description: An admin maintains multiple audit logs, but each audit log is linked to a single admin.
8.	Nurse "sends prescription" to Chemist
o	Type: Many-to-Many
o	Description: Multiple nurses can send prescriptions to multiple chemists, and each chemist can receive prescriptions from multiple nurses.
