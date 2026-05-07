# Quick Start Implementation Guide

## Step 1: Initial Setup (30 minutes)

### Install Required Libraries
```bash
pip install scikit-fuzzy pandas numpy matplotlib seaborn openpyxl jupyter
```

### Directory Structure
```
ai_ccp/
├── data/
│   └── dataset-and-description-24042026-035243pm.xlsx
├── notebooks/
│   └── fuzzy_anemia_diagnosis.ipynb
├── plots/
│   └── (output plots will go here)
├── output/
│   └── (final report and results)
└── reference/
    ├── IMPLEMENTATION_PLAN.md
    ├── TECHNICAL_SPECIFICATIONS.md
    ├── COMPLIANCE_CHECKLIST.md
    └── EXECUTIVE_SUMMARY.md
```

---

## Step 2: Load Dataset (15 minutes)

### Code Template
```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

# Load dataset
file_path = 'data/dataset-and-description-24042026-035243pm.xlsx'
df = pd.read_excel(file_path)

# Display info
print("Dataset shape:", df.shape)
print("\nFirst few rows:")
print(df.head())
print("\nDataset info:")
print(df.info())
print("\nStatistics:")
print(df.describe())

# Check for missing values
print("\nMissing values:")
print(df.isnull().sum())
```

---

## Step 3: Analyze Data Distribution (30 minutes)

### Code Template
```python
# Plot distributions
fig, axes = plt.subplots(2, 2, figsize=(12, 10))

df['Hb'].hist(bins=30, ax=axes[0, 0])
axes[0, 0].set_title('Hemoglobin (Hb) Distribution')
axes[0, 0].set_xlabel('Hb (g/dL)')

df['MCV'].hist(bins=30, ax=axes[0, 1])
axes[0, 1].set_title('Mean Corpuscular Volume (MCV) Distribution')
axes[0, 1].set_xlabel('MCV (fL)')

df['MCH'].hist(bins=30, ax=axes[1, 0])
axes[1, 0].set_title('Mean Corpuscular Hemoglobin (MCH) Distribution')
axes[1, 0].set_xlabel('MCH (pg)')

df['RDW'].hist(bins=30, ax=axes[1, 1])
axes[1, 1].set_title('Red Cell Distribution Width (RDW) Distribution')
axes[1, 1].set_xlabel('RDW (%)')

plt.tight_layout()
plt.savefig('plots/01_data_distributions.png', dpi=300, bbox_inches='tight')
plt.show()

# Print statistics
print("\nData Statistics:")
print(df[['Hb', 'MCV', 'MCH', 'RDW']].describe())
```

---

## Step 4: Define Membership Functions (1 hour)

### Code Template
```python
import skfuzzy as fuzz

# Create universes (input ranges)
hb_u = np.arange(6, 22, 0.1)      # 6-20 g/dL
mcv_u = np.arange(60, 110, 1)     # 60-110 fL
mch_u = np.arange(20, 40, 0.5)    # 20-40 pg
rdw_u = np.arange(10, 22, 0.5)    # 10-22%
conf_u = np.arange(0, 1.01, 0.01) # 0-1 confidence

# Hemoglobin membership functions
hb_very_low = fuzz.trapmf(hb_u, [6, 7, 9, 11])
hb_low = fuzz.trimf(hb_u, [9, 11, 13])
hb_normal = fuzz.trimf(hb_u, [12, 14, 16])
hb_high = fuzz.trapmf(hb_u, [15, 17, 20, 21])

# MCV membership functions
mcv_small = fuzz.trimf(mcv_u, [65, 75, 85])
mcv_normal = fuzz.trimf(mcv_u, [75, 88, 100])
mcv_large = fuzz.trimf(mcv_u, [95, 102.5, 110])

# MCH membership functions
mch_low = fuzz.trimf(mch_u, [20, 25, 30])
mch_normal = fuzz.trimf(mch_u, [27, 30, 33])
mch_high = fuzz.trimf(mch_u, [31, 33, 38])

# RDW membership functions
rdw_low = fuzz.trimf(rdw_u, [10, 11, 13])
rdw_normal = fuzz.trimf(rdw_u, [12, 14, 16])
rdw_high = fuzz.trimf(rdw_u, [15, 17, 21])

# Output membership functions
conf_low = fuzz.trimf(conf_u, [0, 0.15, 0.3])
conf_medium = fuzz.trimf(conf_u, [0.25, 0.5, 0.75])
conf_high = fuzz.trimf(conf_u, [0.7, 0.85, 1.0])

print("Membership functions defined successfully!")
```

---

## Step 5: Plot Membership Functions (30 minutes)

### Code Template
```python
# Plot all input membership functions
fig, axes = plt.subplots(2, 2, figsize=(14, 10))

# Hemoglobin
axes[0, 0].plot(hb_u, hb_very_low, 'b-', linewidth=2, label='Very Low')
axes[0, 0].plot(hb_u, hb_low, 'g-', linewidth=2, label='Low')
axes[0, 0].plot(hb_u, hb_normal, 'orange', linewidth=2, label='Normal')
axes[0, 0].plot(hb_u, hb_high, 'r-', linewidth=2, label='High')
axes[0, 0].set_title('Hemoglobin (Hb) Membership Functions', fontsize=12, fontweight='bold')
axes[0, 0].set_xlabel('Hb (g/dL)')
axes[0, 0].set_ylabel('Membership')
axes[0, 0].legend()
axes[0, 0].grid(True, alpha=0.3)

# MCV
axes[0, 1].plot(mcv_u, mcv_small, 'b-', linewidth=2, label='Small')
axes[0, 1].plot(mcv_u, mcv_normal, 'g-', linewidth=2, label='Normal')
axes[0, 1].plot(mcv_u, mcv_large, 'r-', linewidth=2, label='Large')
axes[0, 1].set_title('MCV Membership Functions', fontsize=12, fontweight='bold')
axes[0, 1].set_xlabel('MCV (fL)')
axes[0, 1].set_ylabel('Membership')
axes[0, 1].legend()
axes[0, 1].grid(True, alpha=0.3)

# MCH
axes[1, 0].plot(mch_u, mch_low, 'b-', linewidth=2, label='Low')
axes[1, 0].plot(mch_u, mch_normal, 'g-', linewidth=2, label='Normal')
axes[1, 0].plot(mch_u, mch_high, 'r-', linewidth=2, label='High')
axes[1, 0].set_title('MCH Membership Functions', fontsize=12, fontweight='bold')
axes[1, 0].set_xlabel('MCH (pg)')
axes[1, 0].set_ylabel('Membership')
axes[1, 0].legend()
axes[1, 0].grid(True, alpha=0.3)

# RDW
axes[1, 1].plot(rdw_u, rdw_low, 'b-', linewidth=2, label='Low')
axes[1, 1].plot(rdw_u, rdw_normal, 'g-', linewidth=2, label='Normal')
axes[1, 1].plot(rdw_u, rdw_high, 'r-', linewidth=2, label='High')
axes[1, 1].set_title('RDW Membership Functions', fontsize=12, fontweight='bold')
axes[1, 1].set_xlabel('RDW (%)')
axes[1, 1].set_ylabel('Membership')
axes[1, 1].legend()
axes[1, 1].grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('plots/02_input_membership_functions.png', dpi=300, bbox_inches='tight')
plt.show()

# Plot output membership functions
fig, ax = plt.subplots(figsize=(12, 5))

ax.plot(conf_u, conf_low, 'b-', linewidth=2, label='Low')
ax.plot(conf_u, conf_medium, 'g-', linewidth=2, label='Medium')
ax.plot(conf_u, conf_high, 'r-', linewidth=2, label='High')
ax.set_title('Output Confidence Membership Functions (All Classes)', fontsize=12, fontweight='bold')
ax.set_xlabel('Confidence [0-1]')
ax.set_ylabel('Membership')
ax.legend()
ax.grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('plots/03_output_membership_functions.png', dpi=300, bbox_inches='tight')
plt.show()
```

---

## Step 6: Create FIS System (1.5 hours)

### Code Template
```python
import skfuzzy.control as ctrl

# Create input/output control variables
hb = ctrl.Antecedent(hb_u, 'Hb')
mcv = ctrl.Antecedent(mcv_u, 'MCV')
mch = ctrl.Antecedent(mch_u, 'MCH')
rdw = ctrl.Antecedent(rdw_u, 'RDW')

microcytic = ctrl.Consequent(conf_u, 'Microcytic')
normocytic = ctrl.Consequent(conf_u, 'Normocytic')
macrocytic = ctrl.Consequent(conf_u, 'Macrocytic')

# Assign membership functions
hb['very_low'] = hb_very_low
hb['low'] = hb_low
hb['normal'] = hb_normal
hb['high'] = hb_high

mcv['small'] = mcv_small
mcv['normal'] = mcv_normal
mcv['large'] = mcv_large

mch['low'] = mch_low
mch['normal'] = mch_normal
mch['high'] = mch_high

rdw['low'] = rdw_low
rdw['normal'] = rdw_normal
rdw['high'] = rdw_high

microcytic['low'] = conf_low
microcytic['medium'] = conf_medium
microcytic['high'] = conf_high

normocytic['low'] = conf_low
normocytic['medium'] = conf_medium
normocytic['high'] = conf_high

macrocytic['low'] = conf_low
macrocytic['medium'] = conf_medium
macrocytic['high'] = conf_high

# Define rules
rule1 = ctrl.Rule(
    (hb['very_low'] | hb['low']) & mcv['small'] & (mch['low'] | rdw['high']),
    microcytic['high']
)

rule2 = ctrl.Rule(
    hb['low'] & mcv['normal'] & mch['normal'],
    normocytic['high']
)

rule3 = ctrl.Rule(
    (hb['very_low'] | hb['low']) & mcv['large'],
    macrocytic['high']
)

# Add more rules (Rule 4-12) following the same pattern
# ...

# Create control system
anemia_ctrl = ctrl.ControlSystem([
    rule1, rule2, rule3,
    # ... add all 12 rules
])

# Create simulation
anemia_sim = ctrl.ControlSystemSimulation(anemia_ctrl)

print("FIS system created successfully!")
```

---

## Step 7: Test System (30 minutes)

### Code Template
```python
# Test with sample patient
def diagnose_patient(hb_val, mcv_val, mch_val, rdw_val):
    """Diagnose anemia for a patient"""
    
    anemia_sim.input['Hb'] = hb_val
    anemia_sim.input['MCV'] = mcv_val
    anemia_sim.input['MCH'] = mch_val
    anemia_sim.input['RDW'] = rdw_val
    
    anemia_sim.compute()
    
    micro = anemia_sim.output['Microcytic']
    normo = anemia_sim.output['Normocytic']
    macro = anemia_sim.output['Macrocytic']
    
    return micro, normo, macro

# Test cases
test_cases = [
    {'Hb': 8, 'MCV': 70, 'MCH': 24, 'RDW': 18, 'name': 'Microcytic'},
    {'Hb': 10, 'MCV': 90, 'MCH': 30, 'RDW': 13, 'name': 'Normocytic'},
    {'Hb': 9, 'MCV': 105, 'MCH': 35, 'RDW': 18, 'name': 'Macrocytic'},
]

print("Test Results:")
print("-" * 80)
for case in test_cases:
    micro, normo, macro = diagnose_patient(
        case['Hb'], case['MCV'], case['MCH'], case['RDW']
    )
    max_conf = max(micro, normo, macro)
    
    if micro == max_conf:
        diagnosis = "Microcytic"
    elif normo == max_conf:
        diagnosis = "Normocytic"
    else:
        diagnosis = "Macrocytic"
    
    print(f"\nPatient ({case['name']}):")
    print(f"  Hb={case['Hb']}, MCV={case['MCV']}, MCH={case['MCH']}, RDW={case['RDW']}")
    print(f"  Microcytic: {micro:.3f}")
    print(f"  Normocytic: {normo:.3f}")
    print(f"  Macrocytic: {macro:.3f}")
    print(f"  Diagnosis: {diagnosis} (confidence: {max_conf:.3f})")
```

---

## Step 8: Process Full Dataset (45 minutes)

### Code Template
```python
# Process all patients in dataset
results = []

for idx, row in df.iterrows():
    hb_val = row['Hb']
    mcv_val = row['MCV']
    mch_val = row['MCH']
    rdw_val = row['RDW']
    
    micro, normo, macro = diagnose_patient(hb_val, mcv_val, mch_val, rdw_val)
    
    # Determine diagnosis
    scores = {'Microcytic': micro, 'Normocytic': normo, 'Macrocytic': macro}
    diagnosis = max(scores, key=scores.get)
    confidence = scores[diagnosis]
    
    results.append({
        'Index': idx,
        'Hb': hb_val,
        'MCV': mcv_val,
        'MCH': mch_val,
        'RDW': rdw_val,
        'Microcytic_Conf': micro,
        'Normocytic_Conf': normo,
        'Macrocytic_Conf': macro,
        'Diagnosis': diagnosis,
        'Confidence': confidence
    })

# Convert to DataFrame
results_df = pd.DataFrame(results)

print("Processing complete!")
print(f"Processed {len(results_df)} patients")
print("\nSample results:")
print(results_df.head(10))

# Save results
results_df.to_csv('output/predictions.csv', index=False)
print("\nResults saved to 'output/predictions.csv'")
```

---

## Step 9: Evaluate Results (30 minutes)

### Code Template
```python
# If you have ground truth labels in dataset:
if 'Diagnosis' in df.columns or 'Label' in df.columns:
    # Assuming ground truth column name
    true_label_col = 'Diagnosis'  # Change if different
    
    # Calculate accuracy
    accuracy = (results_df['Diagnosis'] == df[true_label_col]).sum() / len(df)
    print(f"Overall Accuracy: {accuracy:.2%}")
    
    # Per-class accuracy
    for diag_class in ['Microcytic', 'Normocytic', 'Macrocytic']:
        mask = df[true_label_col] == diag_class
        if mask.any():
            class_accuracy = (results_df.loc[mask, 'Diagnosis'] == diag_class).sum() / mask.sum()
            print(f"{diag_class} Accuracy: {class_accuracy:.2%}")
    
    # Confusion matrix
    from sklearn.metrics import confusion_matrix, classification_report
    
    cm = confusion_matrix(df[true_label_col], results_df['Diagnosis'],
                         labels=['Microcytic', 'Normocytic', 'Macrocytic'])
    
    print("\nConfusion Matrix:")
    print(cm)
    
    print("\nClassification Report:")
    print(classification_report(df[true_label_col], results_df['Diagnosis'],
                               labels=['Microcytic', 'Normocytic', 'Macrocytic']))
else:
    print("Note: No ground truth labels found. Analyze confidence distribution instead.")
    print("\nConfidence Statistics:")
    print(results_df[['Microcytic_Conf', 'Normocytic_Conf', 'Macrocytic_Conf']].describe())
```

---

## Step 10: Visualize Results (1 hour)

### Code Template
```python
# Plot confidence distributions
fig, axes = plt.subplots(1, 3, figsize=(15, 4))

axes[0].hist(results_df['Microcytic_Conf'], bins=30, edgecolor='black', alpha=0.7)
axes[0].set_title('Microcytic Confidence Distribution')
axes[0].set_xlabel('Confidence')
axes[0].set_ylabel('Frequency')

axes[1].hist(results_df['Normocytic_Conf'], bins=30, edgecolor='black', alpha=0.7)
axes[1].set_title('Normocytic Confidence Distribution')
axes[1].set_xlabel('Confidence')
axes[1].set_ylabel('Frequency')

axes[2].hist(results_df['Macrocytic_Conf'], bins=30, edgecolor='black', alpha=0.7)
axes[2].set_title('Macrocytic Confidence Distribution')
axes[2].set_xlabel('Confidence')
axes[2].set_ylabel('Frequency')

plt.tight_layout()
plt.savefig('plots/04_confidence_distributions.png', dpi=300, bbox_inches='tight')
plt.show()

# Plot confusion matrix
if 'Diagnosis' in df.columns:
    from sklearn.metrics import confusion_matrix
    
    cm = confusion_matrix(df['Diagnosis'], results_df['Diagnosis'],
                         labels=['Microcytic', 'Normocytic', 'Macrocytic'])
    
    plt.figure(figsize=(8, 6))
    sns.heatmap(cm, annot=True, fmt='d', cmap='Blues',
                xticklabels=['Microcytic', 'Normocytic', 'Macrocytic'],
                yticklabels=['Microcytic', 'Normocytic', 'Macrocytic'])
    plt.title('Confusion Matrix')
    plt.ylabel('True Label')
    plt.xlabel('Predicted Label')
    plt.tight_layout()
    plt.savefig('plots/05_confusion_matrix.png', dpi=300, bbox_inches='tight')
    plt.show()
```

---

## Next Steps

1. **Complete the full code** in your Jupyter Notebook
2. **Add all 12 rules** to the FIS system
3. **Generate all plots** for the report
4. **Calculate comprehensive metrics** (accuracy, precision, recall, F1)
5. **Write the technical report** following the compliance checklist
6. **Prepare for presentation** using the materials provided

---

## Common Issues & Solutions

### Issue: "No module named 'skfuzzy'"
**Solution:** `pip install scikit-fuzzy`

### Issue: "No module named 'openpyxl'"
**Solution:** `pip install openpyxl`

### Issue: Defuzzification returns NaN
**Solution:** Check that at least one rule fires (membership not all zero)

### Issue: Results don't match expected diagnosis
**Solution:** Review and adjust membership function parameters or rule conditions

---

## Checklist for This Phase

- [ ] All libraries installed
- [ ] Dataset loaded successfully
- [ ] Data analyzed and visualized
- [ ] Membership functions defined
- [ ] All input/output MFs plotted
- [ ] FIS system created with 12 rules
- [ ] Test cases run successfully
- [ ] Full dataset processed
- [ ] Results evaluated
- [ ] All plots generated
- [ ] Results saved to CSV
- [ ] Ready for report writing

---

**Estimated Time for This Phase: 6-8 hours**

Good luck with implementation! 📊
