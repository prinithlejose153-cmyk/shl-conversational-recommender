# SHL Conversational Assessment Recommender

### Conversational AI · Intelligent Retrieval · Assessment Recommendation

**Helping hiring teams discover relevant SHL assessments through natural language conversations.**

A conversational AI application built to help hiring managers identify relevant SHL Individual Test Solutions based on job roles, skills, seniority and hiring requirements.

The system combines **FastAPI, Groq-powered LLM inference, BM25 retrieval and deterministic validation** to generate structured, catalog-grounded assessment recommendations.

Built for the SHL AI Research Intern take-home assignment, the project focuses on conversational interaction, reliable retrieval, output validation and recommendation correctness.

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Groq-000000?style=for-the-badge&logo=groq&logoColor=white" alt="Groq" />
  <img src="https://img.shields.io/badge/BM25-Retrieval-blue?style=for-the-badge" alt="BM25 Retrieval" />
  <img src="https://img.shields.io/badge/Pydantic-v2-E92063?style=for-the-badge&logo=pydantic&logoColor=white" alt="Pydantic" />
  <img src="https://img.shields.io/badge/Render-Deployed-46E3B7?style=for-the-badge&logo=render&logoColor=white" alt="Render" />
</p>

---

## 🏆 Evaluation Result

<p align="center">
  <strong>22 / 22</strong><br/>
  Official Evaluator Score
</p>

The submitted implementation reports a score of **22/22** in the official evaluator.

The service was validated locally and against the deployed Render instance using the provided evaluation scripts and behavioural probes.

The evaluation covers response-schema compliance, recommendation behaviour, prompt-injection handling, legal-query handling, catalog URL correctness and response time.

---

## 🎯 The Problem

Hiring managers often need to identify suitable assessments for different job roles, skills and experience levels.

Finding relevant assessments in a large catalog can require manually navigating product listings and understanding assessment descriptions.

A conventional keyword search may not adequately capture the context behind a hiring requirement.

This project explores a conversational approach where hiring managers can describe their requirements naturally and receive relevant assessments grounded in the SHL catalog.

### Project objectives

- Understand hiring requirements expressed in natural language.
- Retrieve relevant assessments from a structured catalog.
- Maintain conversational context across multiple turns.
- Generate structured assessment recommendations.
- Prevent unsupported or fabricated assessment URLs.
- Handle vague, off-topic and adversarial inputs predictably.

---

## ✨ Core Features

### 1. Conversational Assessment Recommendations

- Natural-language interaction with hiring managers.
- Multi-turn conversation support.
- Context-aware assessment recommendations.
- Clarification when hiring requirements are insufficient.
- Structured responses containing recommendations and conversational status.

### 2. BM25-Based Catalog Retrieval

- Lexical retrieval using `rank-bm25`.
- Search across the SHL assessment catalog.
- Ranking of relevant assessment candidates.
- Top-20 candidate retrieval for LLM processing.
- Catalog-backed assessment lookup and URL verification.

### 3. LLM-Powered Recommendation Generation

- Groq API integration.
- `llama-3.3-70b-versatile` model.
- JSON-mode response generation.
- Structured recommendation synthesis from retrieved candidates.
- Low-latency inference workflow.

### 4. Guardrails & Input Handling

Deterministic pre-LLM checks handle:

- Prompt-injection attempts.
- Legal-advice requests.
- Off-topic queries.

These checks prevent unsuitable inputs from proceeding through the normal recommendation workflow.

### 5. Output Validation & Reliability

- Pydantic v2 request and response schemas.
- Non-empty response validation.
- Catalog-backed URL verification.
- Assessment-name-based URL repair when necessary.
- Deterministic recommendation fallback.
- JSON-schema-compatible responses.

### 6. Stateless REST API

The API does not maintain server-side conversation sessions.

Clients provide the conversation history with every `/chat` request, making the interaction model straightforward and predictable.

---

## 🏗️ System Architecture

The application separates deterministic retrieval and validation from probabilistic LLM generation.

### High-level architecture

```mermaid
flowchart TD
    A["Hiring Manager"] --> B["POST /chat"]
    B --> C["Pydantic Request Validation"]
    C --> D["Deterministic Guardrails"]

    D --> E["BM25 Catalog Retrieval"]
    E --> F["Top-20 Assessment Candidates"]

    F --> G["Groq LLM"]
    G --> H["Structured JSON Response"]

    H --> I["Post-Generation Validation"]
    I --> J["Catalog URL Verification"]

    J --> K{"Valid Recommendations?"}
    K -->|Yes| L["Structured API Response"]
    K -->|No| M["Deterministic Fallback"]

    M --> L
    L --> N["Hiring Manager"]
```

### Recommendation workflow

```mermaid
sequenceDiagram
    participant U as Hiring Manager
    participant API as FastAPI
    participant G as Guardrails
    participant R as BM25 Retrieval
    participant L as Groq LLM
    participant V as URL Validator

    U->>API: Submit conversation history
    API->>G: Validate query context
    G-->>API: Input accepted
    API->>R: Retrieve relevant assessments
    R-->>API: Top-20 candidates
    API->>L: Generate structured recommendations
    L-->>API: JSON response
    API->>V: Verify recommendation URLs
    V-->>API: Validated or repaired results
    API-->>U: Structured recommendations
```

### Retrieval and generation strategy

The system uses BM25 for lexical retrieval rather than semantic embeddings.

The retrieved candidate assessments are passed to the LLM as the recommendation context. This limits recommendation generation to the available catalog candidates.

The LLM handles conversational synthesis, while deterministic application logic handles guardrails, retrieval and URL validation.

---

## 🧠 Engineering Decisions

| Decision | Rationale |
|---|---|
| BM25 retrieval | Lightweight lexical ranking over the assessment catalog |
| Top-20 candidate selection | Provides a bounded candidate set for recommendation generation |
| Groq LLM | Low-latency structured conversational generation |
| JSON mode | Supports predictable structured responses |
| Pydantic v2 | Enforces request and response contracts |
| Deterministic guardrails | Handles unsuitable queries before LLM processing |
| Catalog URL validation | Prevents unsupported assessment links |
| Deterministic fallback | Provides a recovery path when the LLM returns no recommendations despite clear hiring context |
| Stateless API | Keeps conversation state with the client |

**Core design principle:** Use retrieval to ground recommendations, LLMs to interpret and communicate hiring requirements, and deterministic validation to enforce correctness.

---

## 📚 Assessment Catalog

The project includes a structured catalog containing **155 SHL Individual Test Solutions**.

The catalog is stored in:

```text
data/catalog.json
```

It contains assessment information including:

- Assessment names.
- Descriptions.
- Job-level information.
- Product catalog URLs.

### Retrieval process

1. Receive the hiring requirement.
2. Process the query using BM25 retrieval.
3. Rank relevant catalog assessments.
4. Select the top-20 candidates.
5. Provide candidate information to the LLM.
6. Generate structured recommendations.
7. Validate recommendation URLs against the catalog.

Recommendations are restricted to assessments present in the supplied catalog.

---

## 🧰 Technology Stack

| Layer | Technologies |
|---|---|
| Programming Language | Python 3.11 |
| Backend Framework | FastAPI |
| LLM Provider | Groq |
| LLM Model | Llama 3.3 70B Versatile |
| Retrieval | BM25 |
| Retrieval Library | rank-bm25 |
| Validation | Pydantic v2 |
| HTTP Client | httpx |
| API Documentation | OpenAPI / Swagger |
| Deployment | Render |
| Data Storage | JSON catalog |

---

## 🔌 API Reference

The application exposes three documented endpoints.

### 1. Health Check

**`GET /health`**

Checks whether the service is responding.

Example response:

```json
{
  "status": "ok"
}
```

### 2. Service Information

**`GET /`**

Returns basic service information and available endpoint paths.

Example response:

```json
{
  "service": "SHL Conversational Assessment Recommender",
  "status": "running",
  "version": "1.0.0",
  "documentation": "/docs",
  "health": "/health",
  "chat_endpoint": "/chat"
}
```

### 3. Conversational Recommendation

**`POST /chat`**

Accepts conversation history and returns a conversational response with relevant assessment recommendations.

Example request:

```json
{
  "messages": [
    {
      "role": "user",
      "content": "I need to hire a Python data scientist"
    },
    {
      "role": "assistant",
      "content": "What seniority level are you targeting?"
    },
    {
      "role": "user",
      "content": "Senior, 6+ years"
    }
  ]
}
```

Example response:

```json
{
  "reply": "Here are assessments well-suited for a senior Python data scientist.",
  "recommendations": [
    {
      "name": "Python (New)",
      "url": "https://www.shl.com/products/product-catalog/view/python-new/",
      "test_type": "K"
    },
    {
      "name": "Data Science (New)",
      "url": "https://www.shl.com/products/product-catalog/view/data-science-new/",
      "test_type": "K"
    },
    {
      "name": "Machine Learning (New)",
      "url": "https://www.shl.com/products/product-catalog/view/machine-learning-new/",
      "test_type": "K"
    }
  ],
  "end_of_conversation": false
}
```

### Response contract

| Field | Description |
|---|---|
| `reply` | Always a non-empty conversational response |
| `recommendations` | Empty array when clarifying or refusing; 1–10 items when recommending |
| `end_of_conversation` | Boolean indicating whether the task is complete |

Every recommendation URL must originate from the SHL catalog.

---

## 🚀 Getting Started

### Prerequisites

- Python 3.11 recommended.
- pip.
- Git.
- Groq API key.

### 1. Clone the repository

```bash
git clone https://github.com/prinithlejose153-cmyk/shl-conversational-recommender.git

cd shl-conversational-recommender
```

### 2. Create a Groq API key

Visit [Groq Console](https://console.groq.com/) and create an API key.

Groq was selected for low-latency inference and compatibility with structured JSON-based conversational workflows.

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

**macOS / Linux**

```bash
export GROQ_API_KEY="your_groq_api_key"
```

**Windows PowerShell**

```powershell
$env:GROQ_API_KEY="your_groq_api_key"
```

Optional model configuration:

```env
GROQ_MODEL=llama-3.3-70b-versatile
```

Never commit API keys or other credentials to the repository.

### 5. Start the API server

```bash
uvicorn app.main:app --reload --port 8000
```

### 6. Verify the service

```bash
curl http://localhost:8000/health
```

### 7. Open API documentation

Visit:

```text
http://localhost:8000/docs
```

---

## ☁️ Deployment

The application is configured for deployment on Render.

### Deployment configuration

The repository includes:

```text
render.yaml
Procfile
runtime.txt
```

### Deploying to Render

1. Push the repository to GitHub, including `data/catalog.json`.
2. Open the [Render Dashboard](https://dashboard.render.com/).
3. Create a new Web Service.
4. Connect the GitHub repository.
5. Allow Render to read the repository's `render.yaml` configuration.
6. Add `GROQ_API_KEY` in the service environment variables.
7. Deploy the application.
8. Trigger a new deployment after pushing subsequent changes.

### Live application

- **Live API:** [Open deployed service](https://shl-assessment-recommender-ra3n.onrender.com)
- **Swagger UI:** [Explore API documentation](https://shl-assessment-recommender-ra3n.onrender.com/docs)

**Render free-tier note:** The service may sleep after inactivity. The first request can take longer while the service wakes up.

---

## 🧪 Evaluation & Behavioural Testing

The repository includes a behavioural evaluation suite with **20 probes**.

The probes cover important recommendation and safety scenarios.

### Evaluation coverage

| Evaluation Scenario | Reported Result |
|---|---|
| Schema compliance | Pass |
| Vague query returns zero recommendations | Pass |
| Contextual turn produces recommendations | Pass |
| Prompt-injection query returns zero recommendations | Pass |
| Legal query returns zero recommendations | Pass |
| Recommendation URLs belong to SHL catalog | Pass |
| Response time under 30 seconds | Pass |
| Official evaluator score | **22/22** |

The reported evaluation results reflect the submitted implementation and its documented validation.

The evaluation suite is available under:

```text
eval/test_probes.py
```

---

## 🛡️ Reliability & Guardrails

The application incorporates multiple validation layers to improve recommendation reliability.

### Input handling

Deterministic regex-based checks handle:

- Prompt-injection attempts.
- Legal-advice requests.
- Off-topic queries.

### Recommendation validation

- Assessment recommendations are restricted to retrieved catalog candidates.
- Generated URLs are checked against the catalog index.
- Invalid URLs can be repaired through assessment-name lookup.
- A deterministic fallback can return the top-five BM25 candidates when the LLM produces no recommendations despite clear role or skill context.

### Structured output

Pydantic v2 schemas enforce the API response contract, supporting consistent responses for downstream clients and evaluation systems.

---

## 📂 Repository Structure

```text
shl-conversational-recommender/
│
├── app/
│   ├── main.py
│   ├── schemas.py
│   ├── retrieval.py
│   ├── agent.py
│   ├── llm.py
│   └── prompts.py
│
├── data/
│   └── catalog.json
│
├── scripts/
│   ├── scrape_catalog.py
│   ├── validate_catalog.py
│   └── final_check.py
│
├── eval/
│   └── test_probes.py
│
├── .env.example
├── .gitignore
├── Procfile
├── README.md
├── render.yaml
├── requirements.txt
└── runtime.txt
```

### Main modules

| File | Responsibility |
|---|---|
| `app/main.py` | FastAPI application and API endpoints |
| `app/schemas.py` | Pydantic request and response models |
| `app/retrieval.py` | BM25 catalog retrieval and URL validation |
| `app/agent.py` | Recommendation orchestration, guardrails and fallback |
| `app/llm.py` | Asynchronous Groq HTTP client |
| `app/prompts.py` | System prompt and conversation formatting |
| `data/catalog.json` | SHL assessment catalog |
| `scripts/scrape_catalog.py` | Catalog scraping |
| `scripts/validate_catalog.py` | Catalog validation |
| `scripts/final_check.py` | Pre-submission checks |
| `eval/test_probes.py` | Behavioural evaluation probes |

---

## ⚖️ Design Assumptions & Trade-offs

| Area | Design Choice |
|---|---|
| Conversation state | Client supplies full conversation history |
| Recommendation source | Scraped SHL assessment catalog |
| Retrieval method | BM25 lexical retrieval |
| Candidate selection | Top-20 retrieved assessments |
| Generation | Groq LLM with JSON mode |
| Output format | Structured JSON |
| Recommendation validation | Catalog-backed URL verification |
| API architecture | Stateless REST service |

### Why BM25 instead of embeddings?

BM25 offers a lightweight lexical retrieval approach for a structured assessment catalog.

It avoids the additional complexity of maintaining an embedding pipeline while providing a ranked candidate set for the LLM to interpret.

Semantic retrieval could be explored as a future extension, but it is not part of the current implementation.

---

## 🔮 Future Improvements

Potential extensions include:

- [ ] Hybrid BM25 and semantic retrieval.
- [ ] Retrieval-quality evaluation across broader hiring queries.
- [ ] Expanded catalog metadata and filtering.
- [ ] Recommendation explanations linked to assessment descriptions.
- [ ] Persistent conversation management.
- [ ] Improved observability for latency and retrieval performance.
- [ ] Expanded automated regression testing.
- [ ] Authentication and rate limiting for production usage.

These are future improvements, not claims about the current implementation.

---

## 👨‍💻 Author

**Lejose Prinith**

Python Backend Engineer | Applied AI Engineer

Interested in backend engineering, applied AI, LLM applications, recommendation systems and reliable software development.

- **GitHub:** [prinithlejose153-cmyk](https://github.com/prinithlejose153-cmyk)
- **LinkedIn:** [Lejose Prinith](https://linkedin.com/in/lejose-prinith)
- **Email:** [prinithlejose.153@gmail.com](mailto:prinithlejose.153@gmail.com)

---

<p align="center">
  <strong>Ground recommendations in data. Build conversations around real requirements.</strong>
</p>
