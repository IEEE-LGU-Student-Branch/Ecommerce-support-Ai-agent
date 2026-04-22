# AI Email Assistant for E-commerce

An AI-powered email automation system that classifies incoming emails and automatically responds to e-commerce-related queries using Large Language Models (LLMs) and Retrieval-Augmented Generation (RAG).

---

## 🚀 Features

* 📩 Automatically processes incoming emails (Gmail integration)
* 🧠 Classifies emails into e-commerce and non-relevant categories
* 🔎 Uses vector search (Pinecone) for context-aware responses
* 🤖 Generates intelligent replies using OpenAI models
* 🏷️ Adds labels and manages email workflows automatically

---

## 🏗️ Architecture Overview

1. Gmail trigger detects new emails
2. Text classifier categorizes the query
3. E-commerce queries are processed by the AI agent
4. Context is retrieved using vector embeddings (Pinecone)
5. Response is generated and sent automatically
6. Non-relevant emails are ignored or labeled

---

## ⚙️ Tech Stack

* OpenAI (LLM & embeddings)
* Pinecone (vector database)
* Gmail API (email automation)
* Workflow automation platform

---

## 📦 How It Works

* Incoming emails are analyzed in real-time
* Relevant queries trigger AI-based response generation
* Knowledge is retrieved using semantic search
* Replies are automatically sent back to the user

---

## ▶️ Getting Started

### Prerequisites

* Access to OpenAI API
* Pinecone account
* Gmail API configured
* Workflow automation tool setup

---

## 📊 Example

**Input:**

> "What is policy of your company?"

**Output:**

* Classified as: E-commerce query
* AI-generated response sent automatically

---

## 🎯 Use Cases

* Customer support automation
* Order-related query handling
* Reducing manual email workload

---

## 📌 Future Improvements

* Multi-category classification (refunds, orders, complaints)
* Confidence-based human fallback
* Logging and analytics dashboard

---

## 🤝 Contributing

Feel free to fork this repository and improve the system.
## 🖼️ Workflow Diagram
<img width="1205" height="694" alt="image" src="https://github.com/user-attachments/assets/5ac4c2ef-8a26-4b1d-91fe-e7fbe4c0ab95" />

