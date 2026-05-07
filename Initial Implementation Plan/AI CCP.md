# Spring 2026

## Department of Computer Science

**Bahria University, Karachi Campus**

---

# ASSIGNMENT No. 3

## Complex Computing Problem

- **Course Title:** Artificial Intelligence
    
- **Course Code:** AIC 201
    
- **Class:** BS (AI)-4
    
- **Submission Deadline:** 17/05/2026
    
- **Instructor:** Dr. Humera Farooq
    
- **Marks:** 10
    

---

## Instructions

1. This is a complex computing problem assignment that you have to perform and submit in electronic form.
    
2. Do not alter the sequence of questions.
    
3. Presentation/Viva will be conducted for assessment.
    
4. Deadline will not be extended for any reason.
    
5. Submit the assignment in PDF format.
    
6. Any form of plagiarism, including usage of AI tools, will result in zero marks.
    
7. Do proper referencing wherever required.
    
8. Solution must be designed considering the following characteristics:
    

---

### Characteristics

|Characteristic|Description|
|---|---|
|**Depth of Analysis Required**|Requires a multifaceted understanding of AI algorithms, decision principles, and autonomous decisions. Includes challenges such as reward structures, ethical considerations, and training complexities.|
|**Depth of Knowledge Required**|Requires interdisciplinary understanding including AI learning and fuzzy systems.|

---

## Problem Statement

Anemia is a condition characterized by low hemoglobin (Hb). Identifying the subtype is critical for treatment.

### Types of Anemia:

1. **Microcytic anemia (Group A)**
    
    - Small RBCs
        
    - Causes: Iron deficiency, Thalassemia
        
2. **Normocytic anemia (Group B)**
    
    - Normal-sized RBCs
        
    - Causes: Chronic disease, acute blood loss
        
3. **Macrocytic anemia (Group C)**
    
    - Large RBCs
        
    - Causes: B12/Folate deficiency
        

---

### Task

Physicians use CBC parameters, but diagnostic boundaries are vague.

Your task is to:

- Build a **Fuzzy Logic System (FIS)**
    
- Handle uncertainty in medical data
    
- Output diagnosis confidence (0–1) for each anemia subtype
    

---

## Requirements

### a. Dataset

Dataset is provided.

---

### b. Design Fuzzy Membership Functions

For each input variable (**Hb, MCV, MCH, RDW**):

1. Define linguistic terms
    
    - Example: Hb = {Very Low, Low, Normal, High}
        
2. Choose membership function type
    
    - Triangular
        
    - Trapezoidal
        
    - Gaussian
        
3. Define parameters
    
    - Trapezoidal: (a, b, c, d)
        
    - Triangular: (a, b, c)
        
4. Plot each membership function
    
    - Use: `matplotlib` + `skfuzzy`
        

---

### c. Define Fuzzy Inference Rules

- Create **at least 8 rules**
    
- Map inputs → diagnosis confidence
    
- Rule weights can be used
    

---

### d. Implement Fuzzy Inference System

- Build complete FIS
    
- Output diagnosis score (0–1) for each subtype
    
- Inputs: CBC parameters
    

---

### e. Plot Results

---

## Software & Tools

- **Programming Language:** Python
    
- **Environment:**
    
    - Jupyter Notebook
        
    - Google Colab
        
    - Any Python IDE
        

---

## Deliverables

a) Fuzzy inference system (code + rules)  
b) Detailed steps (Dataset → Defuzzification)  
c) Analysis and evaluation of results

---

## Evaluation Criteria

|Criteria|Weight|
|---|---|
|Fuzzy System Design|20%|
|Implementation|30%|
|Reported Results|20%|
|Documentation|10%|
|Presentation/Viva|20%|

---

# Assessment Rubric

|Criterion|Excellent (10–8)|Good (7–5)|Average (4–3)|Poor (2–0)|
|---|---|---|---|---|
|**Understanding the Problem**|Clear understanding and identifies issues|Adequate understanding|Inadequate definition|Fails to define|
|**Research**|Complete research|Good research|Mediocre research|No research|
|**Fuzzy System Design**|Complete system|Incomplete design|Improper variables/logic|No design|
|**Code**|Complete and accurate|Incomplete but clear|Incomplete and unclear|Wrong code|
|**Report**|Well-organized|Good organization|Mediocre|No report|

---