# Multi-Modal Evidence Review System

## Overview

This project is an AI-powered claim verification system designed to validate damage claims using multiple sources of evidence, including images, claim conversations, user history, and minimum evidence requirements.

The system analyzes claims related to three object categories:

* Car
* Laptop
* Package

Using image evidence as the primary source of truth, the system determines whether the submitted images support, contradict, or provide insufficient evidence for the user's claim.

---

## Problem Statement

For each claim, the system performs the following tasks:

* Extracts the damage claim from the conversation.
* Analyzes one or more submitted images.
* Identifies the object type.
* Detects visible damage.
* Identifies the affected object part.
* Evaluates whether the evidence supports the claim.
* Flags quality, mismatch, authenticity, and user-history risks.
* Estimates damage severity.
* Generates concise evidence-based justifications.

---

## Features

### Claim Understanding

* Extracts object type, damaged part, and damage type from claim conversations.

### Image Analysis

* Processes multiple images.
* Detects visible damage.
* Identifies object parts affected by damage.

### Evidence Verification

* Supported: Image evidence matches the claim.
* Contradicted: Image evidence conflicts with the claim.
* Insufficient: Not enough evidence to verify the claim.

### Risk Detection

* Image quality assessment.
* Object mismatch detection.
* Suspicious user history identification.
* Authenticity checks.

### Severity Assessment

* Minor
* Moderate
* Severe

---

## Project Structure

```text
MultiModalClaimVerifier/
│
├── data/
│   ├── train.csv
│   ├── test.csv
│   └── images/
│
├── src/
│   ├── claim_parser.py
│   ├── image_analyzer.py
│   ├── decision_engine.py
│   ├── risk_detector.py
│   ├── severity_estimator.py
│   └── main.py
│
├── output/
│   └── output.csv
│
├── logs/
│   └── log.txt
│
├── requirements.txt
└── README.md
```

---

## Workflow

```text
Input Claim
      │
      ▼
Claim Extraction
      │
      ▼
Image Analysis
      │
      ▼
Damage Detection
      │
      ▼
Evidence Verification
      │
      ▼
Risk Assessment
      │
      ▼
Severity Estimation
      │
      ▼
Output Generation
```

---

## Technologies Used

* Python
* Pandas
* OpenCV
* Pillow (PIL)
* NumPy
* Vision-Language Models (VLMs)
* Logging

---

## Installation

Clone the repository:

```bash
git clone <repository-url>
cd MultiModalClaimVerifier
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## Running the Project

Execute the main pipeline:

```bash
python src/main.py
```

The system will:

1. Read claim data from CSV files.
2. Analyze associated images.
3. Verify claim evidence.
4. Generate predictions.
5. Save results to output.csv.
<img width="793" height="772" alt="image" src="https://github.com/user-attachments/assets/4c435bbf-6680-437d-bd9a-ad02768a291c" />

---

## Output

The system generates:

### output.csv

Contains claim verification results according to the schema specified in the problem statement.

### log.txt

Contains execution logs and decision traces for debugging and evaluation.

---

## Evaluation Criteria

The system is evaluated based on:

* Claim understanding accuracy
* Damage detection performance
* Evidence verification quality
* Risk identification
* Severity estimation
* Explainability of decisions

---

## Future Improvements

* Advanced image authenticity detection.
* Improved damage localization.
* Multi-image reasoning.
* Confidence score calibration.
* Enhanced explainability using LLM-based reasoning.

---

## Author

Shaik Reshma

B.Tech – Computer Science and Engineering (Artificial Intelligence)

G. Pullaiah College of Engineering and Technology
