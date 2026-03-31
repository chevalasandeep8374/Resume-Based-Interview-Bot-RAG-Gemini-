# Resume-Based-Interview-Bot-RAG-Gemini-
This project is an AI-powered Resume-Based Interview Question Generator built using RAG (Retrieval-Augmented Generation). The system analyzes a candidate's resume and generates realistic technical interview questions based only on the skills, tools, and projects mentioned in the resume.
Project Overview

Most interview preparation tools generate generic questions.
This project solves that problem by:

Extracting text from a resume (PDF)
Cleaning and processing the data
Converting the resume into embeddings
Storing them in a vector database
Retrieving relevant content
Generating resume-specific interview questions using an LLM
Tech Stack
Python
Streamlit (Frontend UI)
LangChain (RAG Pipeline)
Google Gemini (LLM)
HuggingFace Embeddings
ChromaDB (Vector Database)
PyPDF Loader
How the System Works
Step 1: Upload Resume

The user uploads a resume in PDF format.

Step 2: Text Extraction

The system extracts text using a PDF loader.

Step 3: Data Cleaning

The resume text is cleaned by removing:

Extra spaces
Line breaks
Formatting noise
Step 4: Text Chunking

The cleaned resume is split into smaller chunks so that the AI model can process it efficiently.

Step 5: Embeddings Creation

Each chunk is converted into vector embeddings using a HuggingFace model.

Step 6: Vector Database

All embeddings are stored in ChromaDB.

Step 7: Retrieval (RAG)

Relevant resume content is retrieved based on a query such as:

Skills
Tools
Programming Languages
Projects
Step 8: Question Generation

The retrieved content is passed to the Gemini model with a strict prompt to generate resume-based interview questions only.

Features
Upload Resume (PDF)
Resume Text Extraction
Data Cleaning Pipeline
Chunking and Embedding
Vector Database Storage
Resume-Based Question Generation
Reset / Upload New Resume Option
Avoids Generic Interview Questions
Project Structure
resume-interview-bot/
│
├── app.py
├── .env
├── requirements.txt
└── README.md
Installation Guide
Step 1: Clone the Repository
git clone https://github.com/your-username/resume-interview-bot.git
cd resume-interview-bot
Step 2: Install Dependencies
pip install -r requirements.txt
Step 3: Add Gemini API Key

Create a .env file and add:

GOOGLE_API_KEY=your_api_key_here
Step 4: Run the Application
streamlit run app.py
Example Output

The system generates questions like:

Explain the project you built using React and Node.js.
How did you implement authentication in your project?
What is the difference between REST API and GraphQL?
Explain the database design you used in your project.
How did you handle state management in your application?
Why This Project is Useful

This project is useful for:

Students preparing for technical interviews
Resume-based mock interview tools
AI-powered hiring assistants
RAG-based NLP projects
Final year AI/ML projects
Future Improvements
Support for multiple resumes
Add HR interview question generation
Add difficulty-level based questions
Deploy using Streamlit Cloud
Add answer evaluation using LLM
Author

Sandeep Chevala
