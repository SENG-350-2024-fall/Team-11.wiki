### Availability Tactic: Timestamp as an Availability Tactic

#### 1. Questions for Assessment:
- Does the data remain accessible even after the user closes the application or refreshes the page?
- Can users access their evaluation history without an internet connection?
- Are each user's recommendations isolated from others to maintain privacy?

#### 2. Selected Architecture Tactic:
**Timestamp as an Availability Tactic:** Utilizing timestamps to log recommendations allows users to reference previous evaluations without impacting the system's availability for others.

#### 3. Manifestation in Design:
A JavaScript array, evaluationHistory, is implemented to store each user's recommendations along with their respective timestamps upon evaluation. This structure ensures that every recommendation is tied to the time it was made. The data remains accessible only to the user who made the evaluation, thereby upholding privacy and preventing interference with other users’ data.

#### 4. Testing Plan:
**Observation:** After integrating the timestamp mechanism, I will test the functionality by submitting multiple evaluations. I will observe if the recommendations and their corresponding timestamps are displayed accurately for the user. I will also verify that the history is correct and that users can only access their own recommendations.

### Availability Tactic: Retry as an Availability Tactic
#### 1. Questions for assessment:
- How does the retry tactic impact user experience during retries?
- Does the user receive clear feedback on the success or failure of prescription submission, particularly during retries?


#### 2. Selected Architecture Tactic:
**Retry as an Availability tactic:** Implementing a retry mechanism improves the reliability of the prescription submission process by allowing multiple attempts to complete the operation, in case of transient failures. This ensures that users are not negatively affected by temporary issues such as database unavailability.

#### 3. Manifestation in Design:
The retry mechanism is built into the submitPrescription function. Specifically:
- Asynchronous execution: enables use of await for handling promises
- Retry logic: a retry function is created, which accepts a function to execute and implements logic for retries. It attempts to call the provided function multiple times with a delay if errors occur.
- User Feedback: Upon submission, the user is informed of the result through the result div. If successful, a confirmation message is displayed. If all retries fail, an error message is shown.

#### 4. Testing Plan
To test the functionality of the retry mechanism, I will simulate successful and failed submission attempts and ensure retry mechanism activates, and correct error messages are shown on failure.

