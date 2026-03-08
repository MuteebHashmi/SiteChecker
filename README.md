# SiteChecker — AI-Powered Website Health Monitor

SiteChecker is an intelligent automation system that continuously monitors website health by combining web scraping, AI-powered issue analysis, and automated workflow triggers. It runs on scheduled 2-hour cycles, detects anomalies autonomously using LangChain, and automatically creates GitHub issues when problems are found — eliminating the need for manual monitoring.

---

## 🛠 Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-000000?style=flat&logo=chainlink&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EF6C00?style=flat&logo=n8n&logoColor=white)

---

## ⚙️ Features

- Automated web scraping on 2-hour scheduled cycles
- AI-powered issue detection using LangChain
- FastAPI backend for data ingestion and processing
- SQLite database for persistent storage
- Streamlit dashboard for real-time visualisation
- GitHub API integration for automated issue creation

---

## 🚀 How to Run Locally

**1. Clone the repo**
```bash
git clone https://github.com/MuteebHashmi/SiteChecker.git
cd SiteChecker
```

**2. Install dependencies**
```bash
pip install -r requirements.txt
```

**3. Set up environment variables**
Create a `.env` file in the root directory:
```
OPENAI_API_KEY=your_openai_key
GITHUB_TOKEN=your_github_token
GITHUB_REPO=your_username/your_repo
```

**4. Run the FastAPI backend**
```bash
uvicorn main:app --reload
```

**5. Run the Streamlit dashboard**
```bash
streamlit run dashboard.py
```

---

## 📁 Project Structure
```
SiteChecker/
├── main.py          # FastAPI backend
├── scraper.py       # Web scraping logic
├── analyzer.py      # LangChain AI analysis
├── dashboard.py     # Streamlit dashboard
├── database.py      # SQLite database handler
├── requirements.txt
└── .env.example
```

---

## 📫 Contact
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/muteeb-hashmi)
