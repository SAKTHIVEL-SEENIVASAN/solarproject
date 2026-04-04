# ☀ SolarMind AI — Intelligent Solar PV Analytics Platform

An AI-powered solar analytics dashboard that transforms raw PV system data into actionable insights, fault detection, and automated reports — powered by a local LLM using Ollama.

---

## 🚀 Overview

SolarMind AI is a **full-stack analytics + AI assistant system** designed for solar PV monitoring.

It enables:

* 📊 Real-time dashboard visualization
* 🔌 String-level performance analysis
* 🔴 Fault detection engine
* 🔋 Energy analytics
* 🤖 AI assistant (LLM-powered via Ollama)
* 🧾 Automated report generation

This project simulates a **production-grade solar monitoring system (SCADA-like)**.

---

## 🧠 Key Features

### 📊 Dashboard Analytics

* Active Power tracking (kW)
* Efficiency monitoring (%)
* Temperature trends (°C)
* Daily energy generation (kWh)

### 🔌 String Analysis

* Detect underperforming strings
* Compare string current (Imp)
* Identify mismatch and imbalance

### 🔴 Fault Detection Engine

* Dead strings (0 current)
* Underperformance detection
* High temperature alerts
* Low power factor warnings
* Insulation fault detection

### 🔋 Energy Analysis

* Daily and cumulative energy
* Peak production tracking
* Low-performance day detection

### 🤖 AI Assistant (Ollama + LLM)

* Ask natural language questions
* Get insights from your data
* Auto-generate charts in chat

### 🧾 Auto Report Generator

* Generates full PV system report
* Includes:

  * System overview
  * Fault summary
  * Energy analysis
  * Recommendations

---

## 🏗️ Tech Stack

### Frontend

* HTML, CSS (Custom UI)
* JavaScript (Vanilla)
* Chart.js (visualizations)

### Data Processing

* PapaParse (CSV parsing)
* SheetJS (XLSX support)

### AI Integration

* Ollama (local LLM runtime)
* Llama3 model

---

## 📂 Project Structure

```
Solar-Project/
│
├── solar_ai_dashboard.html   # Main application
├── Solar - Data.xlsx         # Sample dataset
├── .gitignore
└── README.md
```

---

## ⚙️ Setup Instructions

### 1️⃣ Clone the Repository

```
git clone https://github.com/AiseriLab/Solar-Project.git
cd Solar-Project
```

---

### 2️⃣ Install Ollama

Download:
👉 https://ollama.com

Then run:

```
ollama serve
```

---

### 3️⃣ Pull LLM Model

```
ollama pull llama3
```

---

### 4️⃣ Run the App

Just open:

```
solar_ai_dashboard.html
```

Or run local server:

```
python -m http.server 8000
```

Then open:

```
http://localhost:8000
```

---

## 📊 How to Use

1. Upload your solar dataset (CSV/XLSX)
2. Explore dashboard metrics
3. Check:

   * String performance
   * Fault detection
   * Energy analysis
4. Use AI Assistant:

   * Ask: "Which string is faulty?"
   * Ask: "Show power trend"
5. Generate automated report

---

## 🤖 AI Capabilities

The assistant:

* Reads structured PV data
* Generates insights
* Detects anomalies
* Produces charts dynamically

Example queries:

* "Which string is underperforming?"
* "Show efficiency trend"
* "Any faults detected?"
* "Give full system summary"

---

## 🔍 System Architecture

```
User → Upload Data → Data Processing → Analytics Engine
                                  ↓
                             Fault Detection
                                  ↓
                        Visualization (Chart.js)
                                  ↓
                       AI Assistant (Ollama + LLM)
```

---

## ⚡ Performance Highlights

* Handles large datasets efficiently
* Smart column auto-detection
* Real-time chart rendering
* Local AI inference (no cloud needed)

---

## 🧠 Skills Demonstrated

* Full-stack development
* Data analytics & visualization
* AI/LLM integration
* System design
* Fault detection logic
* UI/UX engineering

---

## 📌 Future Improvements

* Backend integration (FastAPI / Node.js)
* Database storage (PostgreSQL)
* Real-time IoT data streaming
* Authentication system
* Cloud deployment

---

## 🏆 Author

**Sakthi (AiseriLab)**

---

## ⭐ Project Value

This project demonstrates:

> Building an end-to-end AI-powered industrial analytics system using real-world solar PV data.


