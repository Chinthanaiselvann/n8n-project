# n8n-project
Research Agent
# Research Analyzer Agent (n8n Workflow)

## 📌 Overview

This project is an AI-powered **Research Paper Analyzer** built using **n8n** and multi-agent architecture.

It processes a research paper (PDF) and automatically generates a structured **research brief** including:

* Problem statement
* Methodology
* Experiments
* Findings
* Executive summary
* Insights
* References
* Metadata

---

## ⚙️ Architecture

### Workflow Overview

1. **Webhook Trigger** → Accepts PDF input
2. **PDF Extractor** → Extracts raw text
3. **Paper Analyzer Agent** → Extracts structured fields
4. **Review Agent** → Scores quality and provides feedback
5. **Retry Logic** → Re-runs if score < 7
6. Parallel Agents:

   * Summary Agent
   * Citations Agent
   * Insights Agent
   * Metadata Agent
7. **Merge Node** → Combines outputs
8. **Boss Agent** → Generates final research brief
9. **Response Node** → Returns output

---

## 📊 Architecture Diagram (Flowchart)

```
        [Webhook]
            ↓
    [Extract PDF Text]
            ↓
   [Paper Analyzer Agent]
            ↓
      [Review Agent]
            ↓
   ┌────────┴─────────┐
   │ Score >= 7 ?     │
   └───────┬──────────┘
           │Yes
           ↓
   ┌──────────────────────────────┐
   │ Parallel Execution           │
   │ ─ Summary Agent             │
   │ ─ Citations Agent           │
   │ ─ Insights Agent            │
   │ ─ Metadata Agent            │
   └──────────┬──────────────────┘
              ↓
         [Merge Node]
              ↓
         [Boss Agent]
              ↓
        [Final Response]

           │No
           ↓
      [Retry Logic]
           ↓
   (Re-run Analyzer)
```

---

## 🛠️ Setup Instructions

### Prerequisites

* Node.js (v18+)
* n8n installed globally:

```
npm install -g n8n
```

* Google Gemini API Key

---

### Installation

1. Clone repository:

```
git clone https://github.com/your-username/research-analyzer-n8n.git
cd research-analyzer-n8n
```

2. Start n8n:

```
n8n start
```

3. Import workflow JSON:

* Open n8n UI
* Click **Import Workflow**
* Paste the provided JSON

4. Configure credentials:

* Add **Google Gemini API** credentials
* Assign to all AI nodes

---

## 🚀 Usage Guide

### API Endpoint

```
POST /webhook/research-analyzer
```

### Request

* Content-Type: multipart/form-data
* Upload a research paper PDF

### Example (cURL)

```
curl -X POST http://localhost:5678/webhook/research-analyzer \
  -F "file=@sample-paper.pdf"
```

---

## 📥 Sample Input

**File:** `sample-paper.pdf`

Example paper topic:

> "Attention Is All You Need" (Transformer architecture)

---

## 📤 Sample Output (Research Brief)

Title: Attention Is All You Need

Authors & Year: Vaswani et al., 2017

Problem Statement:
The paper addresses limitations of recurrent and convolutional models in sequence transduction tasks, particularly inefficiency and difficulty in capturing long-range dependencies.

Methodology:
Introduces the Transformer architecture based entirely on self-attention mechanisms, removing recurrence and convolution. It uses multi-head attention and positional encoding.

Key Findings:
The Transformer achieves state-of-the-art performance on machine translation tasks while being more parallelizable and efficient.

Executive Summary:
This paper proposes the Transformer, a novel architecture for sequence modeling that eliminates recurrence and convolution in favor of attention mechanisms. By leveraging self-attention, the model captures global dependencies efficiently and enables parallel computation. Experiments on translation tasks demonstrate superior performance and reduced training time compared to existing models.

Key Insights:

* Attention mechanisms can replace recurrence entirely
* Parallelization significantly improves training efficiency
* Model scales effectively with data and compute

References:

* Vaswani et al., 2017

---

## 🧠 Agent Design

### 1. Paper Analyzer Agent

Extracts:

* problem
* methodology
* experiments
* findings

### 2. Review Agent

* Scores output (1–10)
* Provides feedback
* Enables retry loop

### 3. Specialized Agents

* Summary Agent → 150–200 word summary
* Citations Agent → extracts references
* Insights Agent → generates actionable insights
* Metadata Agent → extracts title, authors, year

### 4. Boss Agent

* Combines all outputs
* Generates final structured research brief

---

## 🔁 Retry Logic

* If score < 7:

  * Feedback is passed back
  * Analyzer improves output
  * Retry up to 2 times

---

## 📁 Project Structure

```
research-analyzer-n8n/
│
├── workflow.json
├── README.md
├── sample/
│   ├── sample-paper.pdf
│   └── sample-output.txt
└── assets/
    └── architecture-diagram.png
```

---

## ✅ Features

* Multi-agent architecture
* Quality control with scoring
* Automated retries
* Modular design
* Production-ready webhook API

---

## 🔮 Future Improvements

* Add vector database (RAG)
* Support multiple file formats
* UI dashboard for reports
* Batch processing

---

## 📜 License

MIT License



