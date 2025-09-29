# Long Term Memory AI Agent

A conversational AI leveraging LangGraph, ChromaDB, and Tavily search for persistent, context-aware interactions. Powered by Groq LLM, it stores conversation history and retrieves relevant context for intelligent responses.

## Features

- **Long-Term Memory**: Stores conversation history in ChromaDB.
- **Short-Term Memory**: Uses LangGraph's MemorySaver for session context.
- **Tool Integration**: Supports Tavily search and custom tools (e.g., multiplication).
- **Context-Aware Responses**: Retrieves relevant past messages for coherent replies.

## Tech Stack

- **Python**
- **LangChain, LangGraph, LangSmith**
- **ChromaDB for vector storage**
- **Groq LLM**
- **Tavily Search API**
