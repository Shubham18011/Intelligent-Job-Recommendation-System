# Intelligent Job Recommendation System

A Flask-based resume analysis application that categorizes resumes and recommends suitable job roles. It also extracts basic contact, skill, education, and name information from PDF or text resumes.

## Features

- Upload resumes in PDF or TXT format
- Predict a resume category
- Recommend a suitable job role
- Extract:
  - Candidate name
  - Email address
  - Phone number
  - Common technical and professional skills
  - Education and field-of-study keywords
- Includes Jupyter notebooks for resume categorization, job recommendation, and information extraction experiments

## Project Structure

```text
app.py                                      Flask application and resume processing
Resume Catogorization prediction.ipynb    Resume category model training
Resume Job Recommendation System.ipynb    Job recommendation model training
Extracted Info and hiring process.ipynb   Resume parsing experiments
rf_classifier_job_recommendation.pkl      Job recommendation classifier
tfidf_vectorizer_job_recommendation.pkl   Job recommendation TF-IDF vectorizer
```

The trained categorization files and HTML template are referenced by the application but are not currently included in this repository:

```text
models/rf_classifier_categorization.pkl
models/tfidf_vectorizer_categorization.pkl
models/rf_classifier_job_recommendation.pkl
models/tfidf_vectorizer_job_recommendation.pkl
templates/resume.html
```

Place the missing model files in a `models/` directory and add `templates/resume.html` before running the application.

## Requirements

- Python 3.9 or newer
- Flask
- PyPDF2
- scikit-learn

For the notebooks, `pandas`, `numpy`, `matplotlib`, `seaborn`, and `nltk` may also be required.

## Installation

Create and activate a virtual environment:

```bash
python -m venv venv
source venv/bin/activate
```

On Windows:

```bash
python -m venv venv
venv\Scripts\activate
```

Install the application dependencies:

```bash
pip install flask PyPDF2 scikit-learn
```

## Running the Application

After the required model files and template are available, start Flask:

```bash
python app.py
```

Open `http://127.0.0.1:5000` in a browser.

## Usage

1. Select a PDF or TXT resume.
2. Submit the form.
3. Review the predicted category and recommended role.
4. Use the extracted contact, skills, education, and name fields as an initial automated parsing result.

Extracted information is heuristic and may not be accurate for every resume format.
