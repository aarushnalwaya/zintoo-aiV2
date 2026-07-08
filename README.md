# 🚀 Zintoo: AI-Powered Hyper-Local Fashion Intelligence Platform

> **PS6** — Multimodal Recommendation + Demand Forecasting + Agentic Inventory Orchestration

![Python](https://img.shields.io/badge/Python-3.9+-blue)
![FashionCLIP](https://img.shields.io/badge/Model-FashionCLIP-purple)
![Prophet](https://img.shields.io/badge/Forecast-Prophet-green)
![FastAPI](https://img.shields.io/badge/API-FastAPI-teal)
![Streamlit](https://img.shields.io/badge/Dashboard-Streamlit-red)

---

## 📋 Table of Contents

1. [Architecture](#architecture)
2. [Quick Start (Google Colab)](#quick-start-google-colab)
3. [Local Setup](#local-setup)
4. [Module Details](#module-details)
5. [API Reference](#api-reference)
6. [Folder Structure](#folder-structure)
7. [Troubleshooting](#troubleshooting)

---

## 🏗️ Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                    Streamlit Dashboard                        │
│   [Recommendations] [Demand Forecast] [Inventory Agent]      │
└──────────────────────────┬───────────────────────────────────┘
                           │
                    ┌──────▼──────┐
                    │  FastAPI    │
                    │  Backend   │
                    └──────┬──────┘
                           │
          ┌────────────────┼────────────────┐
          ▼                ▼                ▼
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│  Module 1:   │  │  Module 2:   │  │  Module 3:   │
│  FashionCLIP │  │   Prophet    │  │  ReAct Agent │
│  + FAISS     │  │  Forecaster  │  │  Orchestrator│
└──────────────┘  └──────────────┘  └──────────────┘
       │                  │                  │
  Kaggle Dataset    Open-Meteo API    Synthetic Inventory
  (44K products)    (Weather data)    (5 warehouses)
```

---

## ⚡ Quick Start (Google Colab)

### Option 1: Use the All-in-One Notebook

1. Open `notebooks/Zintoo_Complete.ipynb` in Google Colab
2. Enable GPU: `Runtime → Change runtime type → GPU`
3. Upload your `kaggle.json` when prompted
4. Run all cells sequentially

### Option 2: Clone and Run

```bash
# In a Colab cell:
!git clone <your-repo-url> zintoo
%cd zintoo
!pip install -r requirements.txt -q
!python setup_kaggle.py
```

---

## 🖥️ Local Setup

### Prerequisites
- Python 3.9+
- ~2GB disk space
- Kaggle API key (`kaggle.json`)

### Installation

```bash
# Clone the project
cd zintoo

# Install dependencies
pip install -r requirements.txt

# Setup Kaggle API and download dataset
python setup_kaggle.py

# Generate synthetic data (warehouses, demand history)
python -m data.generate_synthetic

# Preprocess the catalog
python -m data.preprocess

# Build FAISS index (takes ~10-15 min on CPU, ~2 min on GPU)
python -m models.clip_embeddings

# Run forecasts
python -m models.demand_forecast
```

### Run the Dashboard

```bash
cd zintoo
streamlit run dashboard/app.py
```

### Run the API

```bash
cd zintoo
uvicorn api.main:app --host 0.0.0.0 --port 8000 --reload
```

---

## 🧩 Module Details

### Module 1: Multimodal Recommendations
- **Model:** FashionCLIP (`patrickjohncyh/fashion-clip`)
- **Index:** FAISS IndexFlatIP (cosine similarity)
- **Modes:** Text, Image, Multimodal (weighted fusion)
- **Metrics:** Precision@K, NDCG@K

### Module 2: Demand Forecasting
- **Model:** Facebook Prophet with regressors
- **Regressors:** Weather (Open-Meteo), day-of-week, weekend flag
- **Data:** 90-day synthetic hourly demand history
- **Metrics:** MAPE, RMSE

### Module 3: Agentic Inventory Orchestration
- **Pattern:** ReAct (Observe → Think → Act → Reflect)
- **Logic:** Rule-based (no external LLM API needed)
- **Output:** Structured decision log with reasoning
- **Metrics:** SLA fulfillment rate

---

## 🌐 API Reference

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/health` | GET | System health check |
| `/recommend` | POST | Text-based recommendations |
| `/recommend/image` | POST | Image/multimodal recommendations |
| `/forecast/{sku}/{pincode}` | GET | Demand forecast |
| `/orchestrate` | POST | Run inventory rebalancing |
| `/inventory/summary` | GET | Warehouse inventory summary |
| `/skus` | GET | List available SKUs |

---

## 📁 Folder Structure

```
zintoo/
├── README.md               # This file
├── requirements.txt        # Dependencies
├── config.py               # Central configuration
├── setup_kaggle.py         # Kaggle setup + download
├── data/
│   ├── preprocess.py       # CSV cleaning, catalog build
│   └── generate_synthetic.py  # Warehouse + demand data
├── models/
│   ├── clip_embeddings.py  # FashionCLIP + FAISS
│   ├── recommendation.py   # Recommendation engine
│   └── demand_forecast.py  # Prophet forecasting
├── agents/
│   ├── tools.py            # Inventory tools
│   └── inventory_agent.py  # ReAct orchestration agent
├── api/
│   ├── main.py             # FastAPI backend
│   └── schemas.py          # Pydantic models
├── dashboard/
│   └── app.py              # Streamlit dashboard
├── evaluation/
│   └── metrics.py          # All evaluation metrics
├── notebooks/
│   └── Zintoo_Complete.ipynb  # All-in-one Colab notebook
└── outputs/
    ├── embeddings/         # FAISS index + product map
    ├── forecasts/          # Forecast CSVs
    └── logs/               # Agent decision logs
```

---

## 🔧 Troubleshooting

### Common Errors & Fixes

| Error | Fix |
|-------|-----|
| `kaggle.json not found` | Place at `~/.kaggle/kaggle.json` or upload in Colab |
| `FAISS index not found` | Run `python -m models.clip_embeddings` first |
| `demand_history.csv not found` | Run `python -m data.generate_synthetic` |
| `CUDA out of memory` | Reduce `BATCH_SIZE` in config.py (try 16 or 32) |
| `Prophet import error` | `pip install prophet` (requires pystan) |
| `Model download slow` | First run downloads ~600MB model; subsequent runs use cache |
| `No module named 'config'` | Make sure you're running from the `zintoo/` directory |
| `styles.csv parse error` | The CSV has some malformed rows; `on_bad_lines="skip"` handles this |

---

## 📄 License

Built for PS6 hackathon. Dataset: MIT License (Kaggle).
