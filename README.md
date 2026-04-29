# AI Data Domain

A comprehensive learning and development project for exploring advanced AI concepts including Large Language Models (LLMs), Retrieval-Augmented Generation (RAG), and AI Agents with LangChain and OpenAI.

## Project Overview

This project is designed to explore and implement modern AI/ML techniques with a focus on:

- **Large Language Models (LLMs)**: API integration with OpenAI, embeddings generation, and LLM interactions
- **Retrieval-Augmented Generation (RAG)**: Building systems that retrieve relevant context from document collections to enhance LLM responses
- **AI Agents**: Implementing intelligent agents using the ReAct framework with tool binding, memory management, and structured outputs

## Project Structure

```
ai_data_domain/
├── Agent/                          # AI Agent implementations
│   ├── 1_tool_binding.ipynb              # Tool binding and agent setup
│   ├── 2_reAct_agent.ipynb              # ReAct agent framework
│   ├── 3_structured_output.ipynb        # Structured agent outputs
│   ├── 4_prompt_templates.ipynb         # Prompt engineering
│   ├── 5_reAct_RAG_agent.ipynb          # RAG-enhanced agents
│   ├── 5.1_rag_semantic.ipynb           # Semantic RAG techniques
│   ├── 6_agent_memory.ipynb             # Agent memory management
│   └── chroma_db_*/                     # ChromaDB vector storage
├── LLMs/                           # Language Model explorations
│   ├── 1_API_Calls.ipynb               # OpenAI API integration
│   └── 2_Embeddings.ipynb              # Embedding generation
├── RAGs/                           # RAG system implementations
│   ├── 1_rag.ipynb                     # Basic RAG pipeline
│   └── chroma_db/                      # Vector database for RAG
├── main.py                         # Entry point
├── pyproject.toml                  # Project configuration
└── README.md                       # This file
```

## Key Features

### LLMs Module
- Integration with OpenAI's API (gpt-4, gpt-4-turbo-preview, etc.)
- Embeddings generation and manipulation
- Direct API calls and advanced language model interactions

### RAG Module
- Document loading (PDF support via PyPDF)
- Text chunking with `RecursiveCharacterTextSplitter`
- Vector embeddings with OpenAI Embeddings
- ChromaDB vector store for similarity search
- Document retrieval and context augmentation

### Agents Module
- **ReAct Agents**: Reasoning + Acting framework for complex tasks
- **Tool Binding**: Custom tool creation and agent tool integration
- **Web Search**: DuckDuckGo search integration for real-time information
- **Memory Management**: Agent context and conversation memory
- **Structured Outputs**: Pydantic-based structured response generation
- **RAG Integration**: Combining agents with retrieval systems

## Dependencies

The project uses the following key libraries:

- **langchain** (>=1.2.15): Framework for building LLM applications
- **langchain-openai** (>=1.1.12): OpenAI integration for LangChain
- **langchain-community** (>=0.4.1): Community tools and integrations
- **openai** (>=2.31.0): Official OpenAI Python client
- **chromadb** (>=1.5.7): Vector database for embeddings
- **pypdf** (>=6.10.0): PDF document processing
- **arxiv** (>=3.0.0): ArXiv research paper access
- **wikipedia** (>=1.4.0): Wikipedia integration
- **mediawikiapi** (>=1.3): MediaWiki API access
- **pydantic** (>=2.12.5): Data validation and settings

## Getting Started

### Prerequisites

- Python 3.12 or higher
- OpenAI API key

### Installation

1. Clone or download the project
2. Create a virtual environment:
   ```bash
   python -m venv .venv
   ```

3. Activate the virtual environment:
   - Windows: `.venv\Scripts\activate`
   - macOS/Linux: `source .venv/bin/activate`

4. Install dependencies:
   ```bash
   pip install -e .
   ```

### Configuration

Set up your OpenAI API key as an environment variable:
```bash
# Windows PowerShell
$env:OPENAI_API_KEY = "your-api-key-here"

# Windows Command Prompt
set OPENAI_API_KEY=your-api-key-here

# macOS/Linux
export OPENAI_API_KEY="your-api-key-here"
```

### Running the Project

1. **Explore Notebooks**: Open any notebook in the `Agent/`, `LLMs/`, or `RAGs/` directories using Jupyter
2. **Main Script**: Run the main entry point:
   ```bash
   python main.py
   ```

## Usage Examples

### Basic LLM Interaction
```python
from langchain_openai import ChatOpenAI

llm = ChatOpenAI(model="gpt-4")
response = llm.invoke("Your prompt here")
```

### RAG Pipeline
```python
from langchain_community.document_loaders import PyPDFLoader
from langchain_text_splitters import RecursiveCharacterTextSplitter
from langchain_openai import OpenAIEmbeddings

# Load and split documents
loader = PyPDFLoader('document.pdf')
docs = loader.load()
splitter = RecursiveCharacterTextSplitter(chunk_size=1000)
chunks = splitter.split_documents(docs)

# Create embeddings
embeddings = OpenAIEmbeddings()
```

### ReAct Agent with Tools
```python
from langchain_openai import ChatOpenAI
from langchain.tools import tool

llm = ChatOpenAI(model="gpt-4")

@tool
def my_tool(input: str) -> str:
    """Tool description"""
    return "result"

# Bind tools to agent
```

## Learning Path

1. **Start with LLMs**: Understand API calls and embeddings
2. **Explore RAG**: Learn document retrieval and augmentation techniques
3. **Master Agents**: Implement complex reasoning with ReAct framework
4. **Combine**: Build sophisticated RAG-enhanced agents

## Vector Databases

The project uses ChromaDB for storing and retrieving embeddings:
- `chroma_db/`: Main RAG vector store
- `chroma_db_2/`: Secondary agent vector store
- `chroma_db_semantic/`: Semantic search optimized store

## License

This is an educational project for learning AI/ML concepts.

## Notes

This is a study and experimentation project exploring modern AI techniques with LangChain and OpenAI. The notebooks serve as both documentation and executable tutorials for learning these concepts.
