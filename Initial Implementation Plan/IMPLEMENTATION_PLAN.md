# Fuzzy Logic System for Anemia Diagnosis - Implementation Plan

## Assignment Overview
- **Course:** Artificial Intelligence (AIC 201)
- **Task:** Build a Fuzzy Logic System (FIS) to classify anemia subtypes based on CBC parameters
- **Deadline:** 17/05/2026
- **Submission Format:** PDF

---

## Phase 1: Problem Analysis & Data Understanding

### 1.1 Medical Background Research
- **Input Variables (CBC Parameters):**
  - **Hb (Hemoglobin):** 7-20 g/dL (primary indicator of anemia)
  - **MCV (Mean Corpuscular Volume):** 70-100 fL (RBC size)
  - **MCH (Mean Corpuscular Hemoglobin):** 25-35 pg (hemoglobin per RBC)
  - **RDW (Red Cell Distribution Width):** 11-15% (RBC size variation)

- **Output Classification (3 groups):**
  - Group A: Microcytic anemia (MCV < 80)
  - Group B: Normocytic anemia (80 ≤ MCV ≤ 100)
  - Group C: Macrocytic anemia (MCV > 100)

### 1.2 Dataset Analysis
- [ ] Load Excel dataset
- [ ] Examine data structure, ranges, and distribution
- [ ] Identify any missing values or outliers
- [ ] Calculate statistics (mean, std dev, min, max) for each parameter
- [ ] Visualize data distributions using histograms

---

## Phase 2: Fuzzy System Design

### 2.1 Define Linguistic Variables for Each Input

**Hemoglobin (Hb):**
- Linguistic terms: {Very_Low, Low, Normal, High}
- Type: Trapezoidal/Triangular membership functions
- Ranges: 7-20 g/dL (based on medical norms)

**MCV (Mean Corpuscular Volume):**
- Linguistic terms: {Small, Normal, Large}
- Type: Triangular membership functions
- Ranges: 70-100 fL

**MCH (Mean Corpuscular Hemoglobin):**
- Linguistic terms: {Low, Normal, High}
- Type: Triangular membership functions
- Ranges: 25-35 pg

**RDW (Red Cell Distribution Width):**
- Linguistic terms: {Low, Normal, High}
- Type: Triangular/Gaussian membership functions
- Ranges: 11-20%

### 2.2 Define Output Linguistic Variables

**Anemia Classification Output:**
- Linguistic terms: {Microcytic_Confidence, Normocytic_Confidence, Macrocytic_Confidence}
- Range: [0, 1] (confidence scores)
- Type: Triangular membership functions for defuzzification

### 2.3 Design Fuzzy Inference Rules

**Minimum 8 rules** mapping inputs → diagnosis confidence:

Example rule structure:
```
Rule 1: IF (Hb is Low) AND (MCV is Small) AND (RDW is High) THEN Microcytic is Very_High
Rule 2: IF (Hb is Normal) AND (MCV is Normal) AND (MCH is Normal) THEN Normocytic is Very_High
Rule 3: IF (Hb is Low) AND (MCV is Large) THEN Macrocytic is High
...
```

**Reasoning for rules:**
- Microcytic: Low Hb + Small MCV + Low MCH
- Normocytic: Low/Normal Hb + Normal MCV + Normal MCH
- Macrocytic: Low Hb + Large MCV + High RDW

---

## Phase 3: Implementation

### 3.1 Technical Stack
- **Language:** Python 3.x
- **Libraries:**
  - `scikit-fuzzy` (fuzzy logic)
  - `pandas` (data processing)
  - `numpy` (numerical computation)
  - `matplotlib` / `seaborn` (visualization)
  - `openpyxl` (Excel reading)

### 3.2 Code Structure

**File: `fuzzy_anemia_system.py`**

1. **Data Loading & Preprocessing**
   - Load Excel dataset
   - Handle missing values
   - Normalize/scale data if needed
   - Train-test split (80-20)

2. **Membership Function Definition**
   - Create universes for each input/output
   - Define membership functions (triangular/trapezoidal)
   - Visualize all membership functions

3. **Fuzzy Inference System**
   - Create FIS object
   - Add input/output membership functions
   - Define all fuzzy rules
   - Set up Mamdani or Sugeno inference method

4. **Defuzzification**
   - Implement centroid, bisector, or MOM defuzzification
   - Output confidence scores [0, 1] for each class

5. **Prediction & Evaluation**
   - Process test dataset
   - Generate diagnosis predictions
   - Calculate accuracy, precision, recall, F1-score
   - Generate confusion matrix

6. **Visualization**
   - Plot all membership functions
   - Plot input-output relationships
   - Plot prediction results on test data
   - Generate diagnostic plots (ROC curves if applicable)

---

## Phase 4: Analysis & Results

### 4.1 System Evaluation
- Classification accuracy on test set
- Comparison with expected diagnoses
- Analysis of confidence scores distribution
- Identification of edge cases

### 4.2 Interpretability Analysis
- Explain fuzzy rules effectiveness
- Show how each parameter contributes to diagnosis
- Highlight system strengths and limitations

### 4.3 Robustness Testing
- Test with boundary cases
- Test with synthetic data variations
- Verify rule firing patterns

---

## Phase 5: Documentation & Report

### 5.1 Report Structure (PDF)
1. **Title Page & Abstract**
2. **Introduction**
   - Problem definition
   - Anemia types explanation
   - Importance of accurate diagnosis

3. **Literature Review**
   - Fuzzy Logic background
   - Fuzzy Inference Systems (FIS)
   - Application in medical diagnosis
   - CBC parameters relevance

4. **Methodology**
   - Dataset description
   - Membership function design with mathematical definitions
   - Fuzzy rules with reasoning
   - Inference method (Mamdani/Sugeno)
   - Defuzzification strategy

5. **Implementation Details**
   - Code architecture overview
   - Libraries used
   - Processing pipeline

6. **Results & Analysis**
   - Membership function plots (4 inputs + 3 outputs)
   - Sample predictions with confidence scores
   - Classification metrics
   - Visual comparisons
   - Rule effectiveness analysis

7. **Discussion**
   - How system handles uncertainty
   - Clinical relevance
   - Comparison with existing methods
   - Limitations and future improvements

8. **Conclusion**
9. **References** (proper academic citations)
10. **Appendix** (full code)

---

## Phase 6: Adherence to Assignment Requirements

### Explicit Requirement Checklist:
- [ ] No AI tool usage mentioned in report (manual analysis only)
- [ ] Proper academic referencing
- [ ] All deliverables included:
  - [ ] Fuzzy inference system code + rules
  - [ ] Detailed steps from dataset to defuzzification
  - [ ] Analysis and evaluation of results
- [ ] Characteristics met:
  - [ ] Depth of Analysis: Multifaceted understanding of AI, reward structures, ethical considerations
  - [ ] Depth of Knowledge: Interdisciplinary (AI learning + fuzzy systems)
- [ ] Evaluation Criteria:
  - [ ] Fuzzy System Design (20%): Complete, well-thought-out design
  - [ ] Implementation (30%): Clean, complete code
  - [ ] Reported Results (20%): Comprehensive analysis
  - [ ] Documentation (10%): Well-organized
  - [ ] Presentation/Viva (20%): Clear understanding demonstrated
- [ ] Quality Standards:
  - [ ] Problem understood clearly
  - [ ] Complete research on anemia + CBC + fuzzy systems
  - [ ] System design complete
  - [ ] Code accurate and complete
  - [ ] Report well-organized

---

## Implementation Tasks (In Order)

### Task 1: Data Preparation
- [ ] Load dataset
- [ ] Analyze data statistics
- [ ] Visualize distributions
- [ ] Document findings

### Task 2: Fuzzy System Design
- [ ] Define all membership functions mathematically
- [ ] Create membership function plots
- [ ] Design and document all fuzzy rules
- [ ] Validate rule coverage

### Task 3: FIS Implementation
- [ ] Set up scikit-fuzzy environment
- [ ] Implement membership functions in code
- [ ] Implement fuzzy rules
- [ ] Set up inference system
- [ ] Test on sample data

### Task 4: System Testing & Evaluation
- [ ] Process full dataset
- [ ] Calculate performance metrics
- [ ] Analyze results
- [ ] Document edge cases

### Task 5: Visualization
- [ ] Generate all membership function plots
- [ ] Create result visualizations
- [ ] Generate diagnostic plots
- [ ] Prepare figures for report

### Task 6: Report Writing
- [ ] Write all sections with detailed explanations
- [ ] Include mathematical formulations
- [ ] Add proper references
- [ ] Format as professional PDF

### Task 7: Final Quality Check
- [ ] Verify all requirements met
- [ ] Proofread entire document
- [ ] Check code for errors
- [ ] Prepare for presentation

---

## Expected Deliverables

1. **Main Notebook/Script:** `fuzzy_anemia_diagnosis.ipynb` or `.py`
2. **Report (PDF):** Professional, well-structured analysis
3. **Figures:** All membership functions and results plots
4. **Dataset Analysis:** Summary of input data
5. **Code with Comments:** Clean, readable implementation

---

## Timeline (For Reference)
- **Weeks 1-2:** Problem analysis & design
- **Weeks 3-4:** Implementation & testing
- **Weeks 5-6:** Analysis & documentation
- **Week 7:** Final review & submission

---

## Key Success Factors for 10/10 Score

1. **Deep Understanding:** Demonstrate clear grasp of anemia types, CBC parameters, and fuzzy logic
2. **Comprehensive Design:** Well-justified membership functions and complete rule set
3. **Clean Implementation:** Error-free, well-commented code
4. **Thorough Analysis:** Detailed evaluation of results with insights
5. **Professional Presentation:** Well-organized, properly referenced report
6. **Ethical Compliance:** No AI tool usage claimed (manual work emphasized)
7. **Attention to Detail:** Follow ALL assignment instructions exactly

---
