# 🔬 Patent Innovation Predictor

> **An agentic AI system for patent trend analysis and future technology prediction**, built with **Ollama, OpenSearch, and CrewAI**.

[![Patent Innovation Predictor](https://img.shields.io/badge/Patent%20Innovation%20Predictor-FF0000?logo=youtube\&logoColor=white\&style=for-the-badge)](https://www.youtube.com/watch?v=uhWXMrpS8Gg&list=PL0x86ZW374m3yeuDQ0iJ7KWRoYo1RqhvF)

---

## 📌 Overview

The **Patent Innovation Predictor** analyzes patent data to identify technology trends and predict potential future innovations in specific technology areas, with a focus on **lithium battery technology**.

The system uses a **multi-agent architecture**, where specialized agents handle different stages of the research process:

* 🧭 **Research Direction**
* 🔎 **Patent Retrieval**
* 📊 **Data Analysis**
* 🔮 **Innovation Forecasting**

The goal is to combine these specialized capabilities into a structured agentic workflow for patent research and technology prediction.

---

## 🏗️ System Architecture

The application is organized into four major layers:

```text
┌───────────────────────────────────────────────────────────────┐
│                    User Interface Layer                       │
└───────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌───────────────────────────────────────────────────────────────┐
│                 Agent Orchestration Layer                     │
│                                                               │
│  ┌──────────────────┐   ┌────────────────┐  ┌───────────────┐ │
│  │ Research Director│   │Patent Retriever│  │ Data Analyst  │ │
│  └──────────────────┘   └────────────────┘  └───────────────┘ │
│                                                               │
│  ┌──────────────────┐                                         │
│  │Innovation        │                                         │
│  │Forecaster        │                                         │
│  └──────────────────┘                                         │
└───────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌───────────────────────────────────────────────────────────────┐
│                 Knowledge Processing Layer                    │
│                                                               │
│  ┌───────────────┐    ┌───────────────┐    ┌───────────────┐ │
│  │   Semantic    │    │    Hybrid     │    │   Iterative   │ │
│  │    Search     │    │    Search     │    │    Search     │ │
│  └───────────────┘    └───────────────┘    └───────────────┘ │
└───────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌───────────────────────────────────────────────────────────────┐
│                     Data Storage Layer                        │
│                                                               │
│                         OpenSearch                            │
│                                                               │
└───────────────────────────────────────────────────────────────┘
```

### 🔄 Architecture at a Glance

| Layer                    | Responsibility                                          |
| ------------------------ | ------------------------------------------------------- |
| **User Interface**       | Provides the interface for interacting with the system  |
| **Agent Orchestration**  | Coordinates specialized research and forecasting agents |
| **Knowledge Processing** | Performs semantic, hybrid, and iterative search         |
| **Data Storage**         | Stores and retrieves patent data using OpenSearch       |

---

## 🤖 Multi-Agent System

The system divides the research process into specialized agent responsibilities:

### 🧭 Research Director

Determines the research direction and coordinates the overall patent analysis process.

### 🔎 Patent Retriever

Retrieves relevant patent information from the available patent dataset.

### 📊 Data Analyst

Analyzes retrieved patent information to identify meaningful patterns and trends.

### 🔮 Innovation Forecaster

Uses the analyzed information to identify potential future innovations and technology directions.

---

## 🔍 Knowledge Processing

The system uses multiple search strategies to process the patent knowledge base:

### Semantic Search

Finds patent information based on semantic similarity between the query and stored patent data.

### Hybrid Search

Combines different search approaches to improve the retrieval of relevant patent information.

### Iterative Search

Allows the research process to progressively refine and expand its search.

---

## 🗄️ Data Storage

**OpenSearch** acts as the primary data storage and search layer.

The patent dataset is pre-loaded into OpenSearch and used as the knowledge base for the agentic research workflow.

By default, the OpenSearch instance runs on:

```text
localhost:9200
```

---

## 🛠️ Tech Stack

| Technology       | Purpose                                |
| ---------------- | -------------------------------------- |
| **Python 3.10+** | Application development                |
| **Ollama**       | Running local LLM models               |
| **OpenSearch**   | Patent data storage and search         |
| **CrewAI**       | Multi-agent orchestration              |
| **Docker**       | Running Ollama and OpenSearch services |

---

## ⚙️ Prerequisites

Before running the application, make sure you have:

* **Python 3.10+**
* **Ollama** for running local LLM models
* **OpenSearch** running locally
* Access to patent data pre-loaded into OpenSearch

---

## 🚀 Installation

### 1. Clone the repository

Clone the repository and navigate to the project directory.

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate the environment:

```bash
source .venv/bin/activate
```

---

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

---

### 4. Start Ollama with Docker

Run Ollama as a Docker container:

```bash
docker run -d \
  -v ollama:/root/.ollama \
  -p 11434:11434 \
  --name ollama \
  ollama/ollama
```

---

### 5. Pull the required models

Pull the language model:

```bash
docker exec -it ollama ollama run deepseek-r1:1.5b
```

Pull the embedding model:

```bash
docker exec -it ollama ollama run nomic-embed-text
```

> `nomic-embed-text` is used for embeddings.

---

### 6. Start OpenSearch

Start the OpenSearch service using Docker Compose:

```bash
docker compose -f docker-compose.yml
```

Make sure OpenSearch is available at:

```text
localhost:9200
```

If your OpenSearch instance runs somewhere else, update the corresponding connection settings in the code.

---

## 🔐 Configuration

### Environment Variables

Environment variables are optional and can be configured using a `.env` file.

Example:

```env
# Optional API keys
SERPAPI_API_KEY=your_key_here
```

### OpenSearch Setup

The system automatically creates the necessary OpenSearch indices if they do not already exist.

---

## ▶️ Usage

Run the main application:

```bash
python agentic_rag.py
```

The application will start the agentic patent research workflow using the configured local LLM and OpenSearch knowledge base.

---

## 🧠 How the System Works

At a high level, the workflow follows this path:

```text
User Query
    │
    ▼
Research Direction
    │
    ▼
Patent Retrieval
    │
    ▼
Knowledge Processing
    │
    ├── Semantic Search
    ├── Hybrid Search
    └── Iterative Search
    │
    ▼
Data Analysis
    │
    ▼
Innovation Forecasting
    │
    ▼
Future Technology Insights
```

This architecture separates **research planning, information retrieval, knowledge processing, analysis, and forecasting** into distinct components, making the overall system easier to understand and extend.

---

## 🎯 Project Focus

The current implementation focuses on **patent trend analysis and future technology prediction**, particularly within the **lithium battery technology** domain.

The architecture is designed around a multi-agent approach so that different stages of the research process can be handled by specialized components.

---

## 📺 Project Walkthrough

[![Watch the Project Walkthrough](https://img.shields.io/badge/▶%20Watch%20Project%20Walkthrough-FF0000?style=for-the-badge)](https://www.youtube.com/watch?v=uhWXMrpS8Gg&list=PL0x86ZW374m3yeuDQ0iJ7KWRoYo1RqhvF)

---

## 📁 Project Structure

The project contains the core components required for the agentic research and retrieval workflow:

```text
product-research-ai-agent/
│
├── agentic_rag.py
├── dev.ipynb
├── docker-compose.yml
├── embedding.py
├── helper.py
├── information_collector.py
├── ingestion.py
├── opensearch_client.py
├── patent_analyzer_app.py
├── patent_crew.py
├── patent_search_tools.py
├── requirements.txt
└── README.md
```

---

## 💡 Key Concepts Demonstrated

This project brings together several important concepts in modern AI application development:

* **Agentic AI**
* **Multi-agent systems**
* **Local LLM inference**
* **Semantic search**
* **Hybrid search**
* **Iterative search**
* **Embeddings**
* **Vector-based information retrieval**
* **Knowledge processing**
* **Patent data analysis**
* **Technology trend analysis**
* **Innovation forecasting**
* **OpenSearch**
* **Docker-based infrastructure**

---

## 📌 Summary

The **Patent Innovation Predictor** combines **multi-agent orchestration, local LLM inference, semantic/hybrid search, and OpenSearch** to analyze patent data and identify potential future technology trends.

The system demonstrates how specialized AI agents and search-based knowledge processing can be combined to build an end-to-end **agentic research and forecasting workflow**.
