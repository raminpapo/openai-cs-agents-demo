# Python Backend Documentation Index

## Overview

The `python-backend` directory contains the FastAPI backend application that implements the OpenAI Agents SDK for customer service agent orchestration.

## Files in This Directory

### Core Application Files

- [api.py](./api.py_docs.md) - FastAPI application with chat endpoint and agent orchestration
  - [Keywords](./api.py_kw.md)

- [main.py](./main.py_docs.md) - Agent definitions, tools, guardrails, and context management
  - [Keywords](./main.py_kw.md)

### Package Configuration

- [\_\_init\_\_.py](./__init__.py_docs.md) - Package initializer (minimal)
  - [Keywords](./__init__.py_kw.md)

- [requirements.txt](./requirements.txt_docs.md) - Python dependencies (OpenAI Agents SDK, FastAPI, etc.)
  - [Keywords](./requirements.txt_kw.md)

## Architecture

### Technology Stack
- **Framework**: FastAPI (async web framework)
- **AI SDK**: OpenAI Agents Python SDK
- **Validation**: Pydantic models
- **Server**: Uvicorn (ASGI server)

### Key Components

1. **Agents** (main.py)
   - Triage Agent
   - FAQ Agent
   - Seat Booking Agent
   - Flight Status Agent
   - Cancellation Agent

2. **API Layer** (api.py)
   - `/chat` endpoint
   - Conversation state management
   - Event streaming
   - Guardrail integration

3. **Tools** (main.py)
   - FAQ lookup
   - Seat updates
   - Flight status
   - Seat map display

4. **Guardrails** (main.py)
   - Relevance checking
   - Jailbreak detection

## Data Flow

```
User Input → API Endpoint → Current Agent → Tools/Guardrails
                ↓                    ↓
         Conversation Store ← Agent Response
                ↓
         UI Events/Messages
```

## Related Directories

- [../ui/](../ui/index.md) - Frontend that consumes this API
- [../root/](../root/index.md) - Project configuration

## Running the Backend

See [requirements.txt](./requirements.txt_docs.md) for dependency setup and [../root/README.md](../root/README.md_docs.md) for running instructions.

---

**Total Files**: 4
**Last Updated**: 2025-11-18
