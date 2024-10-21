Create an Entity-Relationship Diagram (ERD) to represent the system's data structure visually. 

Identify and define the system's key entities, attributes, and relationships. 

Ensure that primary and foreign keys are marked to demonstrate how data is related across different entities. 

Additionally, indicate the cardinality of the relationships (one-to-one, one-to-many, many-to-many) to clarify how entities interact with one another. This ERD will provide a solid foundation for understanding the system's database design and data flow. 

Please add a textual explanation (not just the diagrams).

![ER_diagram](https://github.com/SENG-350-2024-fall/Team-11/blob/main/Milestone2/ER_diagram.drawio.png)

## Entities:

### 1. Patient
**Attributes:** <br>
- Patient_username (Primary Key) <br>
- `Patient_email` <br>
- `Patient_password` <br>

## 2. Medical Records
**Attributes:** <br>
- `Diagnosis` <br>
- `Medication` <br>
- `Treatment` <br>
- `recordID` (Primary Key) <br>
- `dateOfEntry` <br>
- `doctorNotes` <br>

## 3. Nurse
**Attributes:** <br>
- `nurse_username` (Primary Key) <br>
- `nurse_email` <br>
- `nurse_password` <br>

## 4. Admin
**Attributes:** <br>
- `admin_username` (Primary Key) <br>
- `admin_email` <br>
- `admin_password` <br>

## 5. Audit Log (Associated with Admin)
**Attributes:** <br>
- `Timestamp` <br>
- `Action` <br>
- `logID` (Primary Key) <br>
- `user` <br>

## 6. Clinic
**Attributes:** <br>
- `clinic_username` (Primary Key) <br>
- `clinic_email` <br>
- `clinic_password` <br>

## 7. Chemist
**Attributes:** <br>
- `chemist_username` (Primary Key) <br>
- `chemist_email` <br>
- `chemist_password` <br>

## 8. Emergency Department
**Attributes:** <br>
- `Patient_queue` <br>
- `Ed_status` <br>

# Relationships:

## 1. Patient "has" Medical Records
- **Type:** One-to-One <br>
- **Description:** Each patient has one associated medical record, and each medical record belongs to only one patient. <br>

## 2. Nurse "attends to" Patients
- **Type:** Many-to-Many <br>
- **Description:** Multiple nurses can attend to the same patient, and each nurse can attend to multiple patients. <br>

## 3. Chemist "provides medication" to Patients
- **Type:** One-to-Many <br>
- **Description:** A chemist can provide medication to multiple patients, but each patient can receive medication from only one chemist at a time. <br>

## 4. Admin "manages" Patients
- **Type:** One-to-Many <br>
- **Description:** An admin manages multiple patient accounts, but each patient account is managed by one admin. <br>

## 5. Patient "consults with" Clinic
- **Type:** Many-to-One <br>
- **Description:** Multiple patients can visit a clinic, but each patient visits only one clinic at a time. <br>

## 6. Clinic "has" an Emergency Department
- **Type:** One-to-One <br>
- **Description:** Each clinic has one associated emergency department, and each emergency department belongs to only one clinic. <br>

## 7. Admin "maintains" Audit Logs
- **Type:** One-to-Many <br>
- **Description:** An admin maintains multiple audit logs, but each audit log is linked to a single admin. <br>

## 8. Nurse "sends prescription" to Chemist
- **Type:** Many-to-Many <br>
- **Description:** Multiple nurses can send prescriptions to multiple chemists, and each chemist can receive prescriptions from multiple nurses. <br>

