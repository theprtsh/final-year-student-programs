## Public link: https://homeworkhelperagent.onrender.com/

## Your Name: Kalyani Umesh Pachbhai
## Agent Name as per the PDF: Homework Helper Agent
## Which LLM API are you using for generation?: Google Generative AI (Gemini 2.5 Flash)
## What suggestion did Pritesh give you?: To change the Model bcoz previously i was using Gemini 1.5 Flash for faster implementation and also trained the AI agent to work on ambiguous or personal pdf like giving correct ans in that case also 
## What was the challenge you faced?: The main challenge was securely integrating the GOOGLE_API_KEY and other environment variables within the local VS Code development setup, ensuring the Flask server and the resource-intensive LangChain, FAISS, and PyPDF components could access them and run without runtime errors. And also training AI agent to give correct pdf oriented ans for the asked questions related to pdf in case of ambiguous or personal pdf.
## Screenshot for your implementation: https://drive.google.com/file/d/1aVz4_vq6G3GoT8mymifIzs8xfiH33urZ/view?usp=drive_link
## Email Address: kpachbhai2004@gmail.com
## Give stepwise flow of what your agent does: 
The agent works in two modes:
1. Notes Mode (The Smart Path) 
When a PDF is uploaded, the system does three things to guarantee accuracy:
Prep: It turns your notes into searchable data vectors (embeddings) and stores them in the FAISS database.
Hyper-Specific Search: When you ask a question, the system adds a strict command to it (e.g., "Give me the exact name/date or say 'Not found'").
Answer: It sends the top 6 most relevant chunks of text along with the strict command to Gemini 2.5 Flash to get a precise, fact-checked answer directly from your notes.
2. General Mode (The Fallback Path) 
If no notes are uploaded, the system switches to its general-knowledge agent.
Ask for Help: The agent uses its built-in tools (Wikipedia and Python REPL) to search public knowledge.
Generate: Gemini 2.5 Flash synthesizes the information it finds into a structured, easy-to-read answer.
## Your tech-stack?
Flask: Provides the lightweight web server and application structure.
Gemini 2.5 Flash: The core LLM for reasoning and generating answers.
text-embedding-004: Creates numerical vectors (embeddings) from your notes.
FAISS: The vector database used for quick, efficient search and storage of note embeddings.
LangChain: The orchestration framework that connects the LLM, database, and tools (the RAG pipeline).
Zero-Shot React Agent: The general-purpose agent used as a fallback.
External Tools (Wikipedia, Python REPL): Provide the agent with public knowledge search and code execution.
## Github Profile: https://github.com/Kalyani25pachbhai
