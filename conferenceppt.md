Step 1: User Input
Submit News Article URL / Headline

The user enters a claim or news statement to verify through the web interface.
Input is sent to the backend as a JSON request via a REST API.
The system treats this input as the central reference for all later analysis steps.
A loading animation is shown while verification is in progress.

*   JavaScript attaches an `EventListener` to the form submission. 
    *   When triggered, it prevents the default page reload, grabs the text from the input field, and immediately displays a loading animation (the glowing pipeline visual) so the user knows the system is working.
    *   It uses the native JavaScript `fetch()` API to make an HTTP `POST` request to your backend. The claim is packaged as a JSON payload (`{"claim": "The earth is flat"}`).


Step 2: Web Crawling
Fetch Content using NewsAPI & newspaper3k

Related news articles are fetched in real time using the NewsAPI.
Newspaper3k visits each article URL and extracts the full article text.

Step 3: Source Filtering 

 **Relevance Rules:** It checks the title against the claim using *Keyword Overlap* (do they share the same nouns?) and *Semantic Similarity*. If the article contains "lifestyle" or "recipe" cues, or if semantic similarity is 0, it rejects the article.


Step 4: Sentence Embedding & Semantic Similarity

mini lm - Every single sentence 

Cosine similarity measures how closely each sentence matches the claim in meaning.

The sentence with the highest similarity score is selected as the best evidence sentence.
This ensures verification is based on the most relevant part of the article, not the full text alone.


Step 5: Stance Detection : Assess Relationship between Claims and Content (Agree, Disagree, Discuss, Unrelated)



  **Direct Factual Match:** It tokenizes the claim and evidence, removes stop words ("the", "is"), and checks if there is a 70% or higher overlap in core facts. If yes, and there are no contradiction words, it instantly declares `SUPPORTS`.
    *   **Rule Overrides:** It searches the evidence for contradiction cues (`"not", "never", "false", "denied"`) or agreement cues (`"confirmed", "won"`). If the CEO "denied" something, it overrides to `REFUTES`.
    *   **Semantic Boundaries:** If no hard rules are met, it falls back to the math from Step 5. If similarity > 0.72, it SUPPORTS. If < 0.38, it REFUTES. In between is NEUTRAL.



Step 6: Verdict Scoring & Aggregation
Determine Trustworthiness Score, Consensus Level & Confidence (Weighted Aggregate)

Each evidence item is scored using a weighted formula:
Stance (40%)
Source credibility (30%)
Semantic similarity (30%)

Evidence strength is classified as STRONG, WEAK, or COUNTER.
STRONG — trusted source + supporting evidence
COUNTER — trusted source + refuting evidence
WEAK — low credibility or neutral stance

Evidence Score  =  (Similarity_Score * 0.3) + (Stance_Score * 0.4) + (Credibility_Score * 0.3)
Confidence  =  Sum of top 3 evidence scores / Number of top 3 evidence items


Final verdict is generated as:
LIKELY_TRUE
LIKELY_FALSE
UNVERIFIED

A confidence score and human-readable reason are produced based on the strongest evidence.