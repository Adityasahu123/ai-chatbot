# 🤖 AI Chatbot using FastAPI & Local LLM (Qwen 2.5)

A full-stack AI chatbot application built using **FastAPI** for the backend and **React.js** for the frontend, powered by a **local Large Language Model (Qwen 2.5 via Ollama)**.  
The chatbot runs completely **offline**, making it fast, private, and cost-efficient.

---

## 🚀 Features

- 🧠 Uses **Qwen 2.5 (7B)** local LLM via **Ollama**
- ⚡ FastAPI backend with REST API
- 🌐 React.js frontend chatbot UI
- 🔄 Real-time question → response flow
- 🔐 No cloud API keys required
- 🖥️ Runs fully on local machine
- 🧱 Clean backend–frontend separation

---

## 🗂️ Project Structure

Ai-chatbot/
├── qwen-chatbot/ # Backend (FastAPI)
│ ├── server.py
│ └── requirements.txt
│
├── qwen-chatbot-ui/ # Frontend (React)
│ ├── src/
│ ├── public/
│ └── package.json
│
└── README.md

yaml
Copy code

---

## 🛠️ Tech Stack

**Backend**
- Python
- FastAPI
- Ollama
- Qwen 2.5 (Local LLM)

**Frontend**
- React.js
- Axios
- HTML / CSS

---

## ⚙️ Prerequisites

Make sure you have installed:

- Python 3.9+
- Node.js (v18+ recommended)
- Git
- Ollama

### Install Ollama & Model
```bash
ollama pull qwen2.5:7b
▶️ How to Run the Project
1️⃣ Clone the Repository
bash
Copy code
git clone https://github.com/Adityasahu123/ai-chatbot.git
cd ai-chatbot
2️⃣ Run Backend (FastAPI)
bash
Copy code
cd qwen-chatbot
python -m venv venv
venv\Scripts\activate
pip install fastapi uvicorn ollama pydantic
uvicorn server:app --reload
Backend runs at:

cpp
Copy code
http://127.0.0.1:8000
3️⃣ Run Frontend (React)
Open a new terminal:

bash
Copy code
cd qwen-chatbot-ui
npm install
npm start
Frontend runs at:

arduino
Copy code
http://localhost:3000
🔗 API Endpoint
POST /chat
Request

json
Copy code
{
  "message": "Hello AI"
}
Response

json
Copy code
{
  "response": "Hello! How can I help you today?"
}
🧠 How It Works
User enters a message in the UI

React sends request to FastAPI

FastAPI sends prompt to Qwen 2.5 via Ollama

Model generates response

Response is returned to UI
