# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A RAG (Retrieval-Augmented Generation) chatbot system for querying course materials. Uses ChromaDB for semantic search, Anthropic's Claude API for response generation, and FastAPI for the backend with a vanilla JS frontend.

**Package Manager: This project uses `uv` exclusively for all dependency management. Never use `pip` directly.**

## Setup and Running

**Prerequisites:**
- Python 3.13+
- uv package manager
- Anthropic API key in `.env` file (copy from `.env.example`)

**⚠️ CRITICAL: Always use `uv` to manage ALL dependencies and run commands. Do NOT use `pip` directly.**

**Install dependencies:**
```bash
uv sync
```

**Run the application:**
```bash
./run.sh
# or manually:
cd backend && uv run uvicorn app:app --reload --port 8000
```

**Run any Python script or command:**
```bash
uv run python script.py
uv run <command>
```

App serves at `http://localhost:8000` (both API and frontend).

## Dependency Management with uv

This project uses **uv** exclusively for all dependency management. Dependencies are defined in `pyproject.toml`.

**All dependency operations MUST use uv:**
```bash
# Install/sync all dependencies
uv sync

# Add a new dependency
uv add package-name
uv add package-name==1.0.0           # Specific version
uv add --dev package-name            # Dev dependency

# Remove a dependency
uv remove package-name

# Update dependencies
uv sync --upgrade

# Run Python or any command in the uv environment
uv run python script.py
uv run uvicorn app:app --reload
uv run pytest
```

**DO NOT:**
- Use `pip install` directly
- Manually edit `pyproject.toml` dependencies (use `uv add` instead)
- Use `pip freeze > requirements.txt`
- Mix pip and uv in the same project

All dependencies will be managed in `pyproject.toml` and locked in `uv.lock`.

## Architecture

### Core RAG Pipeline

The system follows a tool-based RAG architecture where Claude uses a search tool instead of having context pre-injected:

```
User Query → RAGSystem.query()
           ↓
    AIGenerator with CourseSearchTool
           ↓
    Claude decides to use search_course_content tool
           ↓
    VectorStore.search() (semantic search in ChromaDB)
           ↓
    Tool results returned to Claude
           ↓
    Claude synthesizes final answer
```

**Key difference from traditional RAG:** Instead of retrieving context and injecting it into the prompt, Claude has access to a `search_course_content` tool that it calls when needed. This allows Claude to determine when to search vs. answer from general knowledge.

### Component Interactions

**RAGSystem** (`rag_system.py`) - Central orchestrator:
- Owns all core components (DocumentProcessor, VectorStore, AIGenerator, SessionManager, ToolManager)
- `query()` method coordinates tool-based responses
- `add_course_document()` and `add_course_folder()` handle document ingestion
- Manages deduplication by checking existing course titles before adding

**VectorStore** (`vector_store.py`) - Dual-collection ChromaDB interface:
- **Two collections:**
  - `course_catalog`: Stores course metadata (title, instructor, lessons JSON)
  - `course_content`: Stores chunked course content with metadata
- `search()` method is the unified interface that:
  1. Resolves fuzzy course names via semantic search in catalog
  2. Builds ChromaDB filters for course/lesson filtering
  3. Searches content collection
- Uses sentence-transformers (all-MiniLM-L6-v2) for embeddings
- Course titles serve as unique IDs in both collections

**DocumentProcessor** (`document_processor.py`) - Document parsing and chunking:
- Expects specific format: Course metadata (3 lines) → Lessons with markers
- `chunk_text()`: Sentence-aware chunking (800 chars, 100 overlap) to preserve context across boundaries
- Adds contextual prefixes to chunks: `"Course {title} Lesson {N} content: {chunk}"`
- Returns `(Course, List[CourseChunk])` tuple

**AIGenerator** (`ai_generator.py`) - Claude API interface:
- Static system prompt optimized for tool-based RAG
- Supports tool calling (agentic loop): Claude → Tool Use → Tool Execution → Claude
- `_handle_tool_execution()`: Manages multi-turn tool conversations
- Conversation history injected into system prompt when available
- Temperature=0 for consistent responses

**ToolManager & CourseSearchTool** (`search_tools.py`) - Tool abstraction:
- `CourseSearchTool`: Implements the `search_course_content` tool that Claude calls
- Tracks `last_sources` for UI display (course + lesson attribution)
- `ToolManager`: Registry pattern for tools, handles execution by name
- Extensible: New tools just need to implement `Tool` abstract class

**SessionManager** (`session_manager.py`) - Conversation state:
- Maintains per-session message history (default: last 2 exchanges = 4 messages)
- Rolling window: Old messages dropped when limit exceeded
- History formatted as text and appended to system prompt

### Data Flow

**Document Ingestion:**
```
docs/*.txt → DocumentProcessor.process_course_document()
           → (Course, CourseChunks[])
           → VectorStore.add_course_metadata() (catalog collection)
           → VectorStore.add_course_content() (content collection)
           → ChromaDB persisted to ./chroma_db
```

**Query Processing:**
```
User query → RAGSystem.query(query, session_id)
           → AIGenerator.generate_response(query, history, tools)
           → Claude API call with tools=[search_course_content]
           → Claude returns tool_use stop reason
           → ToolManager.execute_tool("search_course_content", ...)
           → VectorStore.search(query, course_name?, lesson_number?)
           → Results formatted with course/lesson headers
           → Second Claude API call with tool results
           → Final answer synthesized
           → SessionManager.add_exchange() updates history
```

## Configuration

All settings in `backend/config.py`:
- `ANTHROPIC_MODEL`: `claude-sonnet-4-20250514`
- `EMBEDDING_MODEL`: `all-MiniLM-L6-v2`
- `CHUNK_SIZE`: 800 characters
- `CHUNK_OVERLAP`: 100 characters (prevents context loss)
- `MAX_RESULTS`: 5 search results
- `MAX_HISTORY`: 2 conversation exchanges (4 messages)
- `CHROMA_PATH`: `./chroma_db`

## Document Format

Course files must follow this structure:

```
Course Title: [title]
Course Link: [url]
Course Instructor: [name]

Lesson 0: [lesson title]
Lesson Link: [lesson url]
[lesson content...]

Lesson 1: [lesson title]
Lesson Link: [lesson url]
[lesson content...]
```

- First 3 lines are metadata (parsed via regex)
- Lesson markers: `Lesson N: Title` where N is integer
- Optional lesson links on next line after marker
- Content between lesson markers becomes lesson text

## API Endpoints

**POST `/api/query`**
- Request: `{query: str, session_id?: str}`
- Response: `{answer: str, sources: [str], session_id: str}`
- Creates session if not provided
- Sources extracted from tool's `last_sources` tracking

**GET `/api/courses`**
- Response: `{total_courses: int, course_titles: [str]}`
- Queries vector store for catalog stats

**Startup event:**
- Auto-loads documents from `../docs` folder
- Skips duplicates (checks existing titles)
- Pass `clear_existing=True` to `add_course_folder()` for full rebuild

## Frontend

Located in `frontend/` directory:
- `index.html`: Chat interface with sidebar (course stats, suggested questions)
- `script.js`: Handles API calls, markdown rendering (uses marked.js), session management
- `style.css`: Styling
- Served by FastAPI as static files at root path

## Key Design Decisions

1. **Tool-based RAG vs. Context Injection**: Claude autonomously decides when to search instead of always retrieving context. Enables general knowledge + course-specific answers in same system.

2. **Dual ChromaDB Collections**: Separates catalog (for course name resolution) from content (for actual search). Allows fuzzy course name matching.

3. **Sentence-aware Chunking with Overlap**: Preserves semantic units and prevents information loss at boundaries.

4. **Contextual Chunk Prefixes**: Each chunk knows its course + lesson, improving retrieval relevance.

5. **Sessions Track History**: Enables multi-turn conversations but limits history to prevent token bloat.

6. **Deduplication on Load**: Checks existing titles before processing to support incremental document additions.

## Common Patterns

**Package management (ALWAYS use uv, never pip):**
```bash
uv sync                           # Install/sync dependencies from pyproject.toml
uv add <package>                  # Add new package
uv remove <package>               # Remove package
uv run <command>                  # Run command in uv environment
uv run python -m pytest           # Run tests
```

**Adding new documents:**
```python
rag_system.add_course_document(file_path)  # Single file
rag_system.add_course_folder(folder_path)  # Whole folder
rag_system.add_course_folder(folder_path, clear_existing=True)  # Rebuild
```

**Adding new tools:**
```python
# 1. Create tool class implementing Tool abstract class
class MyTool(Tool):
    def get_tool_definition(self) -> Dict[str, Any]:
        return {"name": "...", "description": "...", "input_schema": {...}}

    def execute(self, **kwargs) -> str:
        # Tool logic here
        pass

# 2. Register in RAGSystem.__init__
my_tool = MyTool(dependencies)
self.tool_manager.register_tool(my_tool)
```

**Modifying system prompt:**
- Edit `AIGenerator.SYSTEM_PROMPT` class variable
- Prompt instructs Claude on tool usage patterns and response style

**Changing chunking strategy:**
- Modify `DocumentProcessor.chunk_text()` method
- Current: Sentence-based with overlap
- Alternative: Fixed-size, paragraph-based, semantic sections

## ChromaDB Persistence

- Data persists in `./chroma_db` directory
- Collections survive restarts
- Clear via `VectorStore.clear_all_data()` or delete directory
- On Windows, may see resource_tracker warnings (suppressed in app.py:1-2)
