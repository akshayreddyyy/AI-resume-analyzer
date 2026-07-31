# AI Resume Evaluator

This is my beginner-level AI mini project.

It helps evaluate resumes based on a job description using AI.

## What it does

- Reads resumes from PDF and DOCX files
- Extracts candidate details like skills, education, and experience
- Analyzes the job description
- Compares each resume with the job requirements
- Gives every candidate a match score out of 100
- Shows the top 2 and lowest 2 candidates

## Technologies Used

- Python
- Groq API
- Pydantic
- PyPDF
- python-docx
- dotenv

## Setup

1. Install required libraries:

```bash
pip install groq pydantic python-dotenv pypdf python-docx
```

2. Create a `.env` file:

```env
GROQ_API_KEY=your_api_key_here
```

3. Create a folder named `RESUME`.

4. Put resume files (`.pdf` or `.docx`) inside the `RESUME` folder.

5. Run the project:

```bash
python main.py
```

## Note

This project is made for learning purposes. AI scores should be checked by a human before making any hiring decision.
