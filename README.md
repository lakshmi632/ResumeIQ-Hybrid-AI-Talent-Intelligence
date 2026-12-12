# ResumeIQ-Hybrid-AI-Talent-Intelligence
# ResumeIQ – Hybrid AI Talent Intelligence & Applicant Tracking System

<p align="center">
  <strong>AI-Powered Resume Screening | Hybrid Job Matching | ATS Analysis | Candidate Ranking</strong>
</p>

ResumeIQ is an AI-powered resume screening and talent intelligence platform designed to simplify and improve the recruitment process. It analyzes candidate resumes against job descriptions, evaluates technical skill alignment, identifies potential resume authenticity indicators, assesses ATS compatibility, and ranks multiple candidates based on their suitability for a particular job role.

The platform combines lexical similarity, semantic matching, and weighted skill coverage to deliver a more comprehensive candidate evaluation than traditional keyword-based resume screening.

---

## Table of Contents

1. Project Overview
2. Problem Statement
3. Project Objectives
4. Key Features
5. Application Modules
6. Hybrid AI Matching Architecture
7. Resume Authenticity Detection
8. ATS Health Analysis
9. Technology Stack
10. System Architecture
11. Project Folder Structure
12. Installation and Setup
13. Running the Application
14. Supported File Formats
15. Sample Workflow
16. Output and Evaluation
17. Screenshots
18. Future Enhancements
19. Limitations
20. Author

---

## 1. Project Overview

Recruitment teams often receive hundreds of resumes for a single job opening. Manually reviewing these resumes can be time-consuming and may lead to inconsistent candidate evaluations.

ResumeIQ addresses this challenge through an intelligent resume screening system that automates resume parsing, job description matching, skill extraction, candidate evaluation, and bulk resume ranking.

The system uses a three-layer hybrid matching engine consisting of:

- Lexical TF-IDF Cosine Similarity
- Semantic and Domain Concept-Cluster Matching
- Weighted Job Description Skill Coverage

It also incorporates resume metadata analysis, hidden text detection, ATS formatting evaluation, and IT career role recommendations.

The platform provides an interactive dashboard through which users can analyze individual candidates or compare multiple candidates against a common job description.

---

## 2. Problem Statement

Traditional recruitment processes frequently depend on manual resume evaluation or simple keyword-based Applicant Tracking Systems.

These approaches can have several limitations:

- Difficulty processing large volumes of candidate resumes.
- Inability to understand contextual relationships between skills.
- Overdependence on exact keyword matching.
- Difficulty identifying missing job-specific skills.
- Limited visibility into ATS formatting and resume readability.
- Challenges in comparing multiple candidates consistently.
- Potential manipulation through hidden or excessively repeated keywords.

ResumeIQ aims to address these limitations using a hybrid AI-based candidate evaluation approach.

---

## 3. Project Objectives

The primary objectives of ResumeIQ are:

1. Automate resume parsing across multiple document formats.
2. Analyze candidate profiles against job descriptions.
3. Improve matching through lexical and semantic evaluation.
4. Identify matched and missing technical skills.
5. Evaluate resume formatting and ATS compatibility.
6. Analyze PDF metadata and document authoring-tool indicators.
7. Detect potential hidden keyword stuffing.
8. Rank multiple candidates using a common job description.
9. Recommend suitable IT and software career paths.
10. Generate candidate-specific evaluation reports.

---

## 4. Key Features

### 4.1 Executive Dashboard

Provides an overview of the resume screening workspace and session activity.

Dashboard indicators include:

- Total candidates screened.
- Number of candidates ranked in bulk screening.
- Average hybrid matching score.
- Canva detection count.
- Number of indexed IT job roles.
- Active hybrid matching architecture.
- Recent candidate screening activity.

### 4.2 Single Candidate Screening

Allows recruiters to upload an individual resume and compare it against a target job description.

The system analyzes:

- Candidate name and contact information.
- Educational qualifications.
- Technical and soft skills.
- Professional experience.
- Projects and certifications.
- Job description skill alignment.
- Hybrid matching score.
- ATS health score.
- Suitable IT job roles.

### 4.3 Hybrid Resume Matching Engine

ResumeIQ uses three complementary evaluation layers:

**Layer 1 – Lexical TF-IDF Matching (45%)**

Uses Term Frequency–Inverse Document Frequency and cosine similarity to evaluate the textual similarity between the resume and job description.

This layer identifies exact technical terminology, tools, frameworks, and keywords.

**Layer 2 – Semantic Matching (35%)**

Uses domain concept-cluster matching to identify related concepts and contextual skill relationships.

This helps recognize relevant domain terminology even when the exact wording differs.

**Layer 3 – Weighted Skill Coverage (20%)**

Evaluates the presence of required job description skills in the candidate resume.

Core and supporting skills are considered using weighted skill matching.

The overall hybrid score is calculated using:

Hybrid Score = (TF-IDF Score × 0.45) + (Semantic Score × 0.35) + (Skill Coverage Score × 0.20)

The final score is expressed as a percentage.

### 4.4 ATS Health Analysis

Evaluates the resume's structure and readability using multiple indicators.

The ATS audit includes:

- Standard resume section detection.
- Education identification.
- Experience and internship detection.
- Skills section identification.
- Projects and certification section detection.
- Action verb analysis.
- Quantifiable achievement identification.
- Resume improvement suggestions.

The application generates an ATS Health Score out of 100.

### 4.5 Resume Authenticity and Authoring Tool Detection

Analyzes document metadata and structural indicators to estimate the possible source of resume creation.

The analysis considers:

- PDF Creator metadata.
- PDF Producer metadata.
- Document title metadata.
- XMP metadata.
- Structural PDF indicators.
- Vector clipping paths.
- Embedded images.
- Potential Canva signatures.
- Potential Overleaf / LaTeX signatures.
- Microsoft Word and Google Docs indicators.

The system also checks for potential hidden keyword stuffing through:

- White-text detection.
- Microscopic text detection.
- Hidden text analysis.

Metadata and structural indicators provide an informed estimate, not guaranteed proof of the document's origin or authenticity.

### 4.6 IT Job Role Recommendation

ResumeIQ includes a catalog of 22 IT and software career paths.

Based on extracted candidate skills, the recommendation engine identifies the most suitable roles.

Each recommendation includes:

- Job role.
- IT domain.
- Suitability percentage.
- Matched skills.
- Missing skills.
- Recommended skills to learn next.

### 4.7 Tailored Interview Questions

Generates candidate-specific interview questions based on:

- Technical skills identified in the resume.
- Job requirements.
- Missing skills.
- Recommended career roles.

These questions can help recruiters identify areas for further technical verification.

### 4.8 Bulk Resume Screening and Candidate Leaderboard

Allows users to upload multiple candidate resumes and evaluate them against a single job description.

The application processes the uploaded resumes and generates a ranked candidate leaderboard.

Evaluation metrics include:

- Candidate name.
- Hybrid matching score.
- TF-IDF score.
- Semantic score.
- ATS health score.
- Canva detection status.
- Identified authoring tool.
- Authenticity and duplicate indicators.
- Top suitable IT role.
- Matched job description skills.
- Missing job description skills.

The leaderboard can be exported as a CSV file for further analysis.

### 4.9 Evaluation Report Export

The application generates a downloadable text-based hybrid evaluation report containing candidate information, matching scores, ATS analysis, recommended job roles, skill gaps, and tailored interview questions.

---

## 5. Application Modules

| Module | Description |
|---|---|
| Executive Dashboard | Displays screening statistics and session activity. |
| Resume Parser | Extracts text and candidate information from uploaded resumes. |
| Hybrid Matcher | Calculates lexical, semantic, and skill-based matching scores. |
| ATS Health Analyzer | Evaluates resume structure and readability. |
| Canva Detector | Analyzes PDF metadata and structural indicators. |
| Document Forensics | Checks document metadata and hidden text indicators. |
| Job Recommender | Recommends suitable IT and software career paths. |
| Bulk Leaderboard | Compares and ranks multiple candidates. |
| Resume Insights | Generates resume analysis and improvement suggestions. |

---

## 6. Hybrid AI Matching Architecture

The central component of ResumeIQ is its three-layer hybrid matching engine.

**Input:**
- Candidate Resume
- Target Job Description

**Processing Pipeline:**

1. Resume text extraction.
2. Text preprocessing.
3. Keyword and feature identification.
4. Lexical similarity calculation.
5. Semantic concept-cluster evaluation.
6. Weighted skill coverage calculation.
7. Hybrid score generation.
8. Candidate evaluation and recommendations.

**Weighted Evaluation:**

| Matching Layer | Weight |
|---|---:|
| Lexical TF-IDF | 45% |
| Semantic Matching | 35% |
| Skill Coverage | 20% |
| Total | 100% |

The combined evaluation provides a broader assessment of candidate relevance by considering both textual similarity and domain-specific skill alignment.

---

## 7. Resume Authenticity Detection

ResumeIQ includes a document analysis component that examines PDF metadata and structural information.

The purpose is to identify possible document authoring tools and potential hidden keyword manipulation.

The system considers:

- Creator and Producer fields.
- PDF metadata signatures.
- Embedded images.
- Vector clipping paths.
- Hidden white text.
- Microscopic text.

Important: These indicators are heuristic-based. A detected authoring tool does not establish whether a resume is genuine, and the absence of hidden text does not guarantee authenticity.

---

## 8. ATS Health Analysis

The ATS analysis module evaluates how effectively a resume communicates its information through standard sections and readable formatting.

The system checks for:

- Professional Summary.
- Skills.
- Education.
- Experience and Internships.
- Projects.
- Certifications and Achievements.
- Action verbs.
- Quantifiable accomplishments.

It provides an ATS Health Score and suggestions for improving resume readability and completeness.

---

## 9. Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Frontend | Streamlit |
| Machine Learning | Scikit-learn |
| Text Processing | TF-IDF, Cosine Similarity |
| Data Processing | Pandas, NumPy |
| PDF Processing | PyMuPDF |
| OCR Support | Pytesseract, Tesseract OCR |
| Document Processing | Python-docx |
| Image Processing | Pillow |
| Data Visualization | Streamlit |
| Version Control | Git and GitHub |
| Development Environment | Visual Studio Code |

---

## 10. System Architecture

The application follows a modular architecture in which the frontend interacts with separate backend components.

**Architecture Flow:**

User Interface (Streamlit)

↓

Resume Upload and Job Description Input

↓

Resume Parsing and Text Extraction

↓

Text Preprocessing and Skill Identification

↓

Hybrid Matching Engine

- TF-IDF Similarity
- Semantic Concept-Cluster Matching
- Weighted Skill Coverage

↓

ATS Health and Document Forensics

↓

Job Role Recommendation

↓

Candidate Evaluation and Ranking

↓

Dashboard Visualization and Report Export

---

## 11. Project Folder Structure

The project follows a modular directory structure.

```text
ResumeIQ/
│
├── app.py
│
├── requirements.txt
│
├── README.md
│
├── backend/
│   ├── __init__.py
│   ├── resume_parser.py
│   ├── matcher.py
│   ├── canva_detector.py
│   ├── document_forensics.py
│   ├── job_recommender.py
│   └── resume_insights.py
│
├── screenshots/
│   ├── dashboard.png
│   ├── single_screening.png
│   ├── candidate_profile.png
│   ├── ats_analysis.png
│   ├── skill_analysis.png
│   ├── job_recommendations.png
│   ├── interview_questions.png
│   ├── bulk_leaderboard.png
│   ├── role_catalog.png
│   └── hybrid_architecture.png
│
└── .gitignore
```

Note: The screenshots directory is intended for the application's demonstration images. The listed image names are suggested organization names; use the actual files you add.

---

## 12. Installation and Setup

Follow these steps to run ResumeIQ locally.

### Prerequisites

Install the following software:

- Python 3.10 or later.
- Visual Studio Code.
- Git.
- Tesseract OCR (optional, required for OCR-based image and scanned-document processing).

### Step 1: Clone the Repository

```bash
git clone https://github.com/shreyasudheer504-dev/ResumeIQ-Hybrid-AI-Talent-Intelligence.git
```

### Step 2: Navigate to the Project Directory

```bash
cd ResumeIQ-Hybrid-AI-Talent-Intelligence
```

### Step 3: Create a Virtual Environment

```bash
python -m venv .venv
```

### Step 4: Activate the Virtual Environment

For Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

### Step 5: Install Dependencies

```bash
python -m pip install -r requirements.txt
```

### Step 6: Run the Application

```bash
python -m streamlit run app.py
```

The application will be available at:

```text
http://localhost:8501
```

---

## 13. Dependencies

The project uses the following Python packages:

```text
streamlit>=1.32.0
PyMuPDF>=1.24.0
pytesseract>=0.3.10
Pillow>=10.0.0
python-docx>=1.1.0
scikit-learn>=1.3.0
```

Install them using:

```bash
pip install -r requirements.txt
```

For scanned PDFs and image-based resumes, install Tesseract OCR separately and configure its executable path if it is not automatically detected.

---

## 14. Supported File Formats

ResumeIQ supports the following resume input formats:

| Format | Extension | Processing |
|---|---|---|
| PDF | .pdf | PDF text extraction and OCR support |
| Microsoft Word | .docx | Document text extraction |
| Text File | .txt | Direct text extraction |
| JPEG Image | .jpg, .jpeg | OCR-based extraction |
| PNG Image | .png | OCR-based extraction |

Scanned PDFs and image-based documents require OCR support.

---

## 15. Sample Workflow

A typical ResumeIQ screening workflow consists of the following steps:

**Step 1 – Open the Dashboard**

View screening statistics and available application modules.

**Step 2 – Select Single Screening**

Upload an individual candidate resume.

**Step 3 – Enter the Job Description**

Paste the job title, responsibilities, required skills, and qualifications.

**Step 4 – Run Hybrid Screening**

The application extracts resume information and calculates the hybrid matching score.

**Step 5 – Review Candidate Analysis**

Examine matched skills, missing skills, ATS health, authenticity indicators, and suitable job roles.

**Step 6 – Generate Evaluation Report**

Download the candidate's hybrid evaluation report.

**Step 7 – Perform Bulk Screening**

Upload multiple resumes against the same job description.

**Step 8 – Compare Candidates**

Review the ranked leaderboard and export the results as a CSV file.

---

## 16. Output and Evaluation

ResumeIQ generates several outputs to support candidate evaluation.

| Output | Description |
|---|---|
| Hybrid Match Score | Overall resume and job description alignment. |
| TF-IDF Score | Lexical similarity. |
| Semantic Score | Domain and contextual similarity. |
| Skill Coverage | Percentage of relevant skills identified. |
| ATS Health Score | Resume structure and readability evaluation. |
| Matched Skills | Required skills found in the resume. |
| Missing Skills | Required skills not identified in the resume. |
| Job Recommendations | Suitable IT and software career paths. |
| Interview Questions | Questions tailored to the candidate profile. |
| Bulk Leaderboard | Candidate comparison and ranking. |

The generated scores are algorithmic estimates and should support, rather than replace, human recruitment decisions.

---

## 17. Screenshots

The following screenshots demonstrate the major modules of ResumeIQ.

### Executive Dashboard

![ResumeIQ Dashboard](screenshots/dashboard.png)

### Single Candidate Screening

![Single Screening](screenshots/single_screening.png)

### Candidate Profile and Hybrid Match Score

![Candidate Profile](screenshots/candidate_profile.png)

### Resume Authenticity Detection

![Resume Authenticity](screenshots/resume_authenticity.png)

### ATS Health Analysis

![ATS Analysis](screenshots/ats_analysis.png)

### Job Description Skill Analysis

![Skill Analysis](screenshots/skill_analysis.png)

### IT Job Role Recommendations

![Job Recommendations](screenshots/job_recommendations.png)

### Tailored Interview Questions

![Interview Questions](screenshots/interview_questions.png)

### Bulk Resume Leaderboard

![Bulk Leaderboard](screenshots/bulk_leaderboard.png)

### IT Role and Skill Catalog

![Role Catalog](screenshots/role_catalog.png)

### Hybrid Architecture and Methodology

![Hybrid Architecture](screenshots/hybrid_architecture.png)

---

## 18. Future Enhancements

Potential future improvements include:

- Integration with transformer-based semantic embedding models.
- Advanced NLP-based candidate profile extraction.
- Persistent candidate database and screening history.
- Recruiter authentication and role-based access control.
- Resume comparison across multiple job descriptions.
- Cloud deployment and scalable document processing.
- Advanced duplicate resume and similarity analysis.
- Automated interview scheduling.
- Explainable AI visualizations for candidate evaluation.
- Integration with external recruitment platforms.

---

## 19. Limitations

- Matching scores depend on resume quality, text extraction, and the available job description.
- Semantic matching is based on the implemented domain concept-cluster approach and should not be interpreted as a universal understanding of every skill.
- OCR accuracy may vary depending on image quality and document layout.
- Document metadata and authoring-tool detection are heuristic-based and may be affected by PDF re-exporting or editing.
- ATS scores are indicative assessments, not scores from an official commercial ATS platform.
- Candidate recommendations should be reviewed by a human recruiter before making employment decisions.

---

## 20. Author

**Shreya Sudheer U**

Computer Science and Engineering

APJ Abdul Kalam Technological University (KTU)

MES College of Engineering

**Areas of Interest:**

- Artificial Intelligence
- Machine Learning
- Data Science
- Python Development
- Natural Language Processing

**Connect With Me**

- LinkedIn: https://www.linkedin.com/in/shreya-sudheer-7641b9345/
- GitHub: https://github.com/shreyasudheer504-dev

---

## Acknowledgements

This project was developed as an academic and technical initiative to explore the application of Artificial Intelligence, Machine Learning, Natural Language Processing, and document analysis techniques in recruitment and talent intelligence.

---

<p align="center">
  <strong>ResumeIQ – Making Resume Screening Smarter Through Hybrid AI</strong>
</p>
