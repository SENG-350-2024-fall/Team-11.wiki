| Admin View    |Chemist (Pharmacist) View  |
| :---          | :---          |
|Manages and assigns user roles |Context: Admin manages chemist user account and account access |
|Component: user login system |Component: user login system   |

| Admin View    |Emergency Department View  |
| :---          | :---          |
|Manages and assigns user roles |Context: Admin manages ED user account and account access |
|Component: user login system |Component: user login system   |

|Chemist (Pharmacist) View    |Primary Care Clinic (GP) View |
| :---          | :---          |
|Component: user login system |Component: user login system   |
|Context: Pharmacist interacts with PrescriptionService to provide medication to patients|Context: GP interacts with PrescriptionService to send prescriptions based on symptom evaluation to ED |
