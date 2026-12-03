<div align="center">

# ⚡ VERITAS AI

### Evidence-Based Fake News Detection & Intelligent Claim Verification

**Don't Let the Internet Lie to You.**

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Artificial_Intelligence-C7F94B?style=for-the-badge&logoColor=black"/>
  <img src="https://img.shields.io/badge/NLP-8B5CF6?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black"/>
  <img src="https://img.shields.io/badge/NewsAPI-00C853?style=for-the-badge"/>
</p>

<p>
  <img src="https://img.shields.io/badge/Architecture-Evidence_Based-00D9FF?style=flat-square"/>
  <img src="https://img.shields.io/badge/Project-Research_Prototype-C7F94B?style=flat-square"/>
  <img src="https://img.shields.io/badge/Conference_Paper-Accepted-success?style=flat-square"/>
</p>

---

**Retrieve. Analyze. Verify.**

An intelligent claim verification system powered by dynamic news retrieval,
semantic analysis, and Natural Language Inference.

[Overview](#-overview) •
[Features](#-key-features) •
[Architecture](#-system-architecture) •
[Installation](#-installation) •
[Results](#-performance-evaluation) •
[Research](#-research-contribution)

---

</div>

## 🌐 Overview

**VERITAS AI** is an evidence-based fake news detection and
claim verification system designed to combat misinformation
in the digital information ecosystem.

Unlike conventional fake news detection systems that rely
primarily on static datasets and textual classification,
VERITAS AI retrieves relevant news articles dynamically
from online sources and evaluates their relationship with
a user-submitted claim.

The system combines Natural Language Processing (NLP),
semantic embeddings, cosine similarity, evidence extraction,
and Natural Language Inference (NLI) to generate an
interpretable verification result.

Instead of simply predicting whether a statement is true
or false, VERITAS AI presents supporting or refuting
evidence, source information, and an associated confidence
score.

> The objective is not merely to classify information,
> but to investigate the evidence behind it.

---

## 🖥️ Application Preview

<div align="center">

<img width="915" height="920" alt="image" src="https://github.com/user-attachments/assets/0cea3965-1cdb-46e1-a686-d433d3ca80de" />




<sub>

  
VERITAS AI — Interactive Claim Verification Dashboard.
Screenshot illustrates an observed false-positive case
during prototype testing.
</sub>

</div>

---

## 🎯 Problem Statement

The rapid dissemination of misinformation through digital
media and social networking platforms creates a significant
challenge for individuals seeking reliable information.

Traditional manual fact-checking approaches are
time-consuming, while conventional machine learning
classifiers may depend heavily on historical training data
and linguistic patterns rather than current factual evidence.

VERITAS AI addresses this challenge by introducing a
dynamic, evidence-based framework that retrieves relevant
news, analyzes contextual relationships, and generates
an evidence-supported verification verdict.

---

## ✨ Key Features

| Feature | Description |
|:---|:---|
| 🌍 Dynamic News Retrieval | Retrieves relevant news articles through NewsAPI. |
| 🧠 Semantic Understanding | Understands contextual relationships between claims and articles. |
| 🔍 Evidence Extraction | Identifies the most relevant sentences from retrieved articles. |
| 📐 Similarity Analysis | Measures semantic relevance using cosine similarity. |
| ⚖️ Natural Language Inference | Determines whether evidence supports, refutes, or remains neutral toward a claim. |
| 📊 Confidence Scoring | Provides an aggregate confidence score for the generated verdict. |
| 📰 Source Transparency | Displays article titles, sources, and supporting evidence. |
| 🛡️ Unverified Classification | Handles situations where sufficient evidence is unavailable. |
| 💻 Interactive Interface | Provides a modern dashboard for submitting and analyzing claims. |
| 🔬 Research-Oriented Design | Supports experimentation and systematic performance evaluation. |

---

## 🆚 Conventional Detection vs VERITAS AI

| Capability | Conventional ML Approach | VERITAS AI |
|:---|:---:|:---:|
| Primary information source | Static dataset | Dynamic news retrieval |
| Text representation | Often TF-IDF | Semantic embeddings |
| Contextual understanding | Limited in lexical models | Semantic and NLI-based |
| Claim-specific evidence | Not typically available | Available |
| External source retrieval | Not typically available | Integrated |
| Evidence explanation | Limited | Sentence-level evidence |
| Binary classification | Common | Not restricted to binary |
| Insufficient evidence handling | Model-dependent | Unverified verdict |
| Dependency on API availability | No | Yes |
| Guaranteed factual correctness | No | No |

---

## 🏗️ System Architecture

```mermaid
flowchart TD

    U["👤 User"] --> UI["VERITAS AI Interface"]
    UI --> C["User Claim"]

    subgraph RET["01 — Information Retrieval Layer"]
        Q["Claim-Based Search Query"]
        API["NewsAPI Integration"]
        AR["Retrieved News Articles"]

        Q --> API --> AR
    end

    C --> Q

    subgraph PRE["02 — Content Processing Layer"]
        F["Article Content Retrieval"]
        CL["Text Cleaning"]
        S["Sentence Segmentation"]

        F --> CL --> S
    end

    AR --> F

    subgraph SEM["03 — Semantic Analysis Layer"]
        CE["Claim Embedding"]
        EE["Evidence Sentence Embeddings"]
        CS["Cosine Similarity"]
        BE["Best Evidence Selection"]

        CE --> CS
        EE --> CS
        CS --> BE
    end

    C --> CE
    S --> EE

    subgraph NLI["04 — Natural Language Inference"]
        P["Evidence as Premise"]
        H["Claim as Hypothesis"]
        M["Pre-trained NLI Model"]

        P --> M
        H --> M

        M --> SUP["Supports"]
        M --> REF["Refutes"]
        M --> NEU["Neutral"]
    end

    BE --> P
    C --> H

    subgraph DEC["05 — Decision Engine"]
        EA["Evidence Aggregation"]
        CF["Confidence Calculation"]
        VD["Final Verdict Generation"]

        EA --> CF --> VD
    end

    SUP --> EA
    REF --> EA
    NEU --> EA

    VD --> T["Likely True"]
    VD --> FA["Likely False"]
    VD --> UN["Unverified Claim"]

    T --> O["Verification Dashboard"]
    FA --> O
    UN --> O

    AR -. Source Metadata .-> O
    BE -. Evidence Sentences .-> O
    CF -. Confidence Score .-> O

    classDef input fill:#161b22,stroke:#c7f94b,color:#ffffff
    classDef processing fill:#172033,stroke:#58a6ff,color:#ffffff
    classDef semantic fill:#231942,stroke:#a78bfa,color:#ffffff
    classDef decision fill:#182b25,stroke:#00d9a5,color:#ffffff
    classDef positive fill:#064e3b,stroke:#34d399,color:#ffffff
    classDef negative fill:#450a0a,stroke:#f87171,color:#ffffff
    classDef uncertain fill:#422006,stroke:#fbbf24,color:#ffffff

    class U,UI,C input
    class Q,API,AR,F,CL,S processing
    class CE,EE,CS,BE,P,H,M semantic
    class EA,CF,VD,O decision
    class T,SUP positive
    class FA,REF negative
    class UN,NEU uncertain
```

---

## ⚙️ How It Works

### Phase 01 — News Retrieval

The system accepts a user-submitted textual claim and
retrieves potentially relevant news articles through
NewsAPI.

Retrieved information includes article titles,
descriptions, source names, publication dates, and URLs.

### Phase 02 — Content Extraction and Processing

Relevant article content is extracted and cleaned to
remove unnecessary web elements and textual noise.

The extracted content is divided into sentences for
fine-grained evidence analysis.

### Phase 03 — Semantic Similarity

The input claim and article sentences are converted into
dense numerical embeddings using a pre-trained semantic
language model.

Cosine similarity is calculated to determine how closely
each evidence sentence relates to the input claim.

### Phase 04 — Evidence Selection

The system identifies the most semantically relevant
evidence sentences from retrieved articles.

These sentences form the basis of the claim verification
process.

### Phase 05 — Natural Language Inference

A pre-trained Natural Language Inference model evaluates
the logical relationship between the selected evidence
and the user claim.

The evidence is treated as the premise, while the user
claim is treated as the hypothesis.

The relationship is categorized as:

- **Entailment:** Evidence supports the claim.
- **Contradiction:** Evidence refutes the claim.
- **Neutral:** Evidence does not establish either outcome.

### Phase 06 — Verdict Generation

The decision engine aggregates the available evidence,
inference results, and confidence information to produce
the final verification outcome.

The system displays the verdict alongside the associated
articles and evidence.

---

## 🚦 Verification Outcomes

<div align="center">

| Verdict | Interpretation |
|:---:|:---|
| 🟢 **LIKELY TRUE** | Available evidence predominantly supports the claim. |
| 🔴 **LIKELY FALSE** | Available evidence predominantly contradicts the claim. |
| 🟡 **UNVERIFIED CLAIM** | Available evidence is insufficient, inconclusive, or conflicting. |

</div>

> A verdict represents the system's assessment of the
> retrieved evidence. It does not constitute an absolute
> guarantee of factual correctness.

---

## 🧮 Mathematical Foundations

### 1. Semantic Embedding

A textual claim and its corresponding evidence sentence
are represented as numerical vectors.

$$
\mathbf{v_c} = f_{\theta}(c)
$$

$$
\mathbf{v_e} = f_{\theta}(e)
$$

Where:

- $c$ represents the user claim.
- $e$ represents the evidence sentence.
- $f_{\theta}$ represents the pre-trained embedding model.
- $\mathbf{v_c}$ represents the claim embedding.
- $\mathbf{v_e}$ represents the evidence embedding.

### 2. Cosine Similarity

Cosine similarity measures the semantic relationship
between the claim and the evidence.

$$
S(c,e) =
\frac{\mathbf{v_c}\cdot\mathbf{v_e}}
{\|\mathbf{v_c}\|\|\mathbf{v_e}\|}
$$

Higher similarity indicates greater semantic relevance,
but does not necessarily imply factual agreement.

### 3. L2 Normalization

Embedding vectors can be normalized using:

$$
\hat{\mathbf{v}} =
\frac{\mathbf{v}}{\|\mathbf{v}\|_2}
$$

Where:

$$
\|\mathbf{v}\|_2 =
\sqrt{\sum_{i=1}^{n}v_i^2}
$$

For L2-normalized vectors, cosine similarity can be
computed directly using the dot product.

$$
S(c,e)=
\hat{\mathbf{v_c}}\cdot\hat{\mathbf{v_e}}
$$

### 4. Similarity Score Normalization

Cosine similarity can be mapped from the range
[-1, 1] into the range [0, 1].

$$
S_{\text{normalized}} =
\frac{S(c,e)+1}{2}
$$

### 5. Best Evidence Selection

The most relevant evidence sentence is selected
by maximizing semantic similarity.

$$
e^* =
\underset{e_i \in E}{\arg\max}
\ S(c,e_i)
$$

Where $E$ represents the set of candidate evidence
sentences.

### 6. Natural Language Inference

The NLI model estimates the relationship between
the premise and hypothesis.

$$
\hat{y} =
\underset{k \in K}{\arg\max}
\ P(k\mid e,c)
$$

Where:

$$
K =
\{\text{Entailment},
\text{Contradiction},
\text{Neutral}\}
$$

### 7. Accuracy

$$
Accuracy =
\frac{TP+TN}{TP+TN+FP+FN}
$$

### 8. Precision

$$
Precision =
\frac{TP}{TP+FP}
$$

### 9. Recall

$$
Recall =
\frac{TP}{TP+FN}
$$

### 10. F1-Score

$$
F_1 =
2\times
\frac{Precision\times Recall}
{Precision+Recall}
$$

For binary evaluation, the positive class must be
defined consistently. Unverified predictions require
a separately documented evaluation policy.

---

## 🛠️ Technology Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=python,html,css,js,git,github,vscode&theme=dark"/>

</div>

| Layer | Technology | Purpose |
|:---|:---|:---|
| Programming | Python | Core application logic |
| Data Retrieval | NewsAPI | Dynamic news article retrieval |
| HTTP Communication | Requests | API and web requests |
| Content Extraction | BeautifulSoup | Article text extraction |
| Numerical Computing | NumPy | Vector operations and similarity |
| Data Analysis | Pandas | Evaluation and result analysis |
| Semantic Analysis | Pre-trained embedding model | Contextual text representation |
| Logical Inference | Pre-trained NLI model | Claim-evidence relationship analysis |
| Frontend | Web interface | Interactive verification dashboard |
| Configuration | Environment variables | Secure API configuration |
| Version Control | Git and GitHub | Source code management |

---

## 📂 Project Structure

The following represents the core Python modules
used in the project.

```text
VERITAS-AI/
│
├── main.py
│   └── Main verification pipeline
│
├── news_fetcher.py
│   └── NewsAPI integration and article retrieval
│
├── semantic_similarity.py
│   └── Embedding generation and similarity analysis
│
├── nli_verification.py
│   └── Natural Language Inference
│
├── decision_engine.py
│   └── Evidence aggregation and verdict generation
│
├── config.py
│   └── Application configuration
│
├── evaluate_metrics.py
│   └── Performance metric calculations
│
├── run_eval_50.py
│   └── Claim verification evaluation script
│
├── test_newsapi.py
│   └── API connectivity testing
│
├── eval_output.txt
│   └── Evaluation output logs
│
├── assets/
│   └── project-preview.jpg
│
├── .env
├── .env.example
├── .gitignore
├── requirements.txt
└── README.md
```

---

## 🚀 Installation

### Prerequisites

Ensure that the following are available:

- Python
- pip package manager
- Git
- Active internet connection
- A valid NewsAPI key

### Step 1 — Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/VERITAS-AI.git
cd VERITAS-AI
```

### Step 2 — Create a Virtual Environment

```bash
python -m venv venv
```

For Windows:

```bash
venv\Scripts\activate
```

For Linux or macOS:

```bash
source venv/bin/activate
```

### Step 3 — Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4 — Configure NewsAPI

Obtain an API key from:

https://newsapi.org/

Create a `.env` file in the root directory.

```env
NEWS_API_KEY=your_api_key_here
```

Ensure that the variable name matches the configuration
defined in `config.py`.

> Never upload your actual API key to GitHub.

### Step 5 — Test API Connectivity

```bash
python test_newsapi.py
```

### Step 6 — Run the Application

```bash
python main.py
```

The first execution may require downloading the
pre-trained language models.

---

## 💻 Sample Usage

The following illustrates the expected output format
of the claim verification pipeline.

```text
=================================================
              CLAIM VERIFICATION RESULT
=================================================

Claim: [User-submitted claim]

Final Verdict: [Generated verdict]

Confidence Score: [Calculated confidence]

-------------------------------------------------
Evidence Articles
-------------------------------------------------

Title: [Retrieved article title]

Source: [News source]

Evidence: [Selected evidence sentence]

Semantic Similarity: [Similarity score]

NLI Relationship: [SUPPORT / REFUTE / NEUTRAL]

-------------------------------------------------
```

---

## 📊 Performance Evaluation

The system is evaluated using standard classification
metrics and inference time.

| Evaluation Metric | Purpose |
|:---|:---|
| Accuracy | Measures overall prediction correctness. |
| Precision | Measures the correctness of positive predictions. |
| Recall | Measures the identification of actual positive cases. |
| F1-Score | Measures the balance between precision and recall. |
| Inference Time | Measures the time required to verify a claim. |
| Evidence Relevance | Examines whether retrieved evidence addresses the claim. |

### Evaluation

Run the available evaluation script:

```bash
python run_eval_50.py
```

The generated evaluation results should be examined
using a clearly defined ground-truth claim set.

Reported metrics must be accompanied by the number
of evaluated claims and the policy used for handling
unverified results.

---

## 🔎 Explainable AI

One of the primary design objectives of VERITAS AI
is to improve the interpretability of automated
claim verification.

Rather than providing an isolated prediction,
the system presents the following information:

- Final verification verdict.
- Confidence score.
- Retrieved news articles.
- Supporting evidence.
- Refuting evidence.
- Source information.

This allows users to investigate the reasoning
behind the generated verdict and independently
assess the available evidence.

---

## 🔬 Research Contribution

VERITAS AI explores an evidence-driven alternative
to conventional fake news classification methods.

The research focuses on integrating dynamic information
retrieval, contextual semantic similarity, sentence-level
evidence extraction, and Natural Language Inference
within a unified claim verification pipeline.

The primary contribution of this project is its
integrated implementation of these techniques,
rather than the invention of an entirely new
machine learning algorithm.

### Research Areas

- Automated Fact Verification
- Fake News Detection
- Natural Language Processing
- Semantic Textual Similarity
- Natural Language Inference
- Information Retrieval
- Explainable Artificial Intelligence

---

## 📄 Research Publication

| Information | Details |
|:---|:---|
| Paper Title | Fake News Detection Using Machine Learning Techniques |
| Institution | REVA University, Bengaluru |
| Department | Computer Science and Engineering — AI & Data Science |
| Publication Type | Conference Research Paper |
| Status | Accepted |
| Conference | Add conference name |
| Paper ID | Add paper ID |
| DOI | Add when available |

---

## 🌍 Potential Applications

| Domain | Application |
|:---|:---|
| Social Media | Assisting in misinformation identification |
| Journalism | Supporting preliminary fact-checking |
| Education | Promoting digital literacy |
| Research | Investigating automated claim verification |
| Digital Media | Evaluating questionable online information |
| Public Awareness | Helping users assess circulating claims |

---

## ⚠️ Known Limitations

VERITAS AI is a research prototype and should not
be considered an authoritative fact-checking service.

- Retrieval quality depends on NewsAPI coverage.
- Some articles may be inaccessible or incomplete.
- Semantic relevance does not guarantee factual accuracy.
- NLI models may misinterpret quotations, negation,
  sarcasm, or complex contextual relationships.
- Unreliable sources can negatively influence the verdict.
- Conflicting evidence may produce incorrect conclusions.
- Confidence scores are not necessarily calibrated
  probabilities of factual correctness.
- The system currently focuses on textual claims.

An observed false-positive case involved the claim
that NASA faked the moon landing. This demonstrates
the importance of stronger source credibility assessment,
evidence validation, and cross-source corroboration.

---

## 🔮 Future Roadmap

- [ ] Improved source credibility scoring
- [ ] Multi-source evidence corroboration
- [ ] Improved handling of conflicting evidence
- [ ] Temporal and date-aware claim verification
- [ ] Larger benchmark evaluation
- [ ] Confidence score calibration
- [ ] Multilingual claim verification
- [ ] Knowledge graph integration
- [ ] Integration with professional fact-checking services
- [ ] Image and video misinformation analysis
- [ ] Browser extension
- [ ] Evidence caching and latency optimization

---

## 👥 Research Team

<div align="center">

| Team Member | Department |
|:---|:---|
| **M. Yatheesh Chandra** | CSE — AI & Data Science |
| **D. Vedhankitha** | CSE — AI & Data Science |
| **Y. Charan Reddy** | CSE — AI & Data Science |

**REVA University, Bengaluru, India**

</div>

---

## 📚 References and Resources

- [NewsAPI](https://newsapi.org/)
- [Hugging Face](https://huggingface.co/)
- [Sentence Transformers](https://www.sbert.net/)
- [NumPy Documentation](https://numpy.org/doc/)
- [BeautifulSoup Documentation](https://www.crummy.com/software/BeautifulSoup/bs4/doc/)
- [FEVER — Fact Extraction and VERification](https://fever.ai/)

---

## 🤝 Contributing

Contributions, suggestions, bug reports, and research
collaborations are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Implement the proposed changes.
4. Commit your changes.
5. Submit a pull request.

---

## 🔐 Responsible Use

VERITAS AI is intended for educational, research,
and informational purposes.

Automated predictions should be independently verified,
particularly when dealing with sensitive, medical,
political, legal, or rapidly evolving information.

The absence of supporting evidence does not establish
that a claim is false, and the presence of supporting
articles does not guarantee that a claim is true.

---

## ⭐ Support the Project

If you find this project useful or interesting,
consider giving the repository a star.

Your support encourages further research and development
in evidence-based misinformation detection.

---

<div align="center">

# ⚡ VERITAS AI

### Question Everything. Verify with Evidence.

**Artificial Intelligence • NLP • Information Retrieval**

Developed as a Final Year Engineering Research Project.

<br>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:C7F94B,100:101820&height=120&section=footer"/>

</div>
