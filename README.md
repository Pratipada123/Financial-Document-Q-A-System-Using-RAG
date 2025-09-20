# Financial-Document-Q-A-System-Using-RAG
# 📖 State of the Union QA Chatbot

This project is an **AI-powered Question Answering (QA) chatbot** that lets users ask questions about the **State of the Union Address** and get context-based answers.

It uses **Retrieval-Augmented Generation (RAG)**, combining **Google Gemini**, **LangChain**, and **ChromaDB**, deployed via a **Flask web application**.  

---

## 🔍 What is this Project About?

The chatbot is designed to answer user questions using the knowledge contained in a single document:  
➡️ `State_union.txt` (a transcript of the U.S. President’s State of the Union Address).

Instead of relying only on the AI model’s general knowledge, the system:
1. **Reads the document** (speech text).
2. **Splits it into chunks** for better retrieval.
3. **Stores embeddings** (vector representations) of those chunks in a **Chroma vector database**.
4. **Retrieves relevant chunks** when you ask a question.
5. **Feeds those chunks + your question** into a **Google Gemini LLM**.
6. **Generates an answer** that is accurate and grounded in the original speech.

This makes it much more reliable than a chatbot that only "guesses" answers.

---

## 🛠️ How It Works (Step by Step)

1. **Load the Document**  
   - The text file `State_union.txt` is read using `TextLoader`.  

2. **Chunking the Text**  
   - Long documents are broken into **chunks of 1000 characters** using `RecursiveCharacterTextSplitter`.  
   - This helps ensure that relevant pieces of text can be retrieved efficiently.  

3. **Embeddings with Google Generative AI**  
   - Each chunk is converted into a vector (embedding) using:  
     ```python
     GoogleGenerativeAIEmbeddings(model='models/embedding-001')
     ```  
   - These embeddings capture the meaning of text, not just keywords.  

4. **Store in ChromaDB**  
   - The embeddings + text chunks are stored in a **Chroma vector database** for retrieval.  

5. **Retriever Setup**  
   - When a question is asked, the retriever fetches the **top 5 most relevant chunks**.  
   - MultiQueryRetriever improves robustness by generating multiple queries internally.  

6. **Prompt Template**  
   - The retrieved text is added into a structured **prompt template** that guides the LLM.  
   - Safety rules are included (to block harmful content).  

7. **Answer Generation**  
   - The **Google Gemini model (`gemini-2.5-flash`)** generates the final answer using both the retrieved context and your question.  

8. **Flask Web App**  
   - A simple web app (`app1.py`) serves a chatbot interface (`index.html`).  
   - Users can enter a question and see the answer + optional source text.  
