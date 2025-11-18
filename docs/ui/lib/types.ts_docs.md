# Documentation: types.ts

## File Metadata
- **Path**: `ui/lib/types.ts`
- **Type**: TypeScript source file
- **Size**: 47 lines, ~108 words
- **Purpose**: [Auto-generated - see detailed walkthrough]
- **Language**: TypeScript

## Original Source

```ts
export interface Message {
  id: string
  content: string
  role: "user" | "assistant"
  agent?: string
  timestamp: Date
}

export interface Agent {
  name: string
  description: string
  handoffs: string[]
  tools: string[]
  /** List of input guardrail identifiers for this agent */
  input_guardrails: string[]
}

export type EventType = "message" | "handoff" | "tool_call" | "tool_output" | "context_update"

export interface AgentEvent {
  id: string
  type: EventType
  agent: string
  content: string
  timestamp: Date
  metadata?: {
    source_agent?: string
    target_agent?: string
    tool_name?: string
    tool_args?: Record<string, any>
    tool_result?: any
    context_key?: string
    context_value?: any
    changes?: Record<string, any>
  }
}

export interface GuardrailCheck {
  id: string
  name: string
  input: string
  reasoning: string
  passed: boolean
  timestamp: Date
}


```

## High-Level Overview

This file is part of the **openai-cs-agents-demo** project - an OpenAI Customer Service Agents demonstration.

**File**: `types.ts`
**Location**: `ui/lib/types.ts`

[Detailed overview would be manually expanded based on file analysis]

## Detailed Walkthrough

[This section would contain line-by-line or section-by-section analysis of the code]

### Key Components


#### Interfaces
- `Message`: [Description needed]
- `Agent`: [Description needed]
- `AgentEvent`: [Description needed]
- `GuardrailCheck`: [Description needed]


## Usage Examples

[To be added based on file purpose]

## Related Files

- See [root index](../../index.md) for full file structure
- [Context needed for specific related files]

## Performance & Security Notes

- [Security considerations to be added]
- [Performance notes to be added]

## Testing

[Information about how this file is tested]

---

**Last Updated**: 2025-11-18
**File Version**: Based on commit 46cc3866e839620ab9d835e237dc1884fe6dbf17
**Estimated Reading Time**: 0 minutes (based on 108 words)
