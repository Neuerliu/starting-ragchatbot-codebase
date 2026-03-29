# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A **Course Materials RAG System** — a Retrieval-Augmented Generation application that answers questions about course materials using ChromaDB vector search and Anthropic Claude.

## Commands

**IMPORTANT: Use `uv` for ALL dependency and package management. Never use pip.**

```bash
# Install dependencies
uv sync

# Add a new dependency
uv add <package>

# Remove a dependency
uv remove <package>

# Run any Python script or server
uv run uvicorn backend.app:app --reload --port 8000

# Access points
# Web UI: http://localhost:8000
# API docs: http://localhost:8000/docs
```

## Architecture

### Request Flow

```
Frontend (HTML/JS) → FastAPI /api/query → RAGSystem.query()
                                                │
                        ┌───────────────────────┼───────────────────────┐
                        ▼                       ▼                       ▼
               AIGenerator            SessionManager              ToolManager
               .generate_response()   .get_conversation_history()  .execute_tool()
                        │                                               │
                        │ (if tool_use)                                 ▼
                        │                                        CourseSearchTool
                        │                                        .execute()
                        ▼                                                │
               Claude API (二次调用)                                     ▼
                                                              VectorStore.search()
                                                                    │
                                                                    ▼
                                                              ChromaDB
```

### Key Components

- **RAGSystem** (`backend/rag_system.py`) — Core orchestrator, coordinates document processing, vector storage, AI generation, and session management
- **AIGenerator** (`backend/ai_generator.py`) — Wraps Anthropic Claude API with tool-use support; uses `stop_reason == "tool_use"` pattern for tool execution
- **ToolManager** (`backend/search_tools.py`) — Manages tool registry and execution; `CourseSearchTool` performs vector similarity search via ChromaDB
- **VectorStore** (`backend/vector_store.py`) — ChromaDB wrapper with two collections: `course_catalog` (course metadata) and `course_content` (chunked content)
- **DocumentProcessor** (`backend/document_processor.py`) — Parses PDF/DOCX/TXT course documents into chunks

### Tool-use RAG Pattern

The AI decides whether to call `search_course_content` tool. If yes:
1. First API call returns `stop_reason: "tool_use"`
2. `AIGenerator._handle_tool_execution()` executes the tool via ToolManager
3. Second API call sends tool results back to Claude for final answer

## Configuration

Environment variables (in `.env`):
- `ANTHROPIC_API_KEY` — Required for Claude API access
- `CHROMA_PATH`, `EMBEDDING_MODEL`, `MAX_RESULTS` — See `backend/config.py`

## Data Model

- **Course** → contains multiple **Lesson** objects
- **CourseChunk** → individual chunk with `course_title`, `lesson_number`, `chunk_index`
- ChromaDB stores: `course_catalog` (by title as ID) and `course_content` (by `{title}_{chunk_index}` as ID)
