🤖 LangGraph AI Document Assistant

An AI-powered document assistant built using LangGraph and Large Language Models (LLMs). The project uses Retrieval-Augmented Generation (RAG) to retrieve relevant information from documents and generate context-aware answers to user questions.

🚀 Project Overview

The LangGraph AI Document Assistant allows users to ask questions about documents and receive AI-generated answers based on retrieved document content.

The application uses a retrieval workflow to identify relevant document chunks and generate answers using an LLM.

✨ Key Features
Document-based question answering
Retrieval-Augmented Generation (RAG)
LangGraph-based workflow
Relevant document chunk retrieval
AI-generated contextual answers
Source page references for retrieved information
🛠️ Technologies Used
Python
LangGraph
LangChain
Large Language Models (LLMs)
Retrieval-Augmented Generation (RAG)
Jupyter Notebook
📂 Project Structure
text
LangGraph-AI-Document-Assistant/
│
├── LangGraph_AI_Document_Assistant.ipynb
├── requirements.txt
├── README.md
│
└── screenshots/
    ├── notebook_execution.png
    └── generated_answer.png

⚙️ Installation and Setup
1. Clone the repository
bash
git clone YOUR_GITHUB_REPOSITORY_URL

2. Navigate to the project folder
bash
cd LangGraph-AI-Document-Assistant

3. Install dependencies
bash
pip install -r requirements.txt

4. Configure API credentials

Configure the API key required by the LLM provider used in the notebook. Keep credentials private and never upload API keys to GitHub.

5. Run the notebook
bash
jupyter notebook LangGraph_AI_Document_Assistant.ipynb


Open the notebook and execute the cells.

💻 Sample Execution Output
text
Retrieve node executed!
Retrieved chunks: 3
LLM generated answer successfully!

QUESTION:
What is this document used for?

AI GENERATED ANSWER:
This document is used for extracting, manipulating, rendering, and compressing text from a collection of files, with no real data present.

SOURCE PAGES:
[3, 9, 7]

📸 Project Screenshots
Notebook Execution

!Notebook Execution

AI Generated Answer

!AI Generated Answer

🎯 Project Objective

The objective of this project is to demonstrate how LangGraph can be used to build an intelligent document question-answering system that retrieves relevant information and generates meaningful answers using LLMs.

👨‍💻 Author

suhana

Project: LangGraph AI Document Assistant
