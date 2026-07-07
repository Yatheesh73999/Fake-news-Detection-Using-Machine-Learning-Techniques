# Veritas AI: Complete System Architecture & Data Flow

## System Architecture Diagram
![Veritas AI Modern Architecture](file:///c:/Users/Yatheesh/OneDrive/Desktop/new%20fake_news_project/veritasai_modern_architecture.png)

---

This document provides a highly detailed, step-by-step explanation of exactly how your Fake News Detection project functions. It tracks the life of a single "claim" from the moment the user types it into the browser, through the entire backend AI pipeline, and back to the user interface.

---

## Stage 1: The User Interface (Frontend)

### Step 1: User Input & Request Initiation
*   **Technology:** HTML5, CSS3, Vanilla JavaScript.
*   **Where it happens:** `index.html`
*   **What happens:** The user types a claim (e.g., "The earth is flat") into the main search bar and clicks the "Verify" button. 
*   **The Minor Details:** 
    *   JavaScript attaches an `EventListener` to the form submission. 
    *   When triggered, it prevents the default page reload, grabs the text from the input field, and immediately displays a loading animation (the glowing pipeline visual) so the user knows the system is working.
    *   It uses the native JavaScript `fetch()` API to make an HTTP `POST` request to your backend. The claim is packaged as a JSON payload (`{"claim": "The earth is flat"}`).

---

## Stage 2: The API Layer (Backend Entry)

### Step 2: Receiving the Request
*   **Technology:** Python, Flask (Web Framework).
*   **Where it happens:** `api.py`
*   **What happens:** The Flask server, listening on port 5000 (`http://127.0.0.1:5000/verify`), receives the `POST` request.
*   **The Minor Details:** 
    *   Flask checks if the JSON payload contains the "claim" key. If missing, it returns a 400 Error.
    *   It handles CORS (Cross-Origin Resource Sharing) headers to ensure the browser doesn't block the connection between the UI and the backend.
    *   It imports and calls `run_pipeline(claim, config)` from `pipeline.py`, officially starting the "brain" of your application.

---

## Stage 3: The Information Retrieval Pipeline

### Step 3: Fetching Relevant News
*   **Technology:** `requests` library, NewsAPI, `newspaper3k` library.
*   **Where it happens:** `news_fetcher.py`
*   **What happens:** The system searches the internet for recent news articles related to the user's claim.
*   **The Minor Details:**
    *   It sends a `GET` request to `https://newsapi.org/v2/everything` with the claim as the search query (`q`), asking for English results (`language="en"`), and limits it to the top 5 results (`pageSize=5`).
    *   For every article URL returned by NewsAPI, the `newspaper3k` library takes over. It visits the actual URL, downloads the HTML, and intelligently scrapes *only the main body text* of the article, ignoring ads, headers, and navigation bars.
    *   The text is passed through `clean_text()` (from `utils/text_cleaning.py`) to remove weird formatting.

### Step 4: Source Filtering & Credibility Check
*   **Technology:** Python standard libraries (`urllib.parse`), Sets/Dictionaries.
*   **Where it happens:** `source_filter.py`
*   **What happens:** Before analyzing the text, the system checks if the source is trustworthy and if the article is actually relevant to the claim.
*   **The Minor Details:**
    *   **Domain Parsing:** It uses `urlparse` to extract the base domain (e.g., extracting "bbc.com" from "https://www.bbc.com/news/article123").
    *   **Credibility Rules:** It checks if the domain exists in `TRUSTED_DOMAINS` (like reuters.com, apnews.com). If yes, credibility is `HIGH`. If it's a random domain, it's `MEDIUM`. If there is no domain, it's `LOW`.
    *   **Relevance Rules:** It checks the title against the claim using *Keyword Overlap* (do they share the same nouns?) and *Semantic Similarity*. If the article contains "lifestyle" or "recipe" cues, or if semantic similarity is 0, it rejects the article.

---

## Stage 4: The AI & NLP Analysis Phase

### Step 5: Semantic Extraction (Finding the Evidence)
*   **Technology:** HuggingFace `sentence-transformers`, `scikit-learn` (Cosine Similarity).
*   **Model Used:** `all-MiniLM-L6-v2` (A lightweight, fast BERT-based model).
*   **Where it happens:** `semantic_similarity.py`
*   **What happens:** An article might be 2,000 words long, but only one sentence matters for fact-checking. This step finds that exact sentence.
*   **The Minor Details:**
    *   The article text is split into individual sentences using `split_into_sentences()`.
    *   The `all-MiniLM-L6-v2` model converts the user's *claim* into a dense vector embedding (a mathematical representation of the sentence's meaning, not just its words).
    *   It converts *every single sentence in the article* into vector embeddings.
    *   It uses `cosine_similarity` to measure the mathematical angle between the claim's vector and every sentence's vector. The sentence with the highest score (closest to 1.0) is selected as the `best_sentence`.

### Step 6: Stance Detection (Does it Agree or Disagree?)
*   **Technology:** Lexical analysis, Regex, NLP Semantic scores.
*   **Where it happens:** `stance_detection.py`
*   **What happens:** Now that we have the best evidence sentence, the system determines if this sentence SUPPORTS, REFUTES, or is NEUTRAL towards the original claim.
*   **The Minor Details:**
    *   **Direct Factual Match:** It tokenizes the claim and evidence, removes stop words ("the", "is"), and checks if there is a 70% or higher overlap in core facts. If yes, and there are no contradiction words, it instantly declares `SUPPORTS`.
    *   **Rule Overrides:** It searches the evidence for contradiction cues (`"not", "never", "false", "denied"`) or agreement cues (`"confirmed", "won"`). If the CEO "denied" something, it overrides to `REFUTES`.
    *   **Semantic Boundaries:** If no hard rules are met, it falls back to the math from Step 5. If similarity > 0.72, it SUPPORTS. If < 0.38, it REFUTES. In between is NEUTRAL.

### Step 7: Evidence Scoring
*   **Technology:** Weighted mathematical logic.
*   **Where it happens:** `evidence_scorer.py`
*   **What happens:** Every piece of evidence gets a final "score" based on how reliable it is.
*   **The Minor Details:**
    *   It applies weights: Stance is worth 40%, Credibility is worth 30%, Similarity is worth 30%.
    *   It categorizes the *strength* of the evidence. For example, if stance is SUPPORTS but the source credibility is LOW, the evidence strength is downgraded to `WEAK`. If the source is HIGH credibility and REFUTES the claim, the strength is upgraded to `COUNTER`.

---

## Stage 5: The Verdict Engine

### Step 8: Generating the Final Decision
*   **Technology:** Aggregation logic, Heuristics.
*   **Where it happens:** `verdict_engine.py` & `pipeline.py`
*   **What happens:** The system looks at all 5 (or fewer) scored pieces of evidence together and makes a final judgment.
*   **The Minor Details:**
    *   It filters out any "bad" evidence (LOW credibility, zero similarity).
    *   It counts how many valid pieces of evidence say SUPPORTS vs how many say REFUTES.
    *   **The Logic:** If Supports > Refutes, AND there is at least one piece of `STRONG` evidence, the final verdict is `LIKELY_TRUE`. If Refutes > Supports, and there is `COUNTER` evidence, it is `LIKELY_FALSE`. If it's a tie, or only `WEAK` evidence exists, it safely defaults to `UNVERIFIED`.
    *   It computes an overall `confidence` percentage by averaging the scores of the winning side.
    *   It generates a human-readable `reason` string (e.g., "Refuting evidence outweighs supportive evidence...").

---

## Stage 6: The Return Journey (Back to Frontend)

### Step 9: API Response
*   **Technology:** Flask `jsonify`.
*   **Where it happens:** `api.py`
*   **What happens:** The entire result is packaged into a cleanly formatted JSON dictionary and sent back to the browser via HTTP 200 OK.
*   *Example JSON:* `{"verdict": {"verdict": "LIKELY_TRUE", "confidence": 0.85, "reason": "..."}, "evidences": [...]}`

### Step 10: Rendering the UI
*   **Technology:** Vanilla JavaScript (DOM manipulation).
*   **Where it happens:** `index.html`
*   **What happens:** The browser receives the JSON, stops the loading animation, and paints the screen with the results.
*   **The Minor Details:**
    *   **The Verdict:** JavaScript checks the `result.verdict.verdict`. If it's `LIKELY_TRUE`, it adds CSS classes to make the main text green. If `LIKELY_FALSE`, it makes it red.
    *   **The Confidence Ring:** It takes the math score (0.85), multiplies by 100, and uses CSS variables (e.g., `--progress`) to draw a circular progress ring at exactly 85%.
    *   **The Evidence Grid:** It loops through the `result.evidences` array. For each article, it dynamically creates HTML `<div>` elements. It injects the `title`, `source`, the `best_sentence`, and creates little colored "tags" (Green for Supports, Red for Refutes) based on the data. It then appends these cards to the Evidence Grid container so the user can read exactly *why* the AI made its decision.
