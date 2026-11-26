
# ✈️ Multi-Agent AI Travel Booking System

An AI-powered travel assistant built using **LangGraph, LangChain, and Large Language Models (LLMs)** to simplify travel planning through an intelligent multi-agent workflow. The system helps users search for flights, plan trips, and generate personalized travel itineraries by coordinating multiple specialized AI agents.

## 🚀 Project Overview

The Multi-Agent AI Travel Booking System uses an agent-based architecture to automate different stages of travel planning. Instead of relying on a single AI model, the system coordinates specialized agents to process user requests, retrieve travel information, and generate relevant recommendations.

The application integrates travel-related APIs and an interactive Streamlit interface to provide a convenient travel-planning experience.

## ✨ Key Features

- **AI-Powered Travel Planning:** Understands user travel requirements and assists with planning.
- **Multi-Agent Architecture:** Uses LangGraph to coordinate specialized agents and manage workflow execution.
- **Flight Search:** Integrates the AviationStack API to retrieve flight-related information.
- **Intelligent Recommendations:** Uses LLMs to generate contextual travel suggestions.
- **Travel Itinerary Generation:** Helps organize travel plans based on user requirements.
- **Web Information Retrieval:** Uses Tavily Search API to retrieve relevant travel information.
- **Interactive Interface:** Provides a user-friendly interface through Streamlit.
- **Database Integration:** Uses PostgreSQL for structured data storage.

## 🧠 System Architecture

The system follows a multi-agent workflow in which different agents handle specific tasks.

```text
             User Input
                 |
                 v
       Travel Planning Request
                 |
                 v
          LangGraph Workflow
                 |
        +--------+--------+
        |        |        |
        v        v        v
     Flight   Research  Planning
     Agent     Agent     Agent
        |        |        |
        v        v        v
   Aviation  Tavily API  LLM-Based
   Stack API             Processing
        |        |        |
        +--------+--------+
                 |
                 v
       Response Generation
                 |
                 v
        Travel Recommendations
                 |
                 v
             Streamlit UI
```

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| LLM | Groq - LLaMA 3.3 70B |
| AI Framework | LangChain |
| Agent Orchestration | LangGraph |
| User Interface | Streamlit |
| Flight Data API | AviationStack |
| Web Search API | Tavily |
| Database | PostgreSQL |
| Environment Management | python-dotenv |

## 📂 Project Structure

```text
Multi-Agent-AI-System-Using-LangGraph/
│
├── app.py
├── main.py
├── agents/
├── tools/
├── database/
├── utils/
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

*Update this structure to match your actual repository.*

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/sarthakmeher/Multi-Agent-AI-System-Using-LangGraph.git
```

### 2. Navigate to the Project Directory

```bash
cd Multi-Agent-AI-System-Using-LangGraph
```

### 3. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate it on Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure Environment Variables

Create a `.env` file in the root directory:

```env
GROQ_API_KEY=your_groq_api_key
TAVILY_API_KEY=your_tavily_api_key
AVIATIONSTACK_API_KEY=your_aviationstack_api_key
DATABASE_URL=your_postgresql_connection_string
```

Replace the placeholder values with your actual API credentials and database connection details.

**Important:** Never upload your `.env` file or expose API keys on GitHub.

### 6. Run the Application

If your Streamlit entry point is `app.py`:

```bash
streamlit run app.py
```

## 🔑 API Integrations

| API / Service | Purpose |
|---|---|
| Groq API | LLM-powered reasoning and response generation |
| Tavily Search API | Web search and travel information retrieval |
| AviationStack API | Flight-related information |
| PostgreSQL | Structured data storage |

## 🎯 Project Objectives

- Explore practical applications of Agentic AI.
- Implement multi-agent collaboration using LangGraph.
- Integrate external APIs with LLM-based applications.
- Automate travel research and planning workflows.
- Build an interactive AI-powered application.

## 🔮 Future Enhancements

- Hotel search and reservation integration.
- Additional travel booking API integrations.
- Personalized recommendations based on user preferences.
- Budget estimation and expense tracking.
- Multi-city trip planning.
- Improved memory and conversational context.
- Deployment with cloud infrastructure.

## 👨‍💻 Author

**Sarthak Meher**

- GitHub: [@sarthakmeher](https://github.com/sarthakmeher)

## ⭐ Support

If you find this project interesting, consider giving the repository a ⭐ on GitHub.

---

*Built to explore the potential of Multi-Agent AI, LLMs, and intelligent travel automation.*
