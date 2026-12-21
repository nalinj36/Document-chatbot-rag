# Document-chatbot-rag
## About the Project

This project is an AI-powered document chatbot built using n8n, Google Gemini and Pinecone Vector Store.

The main idea is to allow users to ask questions about a Nike document through a chat interface. Instead of manually searching through the document, users can simply type their questions and get answers based on the information stored in the vector database.

## How It Works

The workflow follows these steps:

1. **Chat Trigger:** Starts the workflow whenever a user sends a message.
2. **AI Agent:** Receives the user's question and manages the response process.
3. **Google Gemini Chat Model:** Understands the question and generates the response.
4. **Simple Memory:** Maintains conversation context to support follow-up questions.
5. **Answer Questions with a Vector Store:** Searches for relevant information from the connected vector database.
6. **Pinecone Vector Store:** Retrieves the document content related to the user's question.
7. **Google Gemini Embeddings:** Converts the question into vector representations to support semantic search.

## Tools and Technologies Used

- n8n – Workflow automation
- Google Gemini – AI language model
- Google Gemini Embeddings – Text embedding generation
- Pinecone – Vector database
- Simple Memory – Conversation memory

## Purpose

The purpose of this project is to make document-based information easier to access through a conversational interface.

Users can ask questions about the Nike document and receive responses based on the information available in the connected Pinecone Vector Store.

## Key Features

- Chat-based interaction
- Document-based question answering
- Semantic search using vector embeddings
- Conversation memory
- AI-generated responses using Google Gemini

## Workflow Execution

The workflow starts when a user sends a message through the chat interface. The AI Agent processes the question, searches the connected Pinecone Vector Store for relevant information and generates an answer using Google Gemini.

## Future Improvements

- Add support for multiple documents.
- Allow users to upload documents directly through the chatbot.
- Improve document retrieval and response accuracy.
- Add source references to answers.
- Extend the chatbot to support other document formats.


