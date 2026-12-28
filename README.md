# ScholarMatch AI – Intelligent Scholarship Discovery and Eligibility Assistant

ScholarMatch AI is a web-based intelligent assistant that helps students discover scholarships they are actually eligible for. By combining Natural Language Processing (NLP), Large Language Models (LLMs), Sentence Transformers, and Optical Character Recognition (OCR), the platform extracts eligibility criteria, reads uploaded student documents, and delivers ranked scholarship matches with clear, easy-to-understand explanations.

---

## Features

- **Automated Profile Extraction (OCR):** Upload mark sheets, income certificates, and other documents to automatically extract and confirm student details.
- **NLP Eligibility Parsing:** Converts unstructured scholarship descriptions into structured criteria (minimum marks, income limit, category, course, state).
- **Hybrid Semantic & Rule-Based Matching:** Uses Sentence Transformers for semantic similarity alongside strict rule-based checks to calculate accurate match scores.
- **LLM-Powered Explanations:** Explains in simple language why a student qualifies, which conditions are met, and what documents or details are still missing.
- **Ranked Search & Filtering:** Displays scholarships ranked by match percentage and upcoming deadlines, with filters for category, benefit amount, and deadline.

---

## Project Modules

1. **Student Profile Module:** Collects, validates, and stores student details (name, course, marks, category, annual family income, state, gender) in PostgreSQL.
2. **Document Upload and OCR Module:** Processes uploaded mark sheets and certificates using OCR and lets students confirm extracted fields before saving.
3. **Scholarship Data Module:** Manages scholarship records (provider, benefit amount, deadline, application link, eligibility text) with admin update capabilities.
4. **Eligibility Extraction Module (NLP):** Parses scholarship text into structured eligibility rules for automated verification.
5. **Semantic Matching Module:** Generates embeddings for student profiles and scholarship descriptions using Sentence Transformers and combines similarity scores with rule-based checks.
6. **LLM Explanation Module:** Produces clear eligibility summaries, highlights missing requirements, and answers follow-up questions.
7. **Search and Results Module:** Presents ranked matches with percentages, benefit amounts, deadlines, filters, and direct application links.
8. **FastAPI Server Module:** Handles routing, database connections, model loading, request validation, and error handling across all REST API endpoints.

---

## Tech Stack

- **Frontend:** React, JavaScript (ES6+), HTML5, CSS3
- **Backend:** Python 3, FastAPI
- **Database:** PostgreSQL
- **AI / ML & NLP:** Sentence Transformers, NLP Libraries, LLM API
- **OCR:** Tesseract (or compatible OCR library)

---

## System Requirements

### Hardware
- **Processor:** Intel Core i3 or higher (i5 recommended)
- **RAM:** 8 GB minimum (16 GB recommended for running embedding models)
- **Storage:** Minimum 2 GB free disk space
- **Internet:** Stable connection for LLM API calls

### Software
- **OS:** Windows 10/11, Linux, or macOS
- **Python:** 3.10 or higher
- **Node.js & npm:** Latest LTS recommended
- **Database:** PostgreSQL
- **OCR Engine:** Tesseract OCR

---

## Getting Started

### 1. Clone the Repository
```bash
git clone [https://github.com/your-username/scholarmatch-ai.git](https://github.com/your-username/scholarmatch-ai.git)
cd scholarmatch-ai
