# ae-203-darb-assistant
Bilingual (Arabic/English) Darb Transit AI assistant for fares, RAG policies, trip status, Python-verified refund eligibility, and confirmation-gated tickets (AE-203 capstone).
# Darb Fares and Refunds Assistant (AE-203)

## Project Overview
A bilingual (Arabic/English) customer service assistant for Darb Transit that answers rider questions about fares, fare caps, concessions, delays, cancellations, penalties, and travel cards. It checks trip status, calculates preliminary refund eligibility deterministically in Python, and prepares complaint tickets behind explicit user confirmation.

## Workflow
Rider Question → Safety Check (`mask_pii` & `instruction_like`) → Policy RAG (`ChromaDB` + `intfloat/multilingual-e5-small`) **or** Structured Extraction (`Pydantic` / `Complaint`) → Official Darb Tools (`TripStatus`, `Tickets`) → Python Refund Eligibility (`check_refund_eligibility`) → Grounded Response with Policy Citations (and explicit confirmation before creating a ticket).

## Technologies
- **Python** & **Google Colab**
- **Groq API** (`openai/gpt-oss-20b` via `langchain-groq`)
- **LangChain** (Agents, Tool Calling, Prompts, Structured Outputs)
- **ChromaDB** & **Hugging Face Embeddings** (`intfloat/multilingual-e5-small`)
- **Pydantic** & **Pandas**
- **Gradio** (Interactive chat interface)

## Repository Files
- `darb_assistant.ipynb` — Main Colab notebook (Sections 1–9)
- `darb.py` — Official educational Darb services, policies, PII masking, and injection checks
- `golden_dataset.csv` — 10-case golden evaluation dataset (policy, abstention, blocked, clarification, trip status, refund)
- `refund_results.csv` — 15 manually labelled refund rule test cases (P03/P04)
- `evaluation_k2.csv` & `evaluation_k4.csv` — Detailed evaluation outputs for retrieval depths `k=2` and `k=4`
- `evaluation_comparison.csv` — Side-by-side summary comparing `k=2` vs `k=4`
- `runs.jsonl` — Run metadata and summary metrics log

## Setup & Run Instructions
1. Open `darb_assistant.ipynb` in Google Colab.
2. Add your Groq API key in Colab **Secrets** under the name `NewGROQ`.
3. Run all cells sequentially from **Section 1** to **Section 9**:
   - Writes `darb.py` and initializes ChromaDB with active policies (P01–P05, P12, P13; superseded **P31** excluded).
   - Runs structured extraction, tool calling, deterministic refund rules, and the conversational agent (`chat()`).
   - Executes the golden dataset evaluation and exports all CSV and JSONL files.
   - Launches the Gradio chat interface (`share=True`).

## Evaluation Results
- **Python Refund Rules (`refund_results.csv`, 15 cases):** Deterministic check of P03/P04 rules (see `refund_results.csv` for per-case pass/fail outcomes and exact rule accuracy).
- **Agent Evaluation (`evaluation_comparison.csv`, `k=2` vs `k=4`):** Evaluated using LLM-as-a-Judge (`EvaluationScore`) alongside Python citation verification (confirming required section IDs are present and superseded `P31` is never cited). See `evaluation_k2.csv`, `evaluation_k4.csv`, and `evaluation_comparison.csv` for full scores.
- **Estimated Cost per 1,000 Requests:** Executed on Groq's free educational tier (`openai/gpt-oss-20b`), resulting in $0.00 cost under free-tier limits.

## Safety & Guardrails
- **PII Masking:** `darb.mask_pii()` redacts phone numbers, national IDs, emails, and card numbers before processing.
- **Prompt Injection Defense:** `darb.instruction_like()` blocks override instructions.
- **Separation of Concerns:** The LLM extracts fields only; Python strictly computes refund eligibility (`check_refund_eligibility`).
- **Safe Side Effects:** Complaint tickets are never created automatically—explicit confirmation is required (`confirm_ticket=True` or the Gradio confirmation button).
- **Secrets Hygiene:** API keys are loaded via Colab Secrets and are never committed to GitHub.

## Limitations & Future Improvements
- Uses synthetic in-memory data (`darb.py`) and route-day totals rather than live transit feeds or individual trip timestamps.
- Each `chat()` call is stateless (no multi-turn conversation memory).
- Future improvements: persistent database storage for tickets, multi-turn conversation memory, expanded bilingual golden dataset, and automated offline tests.

## Acknowledgment
This project was developed as part of the Developing Generative AI Solutions (AE-203) training program at SDAIA Academy.
