# Python Backend - Technical Documentation

## Overview

The Python backend implements a sophisticated multi-agent system for airline customer service using the OpenAI Agents SDK and FastAPI.

## Core Architecture

### Agent System Design

The backend uses a **multi-agent orchestration pattern** where specialized agents handle different customer service tasks:

1. **Triage Agent** - Routes customer requests to appropriate specialists
2. **FAQ Agent** - Answers common questions
3. **Seat Booking Agent** - Handles seat changes
4. **Flight Status Agent** - Provides flight information
5. **Cancellation Agent** - Processes flight cancellations

### Agent Handoffs

Agents can hand off conversations to other agents:
```
User → Triage → [FAQ | Seat Booking | Flight Status | Cancellation]
                     ↓         ↓            ↓             ↓
                 Triage ←──────┴────────────┴─────────────┘
```

## Key Technologies

### FastAPI Framework
- **Async Support**: Efficient handling of concurrent requests
- **CORS**: Configured for frontend communication
- **Pydantic Models**: Type-safe request/response validation

### OpenAI Agents SDK
- **Agent Class**: Defines agents with instructions, tools, and guardrails
- **Runner**: Executes agent logic and manages state
- **Context**: Shared state across agent interactions

### State Management
- **In-Memory Store**: ConversationStore for demo purposes
- **Conversation ID**: Tracks individual customer sessions
- **Context Persistence**: AirlineAgentContext for flight/seat data

## Agent Implementation Details

### Context Structure
```python
class AirlineAgentContext(BaseModel):
    passenger_name: str | None
    confirmation_number: str | None
    seat_number: str | None
    flight_number: str | None
    account_number: str | None
```

### Tools (Function Calling)
- **faq_lookup_tool**: Searches FAQ database
- **update_seat**: Changes seat assignment
- **flight_status_tool**: Retrieves flight status
- **display_seat_map**: Triggers UI seat selector
- **cancel_flight**: Cancels customer's flight

### Guardrails (Safety)
- **Relevance Guardrail**: Ensures queries relate to airline topics
- **Jailbreak Guardrail**: Detects prompt injection attempts

## API Design

### POST /chat Endpoint

**Request**:
```json
{
  "conversation_id": "abc123",
  "message": "I want to change my seat"
}
```

**Response**:
```json
{
  "conversation_id": "abc123",
  "current_agent": "Seat Booking Agent",
  "messages": [...],
  "events": [...],
  "context": {...},
  "agents": [...],
  "guardrails": [...]
}
```

### Response Components

1. **Messages**: User-facing text from agents
2. **Events**: Internal agent operations (handoffs, tool calls, context updates)
3. **Context**: Current conversation state
4. **Agents**: Available agents and their status
5. **Guardrails**: Safety check results

## Event Types

- **message**: Agent text output
- **handoff**: Agent-to-agent transfer
- **tool_call**: Function invocation
- **tool_output**: Function result
- **context_update**: State modification

## Security & Safety

### Guardrail Implementation
- Uses separate LLM agents to evaluate safety
- Throws `InputGuardrailTripwireTriggered` on violations
- Returns friendly refusal message to user

### Conversation Isolation
- Each conversation has unique ID
- Context not shared between conversations
- State stored per conversation

## Scalability Considerations

### Current Implementation (Demo)
- **In-memory storage**: Not suitable for production
- **No persistence**: Data lost on restart
- **Single process**: No horizontal scaling

### Production Recommendations
- Use Redis or database for conversation storage
- Implement session management
- Add authentication/authorization
- Deploy behind load balancer
- Add rate limiting

## Error Handling

### Guardrail Violations
```python
except InputGuardrailTripwireTriggered as e:
    # Return refusal message
    # Log violation
    # Preserve conversation state
```

### General Exceptions
- FastAPI automatic error responses
- Logging for debugging
- Graceful degradation

## Performance Optimization

### Async/Await
- Non-blocking agent execution
- Concurrent request handling
- Efficient I/O operations

### Context Diff Detection
```python
changes = {k: new_context[k] for k in new_context
           if old_context.get(k) != new_context[k]}
```
Only sends changed context fields to frontend.

## Testing Strategy

### Unit Tests
- Test individual tools
- Test guardrail logic
- Test context management

### Integration Tests
- Test agent handoffs
- Test full conversation flows
- Test error scenarios

### Demo Flows (See README)
- Seat change → Flight status → FAQ
- Cancellation → Guardrail triggers

## Dependencies

- **openai-agents**: Core SDK for agent orchestration
- **pydantic**: Data validation
- **fastapi**: Web framework
- **uvicorn**: ASGI server

See [requirements.txt](./requirements.txt_docs.md) for complete list.

## Configuration

### CORS
```python
allow_origins=["http://localhost:3000"]
```
Configured for local development. Adjust for production.

### Model Selection
- **Agents**: `gpt-4.1`
- **Guardrails**: `gpt-4.1-mini` (faster, cheaper)

## Code Organization

### api.py
- FastAPI app setup
- Endpoint definitions
- State management
- Response formatting

### main.py
- Agent definitions
- Tool implementations
- Guardrail logic
- Context schema

---

**Last Updated**: 2025-11-18
**Directory**: python-backend/
