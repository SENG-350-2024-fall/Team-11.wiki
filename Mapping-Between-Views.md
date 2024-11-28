
|[Component and Connecters View](https://github.com/SENG-350-2024-fall/Team-11/wiki/Component-and-Connecters-View) | [Module View (Class Diagram)](https://github.com/SENG-350-2024-fall/Team-11/wiki/Module-View-(Class-Diagram))                         |
|-----------------------------------------|------------------------------------------|
| Component: Symptom Evaluation System    | Elements: SymptomEvaluator, SpecificSymptomEvaluator |
| Component: Prescription Command System  | Elements: SubmitPrescriptionCommand, SubmitPrescriptionInvoker |
| Component: User Role System             | Elements: Role, Admin, Nurse, Patient, ED, Chemist, PrimaryCareClinic |
| Component: Database Adapter System      | Elements: DatabaseAdapter, AWSDatabase   |
| Component: Notification System          | Elements: NewPatient, Observer, IncommingPatientObservser |
<br>

| [Allocation View](https://github.com/SENG-350-2024-fall/Team-11/wiki/Allocation-View)| [Module View (Class Diagram)](https://github.com/SENG-350-2024-fall/Team-11/wiki/Module-View-(Class-Diagram)) |
|------------------------------------------|------------------------------------------|
| Hardware/Infrastructure Layer: AWS Cloud | Elements: AWSDatabase                    |
| Application Layer: Symptom Evaluation System | Elements: SymptomEvaluator, SpecificSymptomEvaluator |
| Application Layer: Prescription Command System | Elements: SubmitPrescriptionCommand, SubmitPrescriptionInvoker |
| Application Layer: Notification System   | Elements: NewPatient, Observer, IncommingPatientObservser |
| Application Layer: Database Adapter System | Elements: DatabaseAdapter                |
| Application Layer: User Role System      | Elements: Role, Admin, Nurse, Patient, ED, Chemist, PrimaryCareClinic |
<br>

| [Allocation View](https://github.com/SENG-350-2024-fall/Team-11/wiki/Allocation-View) | [Component and Connecters View](https://github.com/SENG-350-2024-fall/Team-11/wiki/Component-and-Connecters-View)  |
|----------------------------------------|--------------------------------------------------|
| Element: Application Layer             | Components: Symptom Evaluation System, Prescription Command System, Notification System, Database Adapter System, User Role System |
<br>

| [Admin View](https://github.com/SENG-350-2024-fall/Team-11/wiki/Admin-View)|[Chemist (Pharmacist) View ](https://github.com/SENG-350-2024-fall/Team-11/wiki/Admin-View) |
| :---          | :---          |
|Manages and assigns user roles |Context: Admin manages chemist user account and account access |
|Component: user login system |Component: user login system   |
<br>

| [Admin View](https://github.com/SENG-350-2024-fall/Team-11/wiki/Admin-View)  |[Emergency Department View](https://github.com/SENG-350-2024-fall/Team-11/wiki/Emergency-Department-View) |
| :---          | :---          |
|Manages and assigns user roles |Context: Admin manages ED user account and account access |
|Component: user login system |Component: user login system   |
<br>

|[Chemist (Pharmacist) View ](https://github.com/SENG-350-2024-fall/Team-11/wiki/Admin-View)  |[Primary Care Clinic (GP) View](https://github.com/SENG-350-2024-fall/Team-11/wiki/Primary-Care-Clinic-(GP)-View)|
| :---          | :---          |
|Component: user login system |Component: user login system   |
|Context: Pharmacist interacts with PrescriptionService to provide medication to patients|Context: GP interacts with PrescriptionService to send prescriptions based on symptom evaluation to ED |
<br>

|[Chemist (Pharmacist) View ](https://github.com/SENG-350-2024-fall/Team-11/wiki/Admin-View) |[Nurse View](https://github.com/SENG-350-2024-fall/Team-11/wiki/Nurse-View) |
| :---          | :---          |
|Component: user login system |Component: user login system   |
|Context: Pharmacist interacts with PrescriptionService to provide medication to patients |Nurses can interact with PrescriptionService to send prescriptions based on symptom evaluation to the ED |
<br>

|[Chemist (Pharmacist) View ](https://github.com/SENG-350-2024-fall/Team-11/wiki/Admin-View)    |[Emergency Department View](https://github.com/SENG-350-2024-fall/Team-11/wiki/Emergency-Department-View) |
| :---          | :---          |
|Component: user login system |Component: user login system   |
|Context: Pharmacist interacts with PrescriptionService to provide medication to patients |ED user interacts with PrescriptionService to send prescriptions from the GP or Nurse user to the pharmacist|
<br>

|[Nurse View](https://github.com/SENG-350-2024-fall/Team-11/wiki/Nurse-View) |[Emergency Department View](https://github.com/SENG-350-2024-fall/Team-11/wiki/Emergency-Department-View)  |
| :---          | :---          |
|Component: user login system |Component: user login system   |
|ObserverImplementation interacts with SymptomEvaluator to notify nurses whenever patient symptoms are submitted.|ObserverImplementation interacts with SymptomEvaluator to notify ED whenever patient symptoms are submitted.|
<br>


|[Patient View](https://github.com/SENG-350-2024-fall/Team-11/wiki/Patient-View) |[Emergency Department View](https://github.com/SENG-350-2024-fall/Team-11/wiki/Emergency-Department-View) |
| :---          | :---          |
|Component: user login system |Component: user login system   |
|Component: SymptomEvaluator  |Context: ED user is notified whenever a new patient is submitted for evaluation through SymptomEvaluator. |
<br>


|[Patient View](https://github.com/SENG-350-2024-fall/Team-11/wiki/Patient-View)|[Chemist (Pharmacist) View ](https://github.com/SENG-350-2024-fall/Team-11/wiki/Admin-View) |
| :---          | :---          |
|Component: user login system |Component: user login system   |
|Context: pharmacist provide medication to patients  |Component: PrescriptionService    |
<br>


|[Patient View](https://github.com/SENG-350-2024-fall/Team-11/wiki/Patient-View) |[Primary Care Clinic (GP) View](https://github.com/SENG-350-2024-fall/Team-11/wiki/Primary-Care-Clinic-(GP)-View) |
| :---          | :---          |
|Component: user login system |Component: user login system   |
|Component: SymptomEvaluator   |GP evaluates patient symptoms submitted via SymptomEvaluator and decides the course of treatment. |
<br>


|[Patient View](https://github.com/SENG-350-2024-fall/Team-11/wiki/Patient-View) |[Nurse View](https://github.com/SENG-350-2024-fall/Team-11/wiki/Nurse-View)  |
| :---          | :---          |
|Component: user login system |Component: user login system   |
|SymptomEvaluator: patients submit symptoms using Symptom Evaluator |ObserverImplementation – function interacts with Symptom Evaluator to notify nurses whenever patient symptoms are submitted.   |
|Component: patient records      |Context:  nurses have access to modify patient records based on their interactions with patients  |
<br>


