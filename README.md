# 🍬 Soumya Sweets AI – RAG Customer Support Assistant

An AI-powered customer support assistant built for **Soumya Sweets** using Retrieval-Augmented Generation (RAG).

The chatbot answers customer queries related to product prices, membership discounts, delivery policies, wedding orders, corporate gifting, payment methods, and more by retrieving relevant information from a custom knowledge base and generating context-based responses using a Large Language Model (LLM).

## 🚀 Project Overview

Traditional chatbots often rely on predefined responses and struggle with policy-based questions.

Soumya Sweets AI uses Retrieval-Augmented Generation (RAG) to retrieve relevant business information before generating an answer, helping the chatbot provide more context-aware and policy-grounded responses.

## ✨ Features

- AI-powered customer support chatbot
- Semantic search using sentence embeddings
- Document retrieval using ChromaDB
- Context-based answer generation using an LLM
- Business policy and product information knowledge base
- Gradio-based interactive chat interface
- Custom UI with a sweets-inspired theme
- Designed to reduce hallucinations through context-grounded prompting

## 🛠️ Tech Stack

- Python
- Google Colab
- LangChain
- ChromaDB
- Sentence Transformers
- Hugging Face Transformers
- Gradio
- Retrieval-Augmented Generation (RAG)
- Large Language Models (LLMs)

## 🧠 RAG Architecture

1. **Knowledge Base:** Business policies, product information, pricing, and customer service details are prepared as documents.
2. **Document Processing:** Documents are split into smaller chunks for efficient retrieval.
3. **Embedding Generation:** Sentence Transformers convert document chunks into vector embeddings.
4. **Vector Storage:** ChromaDB stores document chunks and their embeddings.
5. **Query Embedding:** Customer questions are converted into embeddings.
6. **Semantic Retrieval:** ChromaDB retrieves the top 3 relevant document chunks.
7. **Prompt Construction:** Retrieved information is passed to the LLM as context.
8. **Answer Generation:** The LLM generates a response based on the retrieved context.
9. **User Interface:** Gradio provides an interactive interface for customer queries.

## 🔄 Workflow

Customer Question → Query Embedding → ChromaDB Retrieval → Relevant Context → LLM → Generated Answer

## 💬 Example Queries

- What is the minimum quantity required for wedding orders?
- What discount do Gold members receive?
- Is express delivery free for Gold members?
- What payment methods are accepted?
- What is the minimum quantity for corporate gifting?
- Can Soumya Sweets guarantee nut-free products?

## 🎯 Project Objective

The objective of this project is to explore and implement Retrieval-Augmented Generation by building a practical AI customer support application that retrieves relevant knowledge and generates responses grounded in business-specific information.

## 📚 Learning Outcomes

- Understanding the fundamentals of RAG architecture
- Working with vector databases and semantic search
- Generating and storing text embeddings
- Integrating retrieval systems with LLMs
- Designing context-grounded prompts
- Building an interactive AI application using Gradio
- Testing chatbot responses against a custom knowledge base

## ⚙️ Running the Project

The project was developed in Google Colab.

To run it:
1. Open the notebook in Google Colab.
2. Install the required dependencies.
3. Load the knowledge base and embedding model.
4. Initialize ChromaDB and store document embeddings.
5. Load the LLM and tokenizer.
6. Run the Gradio interface cell.

Required libraries include:

```bash
pip install gradio chromadb sentence-transformers transformers langchain
```

Additional dependencies may be required depending on the model and document-processing pipeline.

## ⚠️ Limitations

- Responses depend on the quality and relevance of retrieved documents.
- The chatbot may not answer questions that are outside its knowledge base.
- LLM-generated responses should be validated against the original business policies.
- This project is a learning and demonstration application.

## 🔮 Future Improvements

- Display retrieved source documents with each answer
- Improve retrieval accuracy and evaluate different embedding models
- Add conversation memory
- Add automated RAG evaluation
- Deploy the chatbot as a persistent web application
- Improve error handling and response validation

## 👩‍💻 Author

**Soumya Khare**

MCA Student | AI Intern | Aspiring Software Engineer

---

*Built as a hands-on project to explore Retrieval-Augmented Generation and practical AI application development.*
