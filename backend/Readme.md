# ResumeIQ Backend

The `backend/` directory contains the core processing modules used by ResumeIQ – Hybrid AI Talent Intelligence & Applicant Tracking System.

The backend is responsible for extracting resume content, comparing resumes with job descriptions, analyzing document metadata and potential hidden text, recommending suitable IT roles, and generating resume insights for the Streamlit application.

## 1. Backend Modules

| File | Responsibility |
|---|---|
| `resume_parser.py` | Extracts text and candidate information from supported resume formats. |
| `matcher.py` | Calculates resume-to-job-description matching using the hybrid matching approach and compares skills. |
| `canva_detector.py` | Examines document indicators to estimate whether a resume may have been created using Canva or another authoring tool. |
| `document_forensics.py` | Analyzes document metadata and checks for potential hidden or suspicious text indicators. |
| `job_recommender.py` | Contains the IT role catalog and recommends suitable roles based on candidate skills. |
| `resume_insights.py` | Supports resume analysis, ATS-oriented insights, and improvement suggestions. |

## 2. Resume Parser – resume_parser.py

This module handles resume text extraction.

Its purpose is to read supported resume files and provide text that can be analyzed by other backend components.

Supported input formats include:

- PDF (.pdf)
- Microsoft Word (.docx)
- Text (.txt)
- JPEG (.jpg, .jpeg)
- PNG (.png)

PDF and DOCX files can be processed through their document extraction libraries. Image-based resumes and scanned PDFs require OCR support through Tesseract.

The extracted text is used for candidate information identification, skill extraction, job matching, and resume analysis.

## 3. Hybrid Matching Engine – matcher.py

This module evaluates how closely a candidate resume aligns with a supplied job description.

ResumeIQ uses three weighted matching layers:

Layer 1 – Lexical TF-IDF Matching (45%)

Uses Term Frequency–Inverse Document Frequency (TF-IDF) and cosine similarity to compare the textual content of the resume and job description. This layer focuses on exact terms, tools, frameworks, and keywords.

Layer 2 – Semantic / Domain Concept-Cluster Matching (35%)

Uses the implemented domain concept-cluster approach to identify related concepts and contextual skill relationships. This helps identify relevant terminology even when the wording is not identical.

Layer 3 – Weighted Skill Coverage (20%)

Evaluates the presence of job-description skills in the candidate resume. Core and supporting skills are considered using the project's weighted skill-matching logic.

Hybrid Score = (TF-IDF × 0.45) + (Semantic Score × 0.35) + (Skill Coverage × 0.20)

The module also supports skill comparison to identify:

- Matched job-description skills.
- Missing job-description skills.
- Candidate skill coverage.

The resulting evaluation is used by the single screening and bulk leaderboard workflows.

## 4. Canva and Authoring Tool Detection – canva_detector.py

This module examines available document indicators to estimate the possible resume authoring tool.

The analysis may use PDF metadata and structural signals to identify indicators associated with tools such as:

- Canva
- Overleaf / LaTeX
- Microsoft Word
- Google Docs

The result is an informed estimate based on the available document evidence. Metadata can be changed or removed when a document is exported or edited, so the result is not proof of the original authoring tool.

## 5. Document Forensics – document_forensics.py

This module supports document-level analysis.

The project uses document metadata and text characteristics to check for potential indicators such as:

- Creator and Producer metadata.
- Document title metadata.
- PDF structural information.
- Hidden white text.
- Microscopic text.
- Potential keyword stuffing.

These checks are heuristic-based. A positive indicator does not by itself prove fraud or manipulation, and a negative result does not guarantee document authenticity.

## 6. IT Job Role Recommendation – job_recommender.py

This module contains the role catalog and recommendation logic used to suggest IT and software career paths.

The application benchmarks candidate skills against its indexed role definitions and returns suitable roles.

Recommendations can include:

- Role title and IT domain.
- Suitability percentage.
- Matched skills.
- Missing skills.
- Skills to learn next.

The application displays the top suitable role recommendations in the candidate analysis.

## 7. Resume Insights – resume_insights.py

This module supports resume-level analysis and ATS-oriented insights used by the application.

The analysis includes common resume sections and indicators such as:

- Professional summary or objective.
- Skills.
- Education.
- Experience and internships.
- Projects.
- Certifications and achievements.
- Action verbs and measurable accomplishments.

The application uses these insights to produce an ATS Health Score and suggestions for improving resume completeness and readability.

The ATS score is an application-generated estimate, not an official score from a commercial ATS provider.

## 8. Backend Processing Workflow

The backend follows this general processing flow:

User uploads resume and enters job description.

The resume_parser.py module extracts resume text.

The extracted text is passed to matcher.py for hybrid matching.

The resume_insights.py module supports ATS-oriented analysis.

The canva_detector.py module examines authoring-tool indicators.

The document_forensics.py module supports metadata and hidden-text analysis.

The job_recommender.py module compares candidate skills with the indexed IT role catalog.

Finally, the Streamlit application displays candidate evaluation results and supports report or leaderboard exports.

## 9. How the Modules Work Together

1. app.py receives the uploaded resume and job description through the Streamlit interface.
2. resume_parser.py extracts the resume text.
3. matcher.py compares the extracted text with the job description and calculates matching results.
4. resume_insights.py provides ATS-oriented analysis and improvement insights.
5. canva_detector.py examines available authoring-tool indicators.
6. document_forensics.py supports metadata and hidden-text analysis.
7. job_recommender.py compares candidate skills with the indexed IT role catalog.
8. The Streamlit interface presents the results and supports report or leaderboard exports.

## 10. Dependencies

The backend uses the packages listed in the project's root requirements.txt.

- streamlit>=1.32.0
- PyMuPDF>=1.24.0
- pytesseract>=0.3.10
- Pillow>=10.0.0
- python-docx>=1.1.0
- scikit-learn>=1.3.0

Install the dependencies from the project root:

`python -m pip install -r requirements.txt`

Tesseract OCR is a separate system application and must be installed separately for OCR-based processing of scanned PDFs and image resumes.

## 11. Importing Backend Modules

The main application imports backend functionality using the backend package.

Example:

```python
from backend.resume_parser import extract_resume_text
from backend.matcher import calculate_similarity, compare_skills
from backend.canva_detector import detect_canva_resume
from backend.job_recommender import recommend_job_roles
```

The exact functions and classes available should be checked in their respective Python modules before using them elsewhere.

## 12. Notes for Developers

- Keep backend processing logic separate from Streamlit page layout and UI code.
- Preserve the module names and import paths used by app.py.
- Update this README when backend modules or responsibilities change.
- Keep dependencies documented in the root requirements.txt.
- Do not commit virtual environments, API keys, passwords, or private candidate resumes to the public repository.
- Use fictional or consented sample resumes when demonstrating the application.

---

ResumeIQ Backend

Part of the ResumeIQ – Hybrid AI Talent Intelligence & Applicant Tracking System.
