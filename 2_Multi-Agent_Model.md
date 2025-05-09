# Milestone 2: Creating a Multi-Agent Training Model

**User Story:**  
As a developer, I want to build a modular, LLM-powered multi-agent system to deliver dynamic assessments and recommendations.

## Agents Developed
- **UI Agent:** Collects user input
- **Assessment Agent:** Interprets knowledge level
- **Training Content Agent:** Pulls matching resources
- **Coordinator Agent:** Orchestrates the process

## Technologies Used
- Langflow (workflow design)
- Ollama (Mistral, Gemma3)
- OpenAI
- Docker (containerized deployment)
- ChromaDB (vector store)

## Key Architecture
Tool-mode agents were managed via a Langflow Coordinator Agent that received user data, retrieved relevant content, refined it, and returned structured training paths.
