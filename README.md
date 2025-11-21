# 🎓 QuizCraft – Auto-Generated Quizzes & Explanations Agent

QuizCraft is an AI-powered multi-agent system that automatically generates quizzes, evaluates answers, and produces explanations — all with a simple and lightweight design.

---

## 🚀 Why This Project?

Most quiz-generation tools depend heavily on external APIs or complex pipelines. QuizCraft solves this by:

- Using a **simple sequential agent flow**
- Allowing **local execution** without API issues
- Supporting **randomization**, **rubric evaluation**, and **memory** for persistent quiz sessions

---

## 🧠 Problem Statement

Creating high-quality quizzes manually is slow, repetitive, and error-prone.  
Students, educators, and developers need a fast way to generate quizzes for:

- Exams  
- Learning apps  
- Competitive prep  
- Practice assessments  

QuizCraft automates the entire process — from topic analysis → question generation → evaluation → explanation.

---

## ⚙️ Why Agents?

Agents make the system:

- Modular  
- Extendable  
- Easy to debug  
- Easy to enhance with memory, rubric scoring, and more  

The pipeline:

1. **Topic Analyzer** → extracts keywords  
2. **Quiz Generator** → creates randomized MCQs  
3. **Evaluator** → checks answers + gives explanations

---

## 🏗️ Architecture Diagram

### Mermaid Version

```mermaid
flowchart TD
    A[User Input Topic] --> B[Topic Analyzer Agent]
    B --> C[Quiz Generator Agent]
    C --> D[Evaluator Agent]
    D --> E[Final Quiz + Answers + Explanations]
