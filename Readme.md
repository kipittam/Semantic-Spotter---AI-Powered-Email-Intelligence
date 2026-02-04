
# 🎯 Semantic Spotter: AI-Powered Email Intelligence

**Semantic Spotter** is an enterprise-grade intelligence platform designed to transform massive, unstructured email archives into actionable business knowledge. By leveraging **Retrieval-Augmented Generation (RAG)** and the modern **LangChain Expression Language (LCEL)**, it moves beyond simple keyword searches to understand the strategic intent, decisions, and action items buried within email threads.

## 🌟 Key Features

* 
**Semantic Search:** Query your email corpus using natural language instead of restrictive keywords.


* 
**Automated Decision Extraction:** Uses LLMs to intelligently identify conclusions and approvals made in discussions.


* 
**Action Item Detection:** Automatically spots tasks, assignments, and deadlines.


* 
**Thread-Aware Analysis:** Reconstructs complex email reply chains to maintain conversational context.


* 
**Validation Scoring:** A custom algorithm that validates AI-extracted decisions against the actual email content to ensure reliability and prevent hallucinations.



---

## 🏗 Architecture & Design

The project is built using a modular, layered approach to ensure scalability:

1. 
**Data Processing:** RFC-compliant parsing of raw `.eml` bytes, followed by a cleaning pipeline that removes conversational noise like quoted replies and signatures.


2. 
**Thread Reconstruction:** Analyzes `In-Reply-To` and `References` headers to group individual messages into chronological threads.


3. 
**Vector Storage:** Converts cleaned email chunks into 384-dimensional embeddings using `sentence-transformers/all-MiniLM-L6-v2` and indexes them in a **FAISS** vector store.


4. 
**RAG Pipeline (LCEL):** Orchestrates the retrieval of relevant context and generation of answers using OpenAI's **GPT-4o-mini**.



---

## 🛠 Tech Stack

* 
**Core Logic:** Python 3.11 


* 
**AI Framework:** LangChain (using the modern LCEL syntax) 


* 
**LLM:** OpenAI GPT-4o-mini 


* 
**Embeddings:** HuggingFace Transformers 


* 
**Vector Store:** FAISS (Facebook AI Similarity Search) 


* 
**Data Handling:** Pandas, NumPy, and Regular Expressions 



---

## 🚀 Getting Started

### Prerequisites

* Python 3.11+
* OpenAI API Key

### Installation

1. **Clone the repository:**
```bash
git clone https://github.com/your-username/semantic-spotter.git
cd semantic-spotter

```


2. **Install dependencies:**
```bash
pip install langchain-core langchain-openai langchain-community langchain-huggingface faiss-cpu pandas python-dateutil

```


3. **Setup Environment:**
Ensure your OpenAI API key is configured in your environment or directly within the notebook's LLM initialization cell.



---

## 📊 Dataset

This project utilizes a sample of the **Enron Email Dataset**, a comprehensive collection of real-world corporate communications. The system is tested on a subset of 2,000 emails to ensure efficient processing while maintaining high quality in extraction results.

---

## 🔍 Implementation Highlights

### Decision Extraction & Validation

Semantic Spotter doesn't just "guess" decisions. It employs a **Hybrid Extraction** strategy:

1. 
**LLM Logic:** Uses structured JSON prompts to extract data points.


2. 
**Rule-Based Fallback:** Uses deterministic Regex patterns if the LLM output is malformed.


3. 
**Validation Scorer:** The `validate_decision` function calculates an evidence score by checking for keyword overlap between the extracted decision and the original thread bodies.



---

## 📝 Example Query

**User Query:** *"What are the suggestions for business meetings?"* 

**System Output:**

* 
**Synthesized Answer:** suggestions include holding meetings in Austin, utilizing round-table formats, and gathering opinions on whether travel is necessary.


* 
**Sources:** Displays top relevant emails with metadata (Subject, From, Date).


* 
**Extracted Metadata:** Lists specific decisions found and their corresponding validation scores.



---

## 📂 Project Structure

* 
`Kp_SemanticSpotter_EmailSearchAI.ipynb`: The primary project notebook containing the end-to-end pipeline.


* 
`emails.csv`: The source dataset.


* 
`faiss_email_index/`: Local storage for the generated vector database.



---

