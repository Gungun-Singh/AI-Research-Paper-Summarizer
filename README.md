# 📄 AI Research Paper Summarizer

An AI-powered web application that summarizes research papers into concise, structured insights using Large Language Models (LLMs). Simply upload a research paper in PDF format, and the application generates an academic-style summary, key points, keywords, technical difficulty score, and sentiment analysis.

## 🚀 Features

- 📑 Upload research papers in PDF format
- 🤖 AI-generated structured summaries
- 📝 Abstract-level summary
- 🔟 Top 10 key points
- 🔍 Technical keyword extraction
- 📊 Technical difficulty rating (1–10)
- 💭 Sentiment analysis with justification
- 🌐 Simple and interactive Streamlit interface

---

## 🛠️ Tech Stack

- Python
- Streamlit
- CAMEL AI Framework
- Groq API
- Llama 3.1 8B Instant
- pdfplumber
- python-dotenv

---

## 📂 Project Structure

```
AI-Research-Paper-Summarizer/
│
├── app.py                 # Streamlit application
├── agent.py               # LLM agent and summarization logic
├── requirements.txt       # Project dependencies
├── api.env                # Environment variables (not committed)
├── .gitignore
└── README.md
```

---

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/Gungun-Singh/AI-Research-Paper-Summarizer.git

cd AI-Research-Paper-Summarizer
```

### 2. Create a virtual environment

Windows

```bash
python -m venv venv
venv\Scripts\activate
```

Linux/Mac

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Create an environment file

Create a file named **api.env**

```env
GROQ_API_KEY=your_groq_api_key
```

### 5. Run the application

```bash
streamlit run app.py
```

---

## 💡 How It Works

1. Upload a research paper (PDF).
2. Text is extracted using **pdfplumber**.
3. The extracted content is processed by an LLM through the **Groq API**.
4. The AI generates:
   - Abstract-level summary
   - Top 10 key points
   - Keywords
   - Technical difficulty score
   - Sentiment analysis
5. Results are displayed in the Streamlit web application.

---

## 📸 Demo

Live Demo:
https://ai-research-paper-summarizer-gungun.streamlit.app/

GitHub Repository:
https://github.com/Gungun-Singh/AI-Research-Paper-Summarizer

---

## 📌 Future Improvements

- Summarize very large PDFs using chunking
- Multi-paper comparison
- Citation extraction
- Question Answering over research papers
- Download summary as PDF
- Support multiple LLM providers

---

## 👩‍💻 Author

**Gungun Singh**

LinkedIn: https://www.linkedin.com/in/gungun-singh/

GitHub: https://github.com/Gungun-Singh

---

## 📄 License

This project is intended for educational and portfolio purposes.
