# Resume Screening and Candidate Ranking System using NLP

## Overview

This project implements an AI-powered Resume Screening and Candidate Ranking System using Natural Language Processing (NLP). The system analyzes resumes, compares them against a job description, calculates relevance scores, ranks candidates based on their suitability, and identifies missing skills.

The project demonstrates how Applicant Tracking Systems (ATS) can automate the initial screening process and assist recruiters in identifying the most relevant candidates efficiently.

---

## Features

- Resume text preprocessing and cleaning
- TF-IDF based text vectorization
- Job description matching
- Resume relevance scoring using Cosine Similarity
- Candidate ranking based on match score
- Skill gap identification
- Data visualization of top-ranked candidates

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- TF-IDF Vectorization
- Cosine Similarity
- Matplotlib
- Jupyter Notebook

---

## Dataset

The project uses a resume dataset containing resumes from multiple professional domains, including:

- HR
- Information Technology
- Finance
- Banking
- Engineering
- Healthcare
- Sales
- Business Development
- Aviation
- Public Relations
- And more

Dataset fields:

- ID
- Resume_str (Resume Text)
- Resume_html
- Category

---

## Methodology

### 1. Data Preparation

- Loaded resume dataset
- Selected relevant columns
- Extracted resume text for analysis

### 2. Text Vectorization

TF-IDF (Term Frequency-Inverse Document Frequency) was used to convert textual resume content into numerical feature vectors.

### 3. Job Description Processing

A job description was created based on the target role (HR in this implementation) and transformed into the same TF-IDF vector space.

### 4. Similarity Calculation

Cosine Similarity was used to measure how closely each resume matched the job requirements.

### 5. Candidate Ranking

Candidates were ranked according to their similarity scores.

### 6. Skill Gap Analysis

The system identifies required skills that are missing from candidate resumes.

---

## Sample Output

| Rank | Category | Match Score |
|--------|----------|-------------|
| 1 | HR | 49.24 |
| 2 | HR | 44.74 |
| 3 | HR | 44.02 |
| 4 | HR | 43.72 |
| 5 | HR | 43.59 |

---

## Skill Gap Analysis Example

Required Skills:

- Recruitment
- Employee Relations
- Training
- Conflict Resolution
- Team Management
- Customer Service

Output:

```text
Missing Skills:
['Employee Relations']
```

---

## Project Workflow

```text
Resumes
    ↓
Text Preprocessing
    ↓
TF-IDF Vectorization
    ↓
Job Description Vectorization
    ↓
Cosine Similarity
    ↓
Candidate Ranking
    ↓
Skill Gap Analysis
```

---

## Results

- Successfully ranked resumes according to job relevance.
- Generated candidate match scores.
- Identified skill gaps for individual candidates.
- Demonstrated a simplified Applicant Tracking System (ATS) workflow using NLP techniques.

---

## Future Improvements

- Resume parsing from PDF files
- Advanced NLP using spaCy
- Named Entity Recognition (NER)
- Semantic matching using Sentence Transformers
- Web-based recruiter dashboard
- Multi-role candidate recommendation system

---

## Author

Shreya Egurla

Machine Learning Internship Project – Future Interns
