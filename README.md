
# 🧠 InsightSphere – Conversational Data Intelligence

**Simplifying Data Analysis through Natural Language Interaction**

---

## 🚀 Overview

**InsightSphere** is an intelligent web-based system that transforms **natural language queries** into **SQL commands**, allowing users to interact with databases without knowing SQL.
It enables businesses and analysts to retrieve insights, visualize data, and make faster decisions simply by asking questions in plain English.

---

## 🧩 Key Features

* 🗣️ **Natural Language to SQL Conversion** – Converts plain English queries into SQL using NLP.
* ⚙️ **Real-time Query Execution** – Runs generated queries on Google BigQuery.
* 📊 **Automated Insights & Visuals** – Uses OpenAI and Matplotlib to produce meaningful text insights and graphs.
* 🔒 **Secure Data Access** – Role-based authentication and data validation.
* 🌐 **Full-stack Integration** – React + Vite frontend, Flask + Python backend, Google Cloud infrastructure.

---

## 🏗️ System Architecture

* **Frontend:** React (Vite, Tailwind CSS)
* **Backend:** Python (Flask)
* **Database:** Google BigQuery
* **AI/NLP Engine:** OpenAI API (GPT-4)
* **Cloud Services:** Google Firestore & Cloud Storage
* **Hosting:** Firebase Hosting

---

## 💻 How It Works

1. User enters a **question in natural language** (e.g., “Show total sales for November 2024”).
2. The backend **processes and translates** it into a SQL query using NLP.
3. The query is **executed on BigQuery**, fetching structured data.
4. The system **analyzes results** and generates a concise insight summary and visual graph.
5. Results are displayed on the **web interface** in real time.

---

## 🧱 Project Structure

```
InsightSphere/
│
├── InsightSphere_Backend/
│   ├── main.py                  # Main Flask app
│   ├── openai_utils.py          # NLP and AI integration
│   ├── bigquery_utils.py        # SQL execution on BigQuery
│   ├── firestore_utils.py       # Data storage and logging
│   ├── plotting_utils.py        # Graph generation
│   ├── prompts.py               # AI prompt templates
│   ├── config.py                # API keys and environment setup
│   └── requirements.txt         # Python dependencies
│
└── InsightSphere_Frontend/
    ├── src/                     # React application code
    ├── public/                  # Static assets
    ├── package.json             # Frontend dependencies
    └── vite.config.js           # Vite configuration
```

---

## 📸 Screenshots

```
![Dashboard Screenshot](screenshots/result1.png)
![Insight Example](screenshots/result2.png)
```

---

## ⚡ Limitations

* Dependent on OpenAI and Google Cloud APIs for NLP and database access.
* Currently supports only **English** language queries.
* Works with **SQL databases** (NoSQL not supported).
* Requires internet connectivity for API interactions.


---

## 🧾 Tech Stack

| Layer         | Technology                                |
| ------------- | ----------------------------------------- |
| Frontend      | React, Tailwind CSS, Vite                 |
| Backend       | Flask (Python)                            |
| Database      | Google BigQuery                           |
| NLP Engine    | OpenAI API                                |
| Cloud         | Firebase, Firestore, Google Cloud Storage |
| Visualization | Matplotlib                                |

---

## 📄 Documentation & Resources

* **Project Report:** Refer to `InsightSphere Project Report.pdf` for complete documentation.
* **Google Cloud Console:** For managing database and APIs.
* **OpenAI API:** For NLP model setup and query translation.

---

