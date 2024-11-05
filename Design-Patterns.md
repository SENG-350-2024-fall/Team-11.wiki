### Template Method Design Pattern

**Overview:**
The Template Method design pattern defines a general algorithm in a base class while allowing subclasses to customize specific parts of the algorithm. This ensures a consistent overall process while providing flexibility for customization.

**Implementation in Our Design System:**
In our symptom evaluation system, the `SymptomEvaluator` class serves as the base class that outlines the steps for evaluating a patient's symptoms. The `evaluate()` method acts as the "template method" coordinating the evaluation process.

1. **Base Class:**
   - The `SymptomEvaluator` class includes the `evaluate()` method, which guides how the evaluation should proceed. This method defines the sequence of steps involved in evaluating symptoms.

2. **Steps Defined:**
   - The methods `assessSeverity()` and `makeRecommendation()` are defined in the `SymptomEvaluator` class, containing the logic for determining symptom severity and providing recommendations.

3. **Customization Example:**
   - The `SpecificSymptomEvaluator` class is a subclass of `SymptomEvaluator` that overrides `assessSeverity()` to implement custom logic for evaluating specific symptoms. This allows for tailored evaluations while reusing the overall structure provided by the base class.

This is the most suitable design pattern for this page because using this design pattern, new types of evaluators can be easily added by creating subclasses that implement specific logic without rewriting the entire evaluation process.
