# Veritas AI: Methodology & Architecture Diagram

## Pipeline Flowchart
![Veritas AI Methodology Flowchart](file:///c:/Users/Yatheesh/OneDrive/Desktop/new%20fake_news_project/veritasai_methodology_flowchart.png)

---

This document contains a structured, high-resolution visual representation of the Veritas AI methodology, breaking down the flow from frontend interaction, through API routing, article data retrieval, AI analysis, stance evaluation, scoring, and verdict aggregation.

## Methodology Pipeline Diagram

```mermaid
graph TB
    %% Styling Definitions
    classDef frontend fill:#E3F2FD,stroke:#1565C0,stroke-width:2px,color:#0D47A1;
    classDef backend fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20;
    classDef retrieval fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px,color:#E65100;
    classDef ai fill:#F3E5F5,stroke:#6A1B9A,stroke-width:2px,color:#4A148C;
    classDef verdict fill:#FFE082,stroke:#FF8F00,stroke-width:2px,color:#FF6F00;

    %% Subgraphs for Stages
    subgraph Stage1 ["Stage 1: User Interface (Frontend)"]
        A["User Inputs Claim"]:::frontend
        B["JS Event Listener Intercepts Form"]:::frontend
        C["Trigger Pipeline Loader / UI Spinner"]:::frontend
        A --> B
        B --> C
    end

    subgraph Stage2 ["Stage 2: API Gateway Layer"]
        D["Flask Server Route: /verify"]:::backend
        E["Payload Validation & JSON Parsing"]:::backend
        C --> D
        D --> E
    end

    subgraph Stage3 ["Stage 3: Information Retrieval"]
        F["NewsAPI Query for Top Related Articles"]:::retrieval
        G["newspaper3k Web Scrapes Article Body"]:::retrieval
        H["Text Cleaning & Formatting"]:::retrieval
        E --> F
        F --> G
        G --> H
    end

    subgraph Stage4 ["Stage 4: Domain & Relevance Filtering"]
        I{"Domain Check"}:::retrieval
        J["Compare with Trusted Domain List"]:::retrieval
        K["Keyword Relevance Verification"]:::retrieval
        H --> I
        I --> J
        J --> K
    end

    subgraph Stage5 ["Stage 5: AI Semantic & NLP Processing"]
        L["Sentence Tokenization"]:::ai
        M["Dense Vector Embeddings via all-MiniLM-L6-v2"]:::ai
        N["Cosine Similarity Scored against Claim"]:::ai
        O["Extract Best Evidence Sentence"]:::ai
        K --> L
        L --> M
        M --> N
        N --> O
    end

    subgraph Stage6 ["Stage 6: Hybrid Stance Detection"]
        P{"Stance Rule Check"}:::ai
        Q["Factual Match & Overlap"]:::ai
        R["Lexical Rules: Negation / Contradiction Words"]:::ai
        S["Semantic Score Boundaries fallback"]:::ai
        T["Assign Stance: SUPPORTS / REFUTES / NEUTRAL"]:::ai
        O --> P
        P --> Q
        P --> R
        P --> S
        Q --> T
        R --> T
        S --> T
    end

    subgraph Stage7 ["Stage 7: Evidence Scoring & Strength Mapping"]
        U["Calculate Weighted Score (Stance 40%, Credibility 30%, Similarity 30%)"]:::verdict
        V["Assign Evidence Category (STRONG, WEAK, COUNTER)"]:::verdict
        T --> U
        U --> V
    end

    subgraph Stage8 ["Stage 8: Verdict Aggregation Engine"]
        W["Filter Invalid/Low Credibility Sources"]:::verdict
        X{"Support vs Refute Counts & Strength Check"}:::verdict
        Y1["LIKELY TRUE"]:::verdict
        Y2["LIKELY FALSE"]:::verdict
        Y3["UNVERIFIED"]:::verdict
        Z["Compute Average Confidence & Reasoning"]:::verdict
        V --> W
        W --> X
        X --> Y1
        X --> Y2
        X --> Y3
        Y1 --> Z
        Y2 --> Z
        Y3 --> Z
    end

    subgraph Stage9 ["Stage 9: Output Display"]
        AA["JSON API Response (HTTP 200)"]:::backend
        AB["Render Results, Set Theme Color, Paint Progress Ring, Append Cards"]:::frontend
        Z --> AA
        AA --> AB
    end
```

## Stage Descriptions

1. **User Interface:** Handles query input and updates loaders and animations.
2. **API Layer:** Flask routes `/verify`, receives payload, handles CORS, and kicks off the execution pipeline.
3. **Information Retrieval:** Queries live articles, extracts text content, and sanitizes input.
4. **Filtering:** Evaluates whether domain and text are clean and relevant.
5. **AI Semantic Processing:** Computes sentence embeddings using a BERT-based transformer model (`all-MiniLM-L6-v2`) and finds the highest cosine similarity sentence.
6. **Stance Detection:** Checks how the extracted evidence relates to the claim using lexical rules and semantic thresholds.
7. **Scoring:** Combines stance, credibility, and similarity to score individual evidence items.
8. **Verdict Engine:** Performs majority consensus aggregation and formats confidence ratings.
9. **Output Display:** Returns formatted data, styles the browser view dynamically, and renders interactive evidence cards.
