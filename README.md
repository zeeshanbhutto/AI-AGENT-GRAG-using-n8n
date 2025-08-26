AI RAG Workflow using n8n 🚀

This repository contains an AI-powered Retrieval-Augmented Generation (RAG) workflow built using n8n.
It demonstrates how to connect documents (like CVs, PDFs, or knowledge bases) with LLMs to answer queries contextually.

📌 Features

✅ Upload and store documents in Pinecone Vector DB

✅ Query documents with RAG technique

✅ Use OpenAI LLM (or Gemini API Key ) for contextual answers

✅ Build memory-powered conversations using n8n workflow

✅ Future-ready design for HR Automation Agents

🛠️ Tech Stack

n8n
 – workflow automation

OpenAI / Gemini APi Key
 – LLM for generating answers

Pinecone
 – vector database

[Google Drive / Forms (Future)] – for collecting candidate resumes

⚙️ Workflow Overview

Document Upload – Upload CVs, resumes, or PDFs

Vectorization – Documents are stored in Pinecone DB

RAG Querying – User asks a question

LLM Response – Model retrieves context and generates answer

Memory – Connected Chat Memory stores session context

🚀 Future Vision

This RAG workflow is the foundation of a complete HR Automation System:

AI agents will:

Post job openings on LinkedIn

Collect resumes via Google Forms

Rank candidates using AI + RAG

Shortlist the Top 5 candidates

Send hiring emails automatically

📂 Project Structure
├── n8n-workflow.json   # Exported workflow file
├── README.md           # Documentation

🏃 Getting Started

Clone this repo

Import the workflow into n8n

Add your credentials:

OpenAI API Key (or Gemini API key)

Pinecone API Key

Run the workflow

📧 Contact

If you’re interested in building AI Agents for HR Automation or Business Automation, feel free to connect with me on LinkedIn (https://www.linkedin.com/in/zeeshan-bhutto-475b43257/).

⚡ Made with ❤️ using n8n + AI
