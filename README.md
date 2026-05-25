# 🧠 Unstructured Data AI: Conversational RAG Agent

**🟢 Live Interactive Demo:** [Test the application here](YOUR_HUGGING_FACE_SPACE_URL)

An automated data pipeline and Retrieval-Augmented Generation (RAG) agent designed to extract, structure, and search messy, overlapping conversational data (simulating corporate Slack histories or raw email transcripts).

## 📌 The Business Problem
Enterprise knowledge is rarely perfectly formatted. It exists in messy, unstructured human dialogue (transcripts, chat logs, meeting notes). Standard keyword search engines fail to understand the context of human conversations, making data retrieval impossible.

## 💡 The Solution
This agent utilizes a custom Python scraping and Regex pipeline to structure raw dialogue. It then implements a "Sliding Window" algorithm to chunk the text into logical context blocks, vectorizes them, and uses an LLM to accurately answer queries based strictly on the retrieved conversational history.

## 🛠️ Tech Stack
* **Data Extraction:** `BeautifulSoup`, `requests`
* **Data Engineering:** `Pandas`, Regular Expressions (`re`)
* **Semantic Search:** `SentenceTransformers` (all-MiniLM-L6-v2)
* **LLM Orchestration:** `huggingface_hub` (Meta-Llama-3-8B-Instruct)
* **Interface:** `Gradio`

## 🧠 System Architecture
1. **Extraction & Normalization:** Raw HTML web data is scraped and passed through a Regex pipeline to isolate speakers from dialogue.
2. **Contextual Chunking:** Pandas is used to engineer a rolling context window, grouping individual messages with surrounding dialogue to preserve conversational meaning.
3. **Vectorization:** Context blocks are mapped into a dense semantic space.
4. **Grounded Generation:** Incoming user queries retrieve the most mathematically relevant context blocks. Llama-3 synthesizes an answer, strictly forbidden from hallucinating outside the retrieved facts.
