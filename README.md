🎓 QuizCraft – Auto-Generated Quizzes & Explanations Agent

QuizCraft is an intelligent, modular, multi-agent system designed to automatically generate quizzes, assess them, and explain answers — all without external APIs.
This project demonstrates how complex reasoning tasks can be broken into simple, lightweight agents, making it perfect for learning, teaching, and showcasing AI agent design.

📌 Why This Project Matters

Creating topic-specific quizzes usually requires:

Content expertise

Time-consuming manual work

Creativity to phrase good MCQs

Balanced difficulty

Clear explanations

Educators, students, and content creators struggle with speed, accuracy, and consistency.

QuizCraft solves this by fully automating the process.

✔ Instantly generate MCQs
✔ Automatically create answer keys
✔ Provide explanations
✔ Require ZERO APIs
✔ Work on Kaggle, local Jupyter, or GitHub

QuizCraft demonstrates how anyone can use AI agent thinking without requiring advanced cloud models.

🧠 Core Idea Behind QuizCraft

At its heart, QuizCraft is built on an important AI principle:

Break big tasks into smaller agents.

This is the philosophy behind modern agent frameworks like:

GPT-based agents

LangChain tools

Multi-agent LLM systems

AI workflow orchestration

QuizCraft replicates this using pure Python, making learning and experimentation extremely accessible.

🤖 Why Agents? — The Reasoning Behind the Design

A “single big script” would make the system messy and hard to extend.
So QuizCraft uses 3 simple agents, each with a single responsibility.

1️⃣ Topic Analyzer Agent

Extracts keywords from any topic.
This ensures the quiz is relevant to the user’s subject.

Internal tasks:

Remove filler words

Pick meaningful keywords

Normalize input

Prepare structured output for the next agent

2️⃣ Quiz Generator Agent

Creates randomized multiple-choice questions using the extracted keywords.

Internal tasks:

Craft questions tailored to each keyword

Generate plausible distractors

Ensure at least one correct option

Avoid repetition

3️⃣ Evaluator Agent

Adds correctness verification + explanation generation.

Internal tasks:

Choose the correct answer

Produce explanations

Format the final quiz output

🌐 What Makes These Agents Special?

They are lightweight

They are stateless but can store memory if needed

They are fully deterministic or can be randomized

They can be upgraded with real LLMs later

QuizCraft acts as a foundation for building more advanced agent frameworks.

🏛 System Architecture
Flow Diagram
flowchart TD
    A[User Topic Input] --> B[Topic Analyzer Agent]
    B --> C[Keyword Extraction]
    C --> D[Quiz Generator Agent]
    D --> E[Evaluator Agent]
    E --> F[Final Quiz + Answers + Explanations]

Pipeline Summary
Topic → Analyze → Generate → Evaluate → Output

🔍 Deep Dive Into How It Works
Input Example
Introduction to Machine Learning

Topic Analyzer Output
['Introduction', 'Machine', 'Learning', 'Algorithms', 'Overview']

Quiz Generator Output

For each keyword → 1 MCQ question is created.

Evaluator Output

Each MCQ gets:

Correct answer

Clear explanation

Human-readable formatting

🧪 Demo Output Example
Q1. What is the meaning or importance of 'Machine'?
1. It is related to Machine concept
2. It is not related
3. It is a random term
4. None of the above

Correct Answer: It is related to Machine concept
Explanation: Option 1 is correct because it directly connects with the term 'Machine' in context.

🧩 Features
✔ Multi-Agent Workflow

Structured and modular.

✔ Randomization

Each execution produces different options.

✔ Explanations Included

Ideal for teaching and assessment.

✔ Fully Offline

Works anywhere — Kaggle, GitHub Codespaces, Jupyter.

✔ Beginner Friendly

Perfect for students and AI learners.

✔ Expandable Architecture

Plug in any LLM (OpenAI, Gemini, Claude) later.

🛠 Tech Stack and Tools

Python 3

random module

Kaggle Notebooks

Markdown-based documentation

ASCII & Mermaid diagrams

📂 Project Structure
QuizCraft/
│
├── README.md
├── LICENSE
├── architecture_diagram.md
│
├── src/
│   ├── topic_analyzer.py
│   ├── quiz_generator.py
│   ├── evaluator.py
│   └── main.py
│
├── notebooks/
│   └── QuizCraft_Kaggle_Notebook.ipynb
│
├── assets/
│   ├── screenshot_dashboard.png
│   ├── screenshot_quiz_output.png
│   └── architecture.png
│
└── examples/
    └── sample_output.txt

🚀 How to Use It
1. Clone Repo
git clone https://github.com/yourusername/QuizCraft.git

2. Run the Agent System
python src/main.py

3. Try in Kaggle Notebook

Upload:

notebooks/QuizCraft_Kaggle_Notebook.ipynb

🎯 Use Cases

AI Agent learning projects

Ed-tech quiz generation

ML course content creation

Automated exam systems

Viva preparation tools

Python agent architecture demonstration

🔮 Future Enhancements

Difficulty levels (Easy, Medium, Hard)

Multiple question types (True/False, Fill-in-the-blanks)

Real LLM integration

User performance-based quiz adaptation

Front-end UI using Streamlit or Gradio

Export options (PDF, JSON, CSV)

Multi-topic quiz composition

🧾 License

MIT License.
Free to use, modify, and distribute.

