# 📈 NexTrade AI — News-Driven Algorithmic Trading Platform
 
> **Built during my internship at [Wayspire](https://wayspire.com) (May 2024 – Jul 2024)**  
> An AI-powered trading platform that transforms real-time financial news into actionable trading signals using NLP, LLM agents, and high-performance APIs.
 
---
 
## 🚀 Overview
 
NexTrade AI is a news-driven algorithmic trading platform that ingests thousands of financial news articles daily, extracts market-relevant signals using state-of-the-art NLP models, and executes data-backed trading strategies — all in real time.
 
The platform leverages **FinBERT** for financial sentiment analysis, **spaCy NER** for entity extraction, and a **GPT-4o + LangChain agent** to translate plain-English market theses into fully back-tested trading strategies.
 
---
 
## ✨ Features
 
- 📰 **Real-Time News Ingestion** — Processes 50,000+ daily news articles via Apache Kafka
- 🤖 **NLP Signal Generation** — FinBERT sentiment analysis + spaCy Named Entity Recognition to extract alpha signals across 150+ equities
- 🧠 **LLM Trading Agent** — GPT-4o + LangChain agent converts natural-language market hypotheses into auto-tuned momentum/pairs strategies
- 📊 **Backtesting Engine** — Strategies back-tested on 5 years of tick data; achieved **+18% CAGR** over Nifty50 benchmark
- ⚡ **Low-Latency Signal API** — FastAPI on AWS ECS with **<100ms p99 latency**
- 📡 **Live Dashboard** — Real-time signal visualization via Next.js frontend
---
 
## 🏗️ Architecture
 
```
News Sources (RSS / APIs)
        │
        ▼
  Apache Kafka (Message Queue)
        │
        ▼
  NLP Pipeline
  ├── FinBERT (Sentiment Analysis)
  └── spaCy (Named Entity Recognition)
        │
        ▼
  Alpha Signal Generator (150 Equities)
        │
        ├──► LLM Agent (GPT-4o + LangChain)
        │         └── Strategy Auto-Tuner
        │               └── Backtesting Engine (5yr tick data)
        │
        ▼
  FastAPI Signal Server (AWS ECS)
  <100ms p99 latency
        │
        ▼
  Next.js Live Dashboard
```
 
---
 
## 📊 Performance Metrics
 
| Metric | Value |
|---|---|
| News Articles Processed / Day | 50,000+ |
| Equities Covered | 150 |
| Sharpe Ratio | **0.71** |
| Directional Accuracy | **64%** |
| CAGR vs Nifty50 | **+18%** |
| API p99 Latency | **<100ms** |
| Backtesting Window | 5 Years |
 
---
 
## 🛠️ Tech Stack
 
| Category | Technologies |
|---|---|
| **Message Queue** | Apache Kafka |
| **NLP / AI** | FinBERT, spaCy, LangChain, GPT-4o |
| **Backend** | FastAPI (Python) |
| **Frontend** | Next.js |
| **Cloud** | AWS ECS |
| **ML Tooling** | HuggingFace, scikit-learn |
 
---
 
## 🔧 Setup & Installation
 
> ⚠️ **Note:** This project is currently under development. Full setup instructions will be added once the codebase is open-sourced.
 
```bash
# Clone the repository
git clone https://github.com/VaishnaviSaw01/nextrade-ai.git
cd nextrade-ai
 
# (Coming soon) Install dependencies and run locally
```
 
---
 
## 📌 Status
 
🚧 **This project is a work in progress.**  
Core modules built during the Wayspire internship are being cleaned up and documented for public release. Stay tuned!
 
---
 
## 🏢 Built At
 
**Wayspire** — Artificial Intelligence Internship  
📅 May 2024 – July 2024
 
This platform was designed, developed, and deployed as part of my AI internship at Wayspire, where I worked on building production-grade intelligent systems at the intersection of NLP and quantitative finance.
 
---
 
## 👩‍💻 Author
 
**Vaishnavi Saw**  
[![LinkedIn](https://img.shields.io/badge/LinkedIn-vaishnavi--saw-blue?logo=linkedin)](https://linkedin.com/in/vaishnavi-saw)
[![GitHub](https://img.shields.io/badge/GitHub-VaishnaviSaw01-black?logo=github)](https://github.com/VaishnaviSaw01)
[![Email](https://img.shields.io/badge/Email-vaishnavisaw2005%40gmail.com-red?logo=gmail)](mailto:vaishnavisaw2005@gmail.com)
 
---
 
## 📄 License
 
This project is currently private. License terms will be added upon public release.
 
