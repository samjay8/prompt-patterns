# Objective: Extract structured data from unstructured input

### Unstructured Texts:
"John Doe, age 29, lives in Paris and works as a software engineer."

---
Aisha Rahman, born 12 July 1995 in Kuala Lumpur, Malaysia, is a software engineer at Google specializing in artificial intelligence. She earned a computer science degree from National University of Singapore. Fluent in Malay and English, she volunteers teaching coding to girls and enjoys photography, marathon running, and traveling across Southeast Asia.

---

### A Template Prompt:
"Extract the following fields from the text: Name, Age, Location, Occupation. Return the output in JSON format."

---
### Model output 1:
```json
{
  "Name": "John Doe",
  "Age": 29,
  "Location": "Paris",
  "Occupation": "Software Engineer"
}
```

---
### Model Output 2:
```json
{
  "Name": "Aisha Rahman",
  "Age": 30,
  "Location": "Kuala Lumpur, Malaysia",
  "Occupation": "Software Engineer at Google specializing in Artificial Intelligence"
}
```

---

### Review:
There is conistency across two inputs, returning required information in an unstructured text in json format.
