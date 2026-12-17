# Darb — Multi-Agent Policy Assistant

A bilingual (Arabic / English), read-only customer-support assistant for **Darb**, a fictional public-transport service. Three AI agents work together to answer questions about fares, delays, cancellations and refunds. Every answer is grounded in retrieved policy documents and cites its sources.

> ⚠️ All policies and trip records are **fictional training material**, not official SDAIA or transit guidance. The assistant never executes refunds or creates tickets.

---

## 1. Project Overview

Customers often ask questions such as *"How much is a bus ticket?"* or *"My metro was 40 minutes late. Can I get a refund?"* A single LLM call can invent wrong numbers or policies. This project shows how a **multi-agent pipeline** reduces that risk:

- A **Research Agent** decides which tools to call and gathers evidence.
- An **Answer Agent** writes a draft that uses only that evidence, with citations.
- A **Review Agent** checks the draft against the evidence and corrects it or abstains.

The system supports questions in Arabic and English, replies in the user's language, asks for clarification when trip details are missing, and abstains when the answer isn't in the policies.

This project was built as an exercise for the **Advanced Agentic AI Systems Engineering** course (AE-203) at SDAIA Academy.

---

## 2. Project Structure

```text
darb-multi-agent-assistant/
├── darb_multi_agent.ipynb   # Main notebook: data, tools, agents, manager, evaluation
├── darb_evaluation.csv      # Evaluation results (generated when the evaluation runs)
└── README.md                # This file
```

Notebook sections:

| # | Section | Purpose |
|---|---------|---------|
| 1 | Install dependencies | Installs LangChain, Groq, Chroma and sentence-transformers |
| 2 | Download the dataset | Clones the AE-203 repo and loads only active policies (with an offline fallback) |
| 3 | LLM & vector database | Connects to Groq and builds a Chroma index with multilingual embeddings |
| 4 | Tools | `search_policies` and `get_trip_status` (read-only) |
| 5 | Research Agent | Model-driven tool-calling loop |
| 6 | Answer Agent | Grounded draft generation with citations |
| 7 | Review Agent | Verification and citation validation |
| 8 | Policy Manager | Orchestrates the three agents |
| 9 | Try the assistant | Ask your own questions and inspect the trace |
| 10 | Evaluation | Runs the test questions and saves the results to CSV |

---

## 3. Architecture Diagram

```mermaid
flowchart TD
    U([User question<br/>Arabic or English]) --> M[Policy Manager<br/>Python orchestration]
    M --> R[Research Agent<br/>LLM + tool loop]
    R <-->|tool calls| T1[(search_policies<br/>Chroma vector store)]
    R <-->|tool calls| T2[(get_trip_status<br/>synthetic trip records)]
    R -->|evidence + source IDs| A[Answer Agent<br/>grounded draft]
    A -->|draft + evidence| V[Review Agent<br/>verify & correct]
    V --> C{Python citation check}
    C -->|valid citations| F([Final answer + citations])
    C -->|missing or unknown IDs| X([Abstain])
    V -->|NEED_CLARIFICATION| Q([Ask for route code & date])
```

**Key design choices**
- **Read-only:** no tool can write, refund or create tickets.
- **Separation of roles:** each agent has its own system prompt and responsibility.
- **Evidence-only answers:** only real tool outputs count as evidence, and the Answer and Review agents cannot use outside knowledge.
- **Defence in depth:** an LLM reviewer plus a deterministic Python citation check.

---

## 4. Workflow

```mermaid
sequenceDiagram
    participant User
    participant Manager
    participant Research as Research Agent
    participant Tools
    participant Answer as Answer Agent
    participant Review as Review Agent

    User->>Manager: Question
    Manager->>Research: Question
    loop up to 3 rounds
        Research->>Tools: search_policies / get_trip_status
        Tools-->>Research: Sources with IDs
    end
    Research-->>Manager: Evidence + tool trace
    Manager->>Answer: Question + evidence
    Answer-->>Manager: Draft with [citations]
    Manager->>Review: Question + evidence + draft
    Review-->>Manager: Revised answer
    Manager->>Manager: Validate citation IDs
    Manager-->>User: Final answer / clarification / abstention
```

**Step by step**
1. The **Policy Manager** receives the question and starts a fresh run, so nothing leaks between questions.
2. The **Research Agent** chooses tools. It may rephrase the query or search more than once, for up to 3 rounds. If it collects no evidence, a fallback search runs and is logged separately.
3. The **Answer Agent** writes a draft from the evidence only and cites source IDs such as `[P02]`. It outputs `NOT_IN_CORPUS` or `NEED_CLARIFICATION` when appropriate.
4. The **Review Agent** compares the draft with the evidence, fixes wrong or unsupported claims, and returns the final answer.
5. **Python** checks that every cited ID exists in the evidence. If any is missing or unknown, the system abstains.

---

## 5. Agents and Their Roles

| Agent | Role | Inputs | Output | Tools |
|-------|------|--------|--------|-------|
| **Research Agent** | Gathers evidence and picks the right tool for the question | User question | Evidence list + tool trace | `search_policies`, `get_trip_status` |
| **Answer Agent** | Customer-support writer that drafts a grounded answer in the user's language with citations | Question + evidence | Draft answer, `NOT_IN_CORPUS` or `NEED_CLARIFICATION` | None |
| **Review Agent** | Fact-checker that verifies every claim and citation and corrects or abstains | Question + evidence + draft | Final answer | None |
| **Policy Manager** | Plain Python orchestrator that runs the agents in order and returns the result | Question | Final result, trace, latency | — |

---

## 6. Technologies & AI Tools Used

| Category | Technology |
|----------|------------|
| Language | Python 3 |
| Environment | Google Colab |
| LLM | Groq · `openai/gpt-oss-120b` |
| Agent framework | LangChain (`langchain-core`, `langchain-groq`) with tool calling |
| Vector database | Chroma (`langchain-chroma`) |
| Embeddings | `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` (Hugging Face) |
| Data handling | pandas |
| Dataset | [SDAIA Academy AE-203 repository](https://github.com/SDAIAAcademy/ae-203) (active fare and refund policies + synthetic trip service) |

---

## 7. Installation and Setup

### Prerequisites
- A Google account (to use Google Colab)
- A free **Groq API key** from [console.groq.com](https://console.groq.com) → *API Keys* → *Create API Key*

### Setup
1. Open `darb_multi_agent.ipynb` in **Google Colab** (*File → Upload notebook*, or open it from GitHub).
2. Click the 🔑 **Secrets** icon in the left sidebar.
3. Add a secret named exactly **`GROQ_API_KEY`**, paste your key, and turn on **Notebook access**.

No other uploads are needed. The notebook installs its packages and downloads the dataset automatically.

> 🔒 Never paste your API key into a code cell or commit it to GitHub.

---

## 8. How to Run the Project

1. In Colab, choose **Runtime → Run all**. The first run takes a few minutes to install packages and download the embedding model.
2. Check the output of sections 2 and 4 to confirm the data source (GitHub or fallback) and the available tools.
3. In **Section 9**, change the question and run the cell:
   ```python
   question = "كم سعر تذكرة الباص؟"
   result = ask(question)
   ```
   The output shows the tool calls, the draft, the review status, the citations, the latency and the final answer.
4. To run the evaluation, set `RUN_EVALUATION = True` in **Section 10**. Results are shown in a table and saved to `darb_evaluation.csv`.

### Example questions
| Question | Expected behaviour |
|----------|-------------------|
| How much is a single bus ticket? | Answered with a citation |
| When does a metro delay qualify for a refund? | Answered with a citation |
| Does Darb reimburse taxi costs after cancellation? | Answered with a citation |
| Does Darb offer free international flights? | Abstains |
| كم المدة لتقديم طلب استرداد بسبب التأخير؟ | Answered in Arabic with a citation |
| هل يُسمح بإدخال الدراجة الهوائية في المترو؟ | Abstains (not covered by the policies) |

---

## 9. Future Improvements

- **Controlled ticket creation:** a write tool that the model can only *propose*, with rule-based eligibility checks, explicit user confirmation, human approval and duplicate prevention.
- **Semantic fact-checking:** verify that each cited source actually supports its claim, not just that the ID exists.
- **Conversation memory:** support follow-up questions within a session.
- **Better retrieval:** hybrid search (keyword + semantic) and re-ranking for more accurate Arabic results.
- **Broader evaluation:** a larger labelled test set with automatic accuracy scoring.
- **User interface:** a simple web chat (e.g. Gradio or Streamlit) instead of notebook cells.
- **Monitoring:** log latency, token usage and abstention rates over time.

---

## 10. SDAIA Academy GitHub Repository

Course dataset and materials: **https://github.com/SDAIAAcademy/ae-203**

---

### Limitations
The policies are simulated, and the reviewer is an LLM, not a formal fact-checker. The citation check confirms which source is cited, not whether the answer is correct. Running the notebook requires your own Groq key and internet access.
