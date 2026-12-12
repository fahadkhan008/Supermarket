# Campus Mart Assistant

- Name: M.Fahad Khan
- Roll number: ---
- Class: HCCDA-AI Batch 2

An AI agent that answers store-policy questions with RAG (`search_policy`) and
stock or price questions with an MCP tool (`check_stock`). If neither has the
answer, it says it does not know.

## Run

    pip install "langchain[mcp]" langchain-text-splitters fastmcp langchain-ollama
    ollama pull nomic-embed-text
    ollama pull qwen3.5:4b
    python agent.py

Output screenshots are in `screenshots/`.
