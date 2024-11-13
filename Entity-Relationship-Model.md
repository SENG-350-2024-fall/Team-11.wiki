Create an Entity-Relationship Diagram (ERD) to represent the system's data structure visually. 

Identify and define the system's key entities, attributes, and relationships. 

Ensure that primary and foreign keys are marked to demonstrate how data is related across different entities. 

Additionally, indicate the cardinality of the relationships (one-to-one, one-to-many, many-to-many) to clarify how entities interact with one another. This ERD will provide a solid foundation for understanding the system's database design and data flow. 

Please add a textual explanation (not just the diagrams).

![ER_diagram](https://github.com/SENG-350-2024-fall/Team-11/blob/3ca15a270a91c8d9cb44c95f00f9e70b24405ac8/Milestone2/ERD.png)

This Entity-Relationship Diagram (ERD) represents the structure of a healthcare system where various entities interact to manage patient care and operations. Admin plays a central role, managing Patient, Nurse, Chemist, EmergencyDepartment, and PrimaryCareClinic accounts. Patients undergo Triage based on their symptoms, which are evaluated through the Symptom entity. EmergencyDepartment and PrimaryCareClinic manage patient flow and referrals, while Nurse assists patients and Chemist handles prescriptions. The Prescription entity links Patient and Chemist, capturing medication details. This ERD captures the relationships and interactions between different roles and entities in the system.