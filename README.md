# 🤖 AI-Powered HR Assistant (RAG Chatbot)

An AI-powered HR Assistant chatbot that answers employee questions based on HR policy documents using **Retrieval-Augmented Generation (RAG)**.

This project demonstrates how Large Language Models can be combined with vector databases to build intelligent enterprise knowledge assistants.

---

## 🚀 Demo

Ask questions like:

- What is the leave policy?
- What are employee benefits?
- What is the working hour policy?

The chatbot retrieves relevant HR policy sections and generates accurate responses.

---

## 🧠 Architecture

The system uses a **RAG (Retrieval-Augmented Generation)** pipeline.

```
User Question
      │
      ▼
Gradio Chat Interface
      │
      ▼
LangChain RetrievalQA
      │
      ▼
FAISS Vector Database
      │
      ▼
Relevant Document Chunks
      │
      ▼
OpenAI LLM (GPT)
      │
      ▼
Generated Answer
```

---

## ⚙️ Tech Stack

- Python
- LangChain
- OpenAI API
- FAISS Vector Database
- Gradio
- PyPDF
- RAG Architecture

---

## 📂 Project Structure

```
AI-HR-Assistant
│
├── hr_ass_chat_bot.py
├── README.md
├── requirements.txt
├── .env.example
└── the_nestle_hr_policy_pdf_2012.pdf
```

---

## 🔄 Workflow

1. Load HR policy PDF
2. Split document into chunks
3. Generate embeddings using OpenAI
4. Store embeddings in FAISS vector database
5. Retrieve relevant document chunks
6. Generate answers using GPT model

---

## 🛠 Installation

Clone the repository:

```bash
git clone https://github.com/nandini-1913/hr_ass_chat_bot.git
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Create a `.env` file:

```
OPENAI_API_KEY=your_api_key_here
```

Run the chatbot:

```bash
python hr_ass_chat_bot.py
```

---

## 📸 Screenshot

Add a screenshot of the chatbot interface here.
<img width="1908" height="883" alt="chatbot" src="https://github.com/user-attachments/assets/d5a28591-c5a4-46b3-b0d3-d3a9421347de" />

## 📈 Future Improvements

- Chat memory
- Source citations
- Better UI
- Deploy to cloud

---

## ⭐ If you like this project

Give it a star on GitHub!
