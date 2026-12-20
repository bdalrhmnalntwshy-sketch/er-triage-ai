# Smart ER Triage Assistant

## Summary
An AI-powered decision-support tool designed to help emergency room nurses prioritize incoming patients based on vital signs and chief complaints, reducing waiting times for critical cases.

## Background
Emergency departments often experience overcrowding, making rapid and accurate triage essential. Delays in identifying high-risk patients can lead to severe complications. This project aims to assist nurses—not replace them—by providing a quick, standardized risk score upon patient arrival.

## How is it used?
When a patient arrives at the ER, the triage nurse enters basic data into the system:
- Vital signs (heart rate, blood pressure, oxygen saturation, temperature, respiratory rate)
- Chief complaint (e.g., chest pain, shortness of breath, trauma)
- Age and medical history

The model processes these inputs and suggests a triage priority level (e.g., Immediate, Urgent, Non-urgent) along with the key risk factors that triggered the alert.

## Data sources and AI methods
- **Data:** Anonymized historical ER triage records and electronic health records (EHR).
- **Method:** Supervised machine learning (classification models such as Logistic Regression or Decision Trees) trained to predict patient urgency levels.

## Challenges and Ethical Considerations
- **Data privacy:** Patient data must be anonymized and handled securely.
- **Bias & safety:** The model must be trained on diverse populations and should only act as an assistant; final clinical decisions always belong to the medical staff.
-
