# 🤖 Agentic A.I — LCA Activities (BDA403-6N)

[![Course](https://img.shields.io/badge/Course-BDA403--6N_Agentic_AI-38BDF8?style=flat-square)](#)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Semantic Kernel](https://img.shields.io/badge/Microsoft-Semantic_Kernel-5C2D91?style=flat-square&logo=microsoft&logoColor=white)](https://learn.microsoft.com/en-us/semantic-kernel/)
[![Groq](https://img.shields.io/badge/LLM-Groq_%7C_Gemini-F55036?style=flat-square)](#)

> **Consolidated repository for all Learner-Centric Activity (LCA) submissions in Agentic AI (`BDA403-6N`), covering goal-oriented agents, function calling, Semantic Kernel orchestration, Behavior Trees for safe autonomous robotics, and RAG + memory-compressed assistants.**

---

## 📑 LCA Activities Index

| Unit | Folder | Topic & System | Key Concepts |
| :---: | :--- | :--- | :--- |
| **Unit 1** | [`LCA-Unit-1-AgriSense-Agent`](./LCA-Unit-1-AgriSense-Agent) | **AgriSense** — Smart Agriculture Agentic AI | Goal-oriented agent loop, memory, tools, Zero-Shot / Role-Based / Structured prompt experiments, Web Dashboard |
| **Unit 2 (CO2)** | [`LCA-Unit-2-Personal-Expense-Agent`](./LCA-Unit-2-Personal-Expense-Agent) | **Personal Expense Agent** (Groq + Semantic Kernel) | OpenAI-compatible function calling, JSON schemas, tool dispatcher, Semantic Kernel native + semantic functions |
| **Unit 4** | [`LCA-Unit-4-AgriBot-Behavior-Tree`](./LCA-Unit-4-AgriBot-Behavior-Tree) | **AgriBot** — "Design a Safe Robot Brain" | 4-level Back-Chaining, Behavior Tree (Selector/Sequence), safety guardrails (wind, worker proximity, battery) |
| **Unit 5** | [`LCA-Unit-5-ExamHelpBot-RAG`](./LCA-Unit-5-ExamHelpBot-RAG) | **ExamBuddy** — Campus Exam Help Bot & RAG Pipeline | Agent persona & guardrails, memory types & compression, Retrieval-Augmented Generation (RAG) & Peer Feedback |

---

## 📂 Repository Structure

```text
Agentic-AI-LCA-Activity/
├── README.md                                  # Master LCA index & documentation
├── .gitignore                                 # Excludes .env, caches, and virtual environments
│
├── LCA-Unit-1-AgriSense-Agent/                # Unit 1: Smart Agriculture Agentic AI + Web Dashboard
│   ├── agrisense/                             # Core agent, memory, tools, LLM client
│   ├── prompts/                               # Prompt engineering experiments
│   ├── web/ & web_server.py                   # Interactive web UI
│   ├── AgriSense_Agent_Experiments.ipynb      # Notebook walkthrough
│   └── README.md
│
├── LCA-Unit-2-Personal-Expense-Agent/         # Unit 2 (CO2): Groq Function Calling + Semantic Kernel
│   ├── agent_groq.py                          # Groq OpenAI-compatible function calling agent
│   ├── agent_sk.py                            # Microsoft Semantic Kernel orchestration
│   ├── expense_tools.py                       # Native financial functions & JSON schemas
│   ├── Personal_Expense_Agent.ipynb           # Interactive notebook
│   └── README.md
│
├── LCA-Unit-4-AgriBot-Behavior-Tree/          # Unit 4: Safe Robot Brain (Behavior Tree)
│   ├── 24215227_Vaibhav_LCA4.pdf              # Final formatted submission report
│   ├── AgriBot_Behavior_Tree.drawio           # Editable Draw.io Behavior Tree diagram
│   ├── AgriBot_Behavior_Tree.png              # Exported Behavior Tree visual
│   ├── AgriBot_LCA4_Draft.md                  # Full back-chaining & safety design writeup
│   └── README.md
│
└── LCA-Unit-5-ExamHelpBot-RAG/                # Unit 5: ExamBuddy Agent & RAG Architecture
    ├── 24215227_Vaibhav_LCA5.pdf              # Final formatted submission report
    ├── LCA5_ExamHelpBot.md                    # Agent persona, memory & RAG specification
    ├── Peer_Feedback_Pipeline.pdf             # Peer feedback RAG pipeline report
    ├── Step6_RAG_Pipeline.png                 # RAG pipeline architecture diagram
    └── README.md
```

---

## 🔐 Security Note
- No API keys or `.env` files are committed to this repository. Use `.env.example` templates where applicable.

---

## 👤 Author
**Vaibhav** (`24215227`)  
- GitHub: [@Vaibhav007-star](https://github.com/Vaibhav007-star)
