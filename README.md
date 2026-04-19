Conversational Data System
A simple chat app that lets you ask questions about company data in plain English instead of writing SQL queries.

What This Project Does
You type a question like "Show me sales in West region" and the app figures out the SQL, runs it, and shows you the answer. Different users (Admin, Manager, Employee) see different data based on their role.

How It's Built
Frontend: React with TypeScript (basic chat UI)

Backend: Python FastAPI

Database: SQLite (simple file-based database)

AI Part: LangChain + OpenAI (turns English into SQL)

Features I Added
Natural language to SQL conversion

Role-based access so employees can't see everything

Basic evaluation script to test if queries work

Simple error messages when access is denied

Getting It Running
What You Need
Python 3.12 or newer

Node.js installed

Backend Setup
bash
# Install Python packages
pip install fastapi uvicorn langchain langchain-openai langchain-community sqlalchemy

# Set your OpenAI key (if you want the AI part working)
set OPENAI_API_KEY=your-key-here    # Windows
# export OPENAI_API_KEY=your-key-here   # Mac/Linux

# Set up the database
python database/setup_db.py

# Run the server
python -m uvicorn backend.main:app --reload
Frontend Setup
bash
cd frontend
npm install
npm start
Then open http://localhost:3000 in your browser.

Testing It
Run the evaluation script to see if everything works:

bash
python evaluation/test_queries.py
Example Questions to Try
Question	Role	What Happens
"Show me all sales in West"	Employee	✅ Works
"What's the average salary in Engineering?"	Manager	✅ Works
"List all users"	Admin	✅ Works
"Show me users"	Employee	❌ Access Denied
