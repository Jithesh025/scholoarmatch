ScholarMatch AI – Intelligent Scholarship Discovery & Eligibility Assistant

ScholarMatch AI is a full-stack, AI-powered web application that helps students discover scholarships they are actually eligible for. By combining Natural Language Processing (NLP), Sentence Transformers, Optical Character Recognition (OCR), and a Large Language Model (LLM), the platform matches student profiles to scattered scholarship opportunities and explains eligibility requirements in simple, easy-to-understand language.

✨ Key Features

Smart Profile Management: Students can enter academic and demographic details (course, marks, category, annual family income, state, gender) stored securely in PostgreSQL.

Document Upload & OCR: Automatically extracts text and key fields from uploaded mark sheets and income certificates using OCR, reducing manual data entry.

Automated Eligibility Extraction (NLP): Parses complex scholarship descriptions into structured rules (minimum marks, income limits, category, course, state).

Hybrid Semantic & Rule-Based Matching: Combines Sentence Transformer embeddings with strict rule-based checks to generate accurate match scores.

Plain-Language LLM Explanations: Explains why a student qualifies, which criteria are met, and which documents or details are missing—plus supports follow-up questions.

Ranked Search & Filtering: Displays scholarships ranked by match score and upcoming deadlines, with filters for category, benefit amount, and deadline.

🛠️ Tech Stack

Layer

Technologies

Frontend

React, JavaScript (ES6+), HTML5, CSS3

Backend

Python 3.10+, FastAPI, Uvicorn

Database

PostgreSQL, SQL

AI / ML & NLP

Sentence Transformers, NLP Libraries, LLM API

OCR Engine

Tesseract OCR (or compatible Python OCR library)

🧩 Project Modules

Student Profile Module: Collects, validates, and stores student details in PostgreSQL.

Document Upload & OCR Module: Extracts data from scanned documents/images for user confirmation before saving.

Scholarship Data Module: Manages scholarship records (provider, amount, deadline, application link, eligibility text) with admin update capabilities.

Eligibility Extraction Module (NLP): Converts unstructured scholarship text into structured eligibility criteria.

Semantic Matching Module: Uses Sentence Transformers to compute similarity scores between student profiles and scholarships, combined with rule-based verification.

LLM Explanation Module: Generates clear, human-readable explanations of eligibility and missing requirements.

Search & Results Module: Renders ranked results, filters, and detailed scholarship views with direct application links.

FastAPI Server Module: Handles API routing, database connections, model loading, request validation, and error handling.

💻 System Requirements

Hardware

Processor: Intel Core i3 or higher (i5 recommended)

RAM: 8 GB minimum (16 GB recommended for running embedding models)

Storage: Minimum 2 GB free disk space

Internet: Stable connection for LLM API calls

Software

OS: Windows 10/11, Linux, or macOS

Python: 3.10 or higher

Node.js & npm: Latest LTS version

Database: PostgreSQL

OCR: Tesseract OCR installed and added to system PATH

🚀 Getting Started

1. Clone the Repository

git clone https://github.com/Jithesh025/scholoarmatch.git
cd scholoarmatch

2. Backend Setup (FastAPI)

cd backend

# Create and activate a virtual environment
python -m venv venv
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

Create a .env file in the backend/ directory:

DATABASE_URL=postgresql://username:password@localhost:5432/scholarmatch_db
LLM_API_KEY=your_llm_api_key_here

Start the FastAPI server:

uvicorn main:app --reload

The API will be available at http://127.0.0.1:8000 (Swagger docs at http://127.0.0.1:8000/docs).

3. Frontend Setup (React)

cd frontend

# Install dependencies
npm install

# Start the development server
npm start

The web app will be available at http://localhost:3000.

🔮 Future Scope

User authentication and a saved-scholarships dashboard.

Automated web scraping to collect new scholarships from government and private portals.

Regional language support for search and LLM explanations.

Conversational chatbot interface for interactive scholarship guidance.

Per-scholarship document checklist and application tracker.

Mobile-responsive PWA or dedicated mobile application.

Feedback-driven ranking improvements based on student application outcomes.

👥 Team & Contributors (Team Code: A2)

Project Guide: Shruthi Ma'am

Name

GitHub

Jithesh Bhandary

@Jithesh025

Punith Raj Naik

@punithrajnaik083-cell

Harnesh

@harneshrao

Nithin

@hnnithin005
