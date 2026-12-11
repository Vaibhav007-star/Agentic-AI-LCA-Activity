# LCA Activity – Unit 5: Step 9 Peer Feedback & Stream Post Guide
**Student:** Vaibhav | **Roll No:** 24215227 | **Class:** 6BDA

---

## 1. Your Google Classroom Stream Post
**Image to Attach:** `Step6_RAG_Pipeline.png` (saved in `activity-5/`)  
**Topic:** LCA Activity – Unit 5  

**Post Caption (Copy & Paste):**
> **LCA Activity 5 – Step 6 RAG Pipeline | ExamBuddy (Exam Help Bot)**  
> **Name:** Vaibhav | **Roll No:** 24215227 | **Class:** 6BDA  
> **Pipeline:** Documents (Exam PDFs) → `PyPDFLoader` → `RecursiveCharacterTextSplitter` → `all-MiniLM-L6-v2` → `Chroma` → `Chroma.as_retriever()` → `ChatPromptTemplate` + Gemini/Llama-3 → Answer (with rule citation).  
> **Chosen Pattern:** **Conversational RAG** (uses chat memory so students can ask follow-up questions without repeating the exam name).

---

## 2. Peer Feedback Replies (Reply to 2 Classmates)
Rule: Give **1 Strength** and **1 Suggestion** on any 2 classmates' Step 6 pipeline posts.

### Sample Reply 1 (For Basic RAG / Placement / Exam Bot)
> **Strength:** Very clean end-to-end pipeline—pairing `PyPDFLoader` with `RecursiveCharacterTextSplitter` and `Chroma` is a solid, practical choice for keeping policy chunks well-structured.  
> **Suggestion:** Since students often ask follow-up questions in the same session, adding short-term chat memory (**Conversational RAG**) would make multi-turn queries much smoother.

### Sample Reply 2 (For Library / Hostel / Custom Bot)
> **Strength:** Great selection of lightweight open-source tools (like `all-MiniLM-L6-v2` embeddings), which keeps the pipeline fast and free to host for campus use.  
> **Suggestion:** You could add **metadata filtering** (e.g., filtering by academic year or department) or a **re-ranking step** in the retriever so outdated circulars don't mix with current rules.

### Sample Reply 3 (Backup – For Agentic RAG or Re-ranking Pipeline)
> **Strength:** Strong choice of RAG pattern—handling complex or ambiguous student queries with better retrieval control really improves answer accuracy.  
> **Suggestion:** Make sure to include a clear `"I don't know"` fallback and source citation in the final Prompt + LLM box so the bot never hallucinates campus rules.

---

## 3. Quick Checklist When Reviewing a Classmate's Pipeline
1. Are all **8 boxes** present in order (`Documents → Loader → Text Splitter → Embedding model → Vector DB → Retriever → Prompt + LLM → Answer (with source)`)?
2. Is **1 specific tool** named for each box?
3. Does the chosen **RAG pattern** match how students actually chat with that bot?
