# LCA ACTIVITY – UNIT 5
**Course:** BDA403-6N Agentic AI | **Class:** 6BDA  
**Student Name:** Vaibhav | **Roll No:** 24215227

---

## STEP 1 – Chosen Assistant
**A. Exam Help Bot**

---

## STEP 2 – Agent Profile and Persona

| Field | Details |
| :--- | :--- |
| **Name** | **ExamBuddy** |
| **Role** | Campus Exam & Assessment Assistant that answers queries on exam schedules, hall rules, attendance eligibility, and lab submission policies. |
| **Users** | Undergraduate & postgraduate students (e.g., 6BDA) and faculty coordinators. |
| **Tone of Voice** | Clear, calm, supportive, and concise. |
| **3 Things It MUST Do** | 1. Answer strictly using official college exam and academic policy documents.<br>2. Cite the exact rule or document source (e.g., *Exam Rules*, *Attendance Policy*) in every response.<br>3. Remind students clearly of critical deadlines, reporting times, and permitted items. |
| **3 Things It Must NEVER Do** | 1. Never guess or invent exam dates, room numbers, or rule exceptions.<br>2. Never provide answers or assistance for cheating or bypassing exam rules.<br>3. Never expose another student's personal data, grades, or attendance records. |

**Sample Greeting:**
> *"Hi! I'm ExamBuddy, your campus exam assistant. Ask me about exam dates, hall rules, attendance eligibility, or lab deadlines—I'll give you the official answer with the exact policy source!"*

---

## STEP 3 – Memory Types and Compression

### a) Memory Types & Storage Location
| Memory Type | Example for ExamBuddy | Where It Is Stored |
| :--- | :--- | :--- |
| **Short-term (current chat)** | Remembering that the student just asked about the *Agentic AI exam* so the follow-up *"Can I bring a calculator?"* applies to that exam. | In-memory session state / conversation buffer (`ConversationBufferMemory` or Redis session cache). |
| **Long-term semantic (facts)** | Official college facts: *"85% attendance is required to write exams; mobile phones are prohibited in the hall."* | Vector Database (`Chroma`) + structured SQL/NoSQL knowledge base. |
| **Episodic (past events with this user)** | Remembering that *Abel (6BDA)* asked for an exam reminder on 11 March and previously reported missing one lab. | Persistent user-profile database (e.g., PostgreSQL or MongoDB keyed by Student ID). |
| **Procedural (how to do a task)** | Step-by-step workflow for a medical-leave query: *(1) Check 85% rule → (2) Explain 3-day medical certificate deadline → (3) Direct student to email faculty/exam cell.* | System prompt / agent workflow rules / LangChain tool definitions. |

### b) Memory Compression (40 words or fewer)
> *"Abel (6BDA): Agentic AI exam on 12 March, 10 AM, Block C; basic non-programmable calculator allowed. Missed one lab (advised to email faculty; 1 mark/day late penalty). Remind him about exam on 11 March."*

*(Word count: 35 words)*

### c) Details Dropped and Why
- **Dropped:** Greetings and polite filler (*"Hi"*, *"Hello Abel! How can I help?"*, *"Okay, thanks"*), as well as conversational phrasing (*"When is..."*, *"Can I..."*).
- **Why:** Pleasantries and question framing carry no factual or actionable value for future sessions; keeping only entities, dates, rules, constraints, and reminders minimizes token usage while preserving full context.

---

## STEP 4 – Document Chunking

### (i) Fixed-Size Split (~20 words per chunk)
- **Chunk 1 (20 words):** `"Exam Rules. Students must reach the hall 15 minutes early. Mobile phones are not allowed. Basic calculators are permitted. Attendance"`
- **Chunk 2 (20 words):** `"Rules. 85% attendance is required to write the exam. Medical leave needs a certificate within 3 days. Lab Rules. Labs"`
- **Chunk 3 (12 words):** `"must be submitted on GitHub. Late submissions lose 1 mark per day."`

### (ii) Heading-Based (Semantic) Split
- **Chunk 1 (Exam Rules):** `"Exam Rules. Students must reach the hall 15 minutes early. Mobile phones are not allowed. Basic calculators are permitted."`
- **Chunk 2 (Attendance Rules):** `"Attendance Rules. 85% attendance is required to write the exam. Medical leave needs a certificate within 3 days."`
- **Chunk 3 (Lab Rules):** `"Lab Rules. Labs must be submitted on GitHub. Late submissions lose 1 mark per day."`

### Which split will give better answers, and why?
Heading-based (semantic) chunking gives better answers because each chunk stays focused on a single, complete policy topic without cutting sentences or headings in half. Fixed-size chunking splits *"Attendance Rules"* across Chunks 1 and 2 and mixes *"Lab Rules"* with *"Attendance Rules"*, which adds irrelevant noise during retrieval and can cause incomplete or confused answers.

---

## STEP 5 – Semantic Search and Embeddings

**Query:** `"Can I take my phone into the exam?"`

### Ranking of Heading-Based Chunks (Most to Least Relevant)
1. **Rank 1 (Most Relevant): Chunk 1 – Exam Rules** (directly addresses exam hall entry and prohibited items).
2. **Rank 2 (Low Relevance): Chunk 2 – Attendance Rules** (mentions *"write the exam"*, giving minor topical overlap, but says nothing about phones).
3. **Rank 3 (Least Relevant): Chunk 3 – Lab Rules** (only covers GitHub lab submissions and late penalties).

### Why Semantic Search Finds the Right Chunk
Embedding models convert both the query and each chunk into dense numerical vectors that capture meaning rather than exact keywords. In vector space, *"phone"* lies close to *"mobile phones"*, and *"take into the exam"* is semantically similar to *"reach the hall"* and *"not allowed"* in an exam context—so Chunk 1 achieves the highest cosine similarity score even without exact word matches.

---

## STEP 6 – RAG Pipeline with LangChain and a Vector Database

### Pipeline Diagram
```text
+-------------+     +-------------+     +-------------------+     +-------------------+
|  Documents  | --> |   Loader    | --> |   Text Splitter   | --> |  Embedding Model  |
| (Exam PDFs) |     | (PyPDFLoader|     | (RecursiveChar-   |     | (all-MiniLM-      |
|             |     |  )          |     |  acterTextSplitter|     |  L6-v2)           |
+-------------+     +-------------+     +-------------------+     +-------------------+
                                                                            |
                                                                            v
+--------------------+     +----------------+     +---------------+     +-----------+
| Answer (w/ source) | <-- |  Prompt + LLM  | <-- |   Retriever   | <-- | Vector DB |
| (Cite Rule/Section)|     | (ChatPrompt +  |     | (Chroma       |     | (Chroma)  |
|                    |     |  Gemini/Llama3)|     |  Similarity)  |     |           |
+--------------------+     +----------------+     +---------------+     +-----------+
```

### Tools Used per Box
1. **Documents:** Official College Exam Handbook, Timetable & Academic Policy PDFs
2. **Loader:** `PyPDFLoader` (LangChain)
3. **Text Splitter:** `RecursiveCharacterTextSplitter` (LangChain)
4. **Embedding Model:** `sentence-transformers/all-MiniLM-L6-v2` (HuggingFace)
5. **Vector DB:** `Chroma` (ChromaDB)
6. **Retriever:** `Chroma.as_retriever(search_kwargs={"k": 3})`
7. **Prompt + LLM:** `ChatPromptTemplate` + `Gemini 2.5 Flash` (or `Llama-3-8B` via Groq)
8. **Answer (with source):** Final response including the cited rule heading/page number

### Chosen RAG Pattern & Justification
- **Pattern:** **Conversational RAG (uses chat memory)**
- **Why it fits:** Students frequently ask multi-turn follow-up questions (e.g., *"When is the exam?"* → *"Can I bring a calculator?"* → *"What if I'm late?"*). Conversational RAG combines retrieved policy chunks with short-term chat history so the bot understands follow-up context without forcing the student to repeat details.

---

## STEP 7 – Systematic Prompt Engineering

### RAG Prompt v1 (Plain 1-liner)
> `Answer the student's question using the following context: {context}. Question: {question}`

### RAG Prompt v2 (Structured & Grounded)
> `You are ExamBuddy, an official campus exam assistant. Answer the student's question ONLY using the provided context below. Always cite the rule heading or document source in your answer. If the answer is not found in the context, reply: "I don't know based on the current exam documents—please check with the Exam Cell or your faculty."`  
> `Context: {context} | Chat History: {chat_history} | Question: {question}`

### Rubric Score (Out of 3)
| Prompt | Grounded (1) | Cites Source (1) | Handles Unknown Questions (1) | Total Score |
| :--- | :---: | :---: | :---: | :---: |
| **Prompt v1** | **1** (uses context, though weak constraint) | **0** (does not ask for source) | **0** (no fallback if answer is missing) | **1 / 3** |
| **Prompt v2** | **1** (strictly "ONLY using provided context") | **1** (requires citing rule/document) | **1** (explicit "I don't know" fallback) | **3 / 3** |

---

## STEP 8 – Production Deployment Plan

1. **Where will it run?** Deployed as a lightweight web app on **Hugging Face Spaces** (or **Streamlit Cloud**) backed by a **Chroma** vector store.
2. **How will you keep it free or low-cost?** Use free-tier hosting (Streamlit Cloud/HF Spaces), open-source local embeddings (`all-MiniLM-L6-v2`), and free-tier LLM APIs (e.g., Gemini free tier or Groq).
3. **How will you update documents?** Maintain a versioned GitHub/admin folder for official PDFs and run an automated re-indexing script whenever the Exam Cell uploads a new circular.
4. **What will you monitor?** Track response latency, retrieval similarity scores, `"I don't know"` fallback rates, and a student thumbs-up/down feedback button to catch wrong or outdated answers.
5. **How will you protect student privacy?** Do not require sensitive personal IDs in prompts, strip/anonymize PII before logging, encrypt stored episodic reminders, and enforce role-based access so students only see their own data.
