# 📄 PDF Question Answering with Astra DB & LangChain

A simple **Question-Answering (QA) system** built using **Astra DB (Vector Search)** and **LangChain**, capable of extracting information from PDFs and answering user queries using LLMs.

---

## 🚀 Overview

This project demonstrates how to build a **Retrieval-Augmented Generation (RAG)** pipeline:

* 📥 Extract text from PDF documents
* 🔍 Store embeddings in Astra DB (Vector Database)
* 🤖 Retrieve relevant chunks using vector search
* 💬 Generate answers using an LLM (OpenAI)

---

## 🛠️ Tech Stack

* **LangChain** – Orchestration framework
* **Astra DB** – Vector database (Cassandra-based)
* **OpenAI API** – LLM for answer generation
* **Python** – Core programming language

---

## 📋 Pre-requisites

Before running this project, make sure you have:

* ✅ Astra DB account with **Vector Search enabled**
* ✅ Database Token (Role: *Database Administrator*)
* ✅ Astra DB **Database ID**
* ✅ OpenAI API Key

---

## ⚙️ Setup Instructions

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/pdf-qa-astra-langchain.git
cd pdf-qa-astra-langchain
```

---

### 2️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

### 3️⃣ Configure Environment Variables

Create a `.env` file in the root directory:

```env
ASTRA_DB_API_ENDPOINT=your_astra_db_endpoint
ASTRA_DB_APPLICATION_TOKEN=your_astra_token
ASTRA_DB_ID=your_database_id
OPENAI_API_KEY=your_openai_api_key
```

---

## ▶️ Running the Project

```bash
python app.py
```

---

## 🔄 Workflow

1. 📄 Load PDF document
2. ✂️ Split text into chunks
3. 🧠 Generate embeddings
4. 💾 Store embeddings in Astra DB
5. 🔍 Retrieve relevant chunks
6. 🤖 Generate answers using LLM

---

## 💡 Example Use Case

```text
Q: What are the key findings in the document?
A: The document highlights...
```

---

## 📁 Project Structure

```
├── app.py
├── requirements.txt
├── .env
├── data/
│   └── sample.pdf
└── README.md
```

---

## ✨ Features

* 🔎 Semantic search using vector embeddings
* ⚡ Fast retrieval with Astra DB
* 🤖 LLM-powered contextual answers
* 📄 Works with any PDF document

---

## 📌 Future Improvements

* Add Streamlit UI
* Support multiple PDFs
* Add chat history memory
* Deploy on cloud

---

## 🤝 Contributing

Feel free to fork this repo and submit pull requests!

---

## 📜 License

This project is licensed under the MIT License.

---

## 🙌 Acknowledgements

* LangChain
* Astra DB
* OpenAI

---
