# Documentation: agents-list.tsx

## File Metadata
- **Path**: `ui/components/agents-list.tsx`
- **Type**: TypeScript (React) source file
- **Size**: 54 lines, ~150 words
- **Purpose**: [Auto-generated - see detailed walkthrough]
- **Language**: TypeScript (React)

## Original Source

```tsx
"use client";

import { Card, CardHeader, CardTitle, CardContent } from "@/components/ui/card";
import { Badge } from "@/components/ui/badge";
import { Bot } from "lucide-react";
import { PanelSection } from "./panel-section";
import type { Agent } from "@/lib/types";

interface AgentsListProps {
  agents: Agent[];
  currentAgent: string;
}

export function AgentsList({ agents, currentAgent }: AgentsListProps) {
  const activeAgent = agents.find((a) => a.name === currentAgent);
  return (
    <PanelSection
      title="Available Agents"
      icon={<Bot className="h-4 w-4 text-blue-600" />}
    >
      <div className="grid grid-cols-3 gap-3">
        {agents.map((agent) => (
          <Card
            key={agent.name}
            className={`bg-white border-gray-200 transition-all ${
              agent.name === currentAgent ||
              activeAgent?.handoffs.includes(agent.name)
                ? ""
                : "opacity-50 filter grayscale cursor-not-allowed pointer-events-none"
            } ${
              agent.name === currentAgent ? "ring-1 ring-blue-500 shadow-md" : ""
            }`}
          >
            <CardHeader className="p-3 pb-1">
              <CardTitle className="text-sm flex items-center text-zinc-900">
                {agent.name}
              </CardTitle>
            </CardHeader>
            <CardContent className="p-3 pt-1">
              <p className="text-xs font-light text-zinc-500">
                {agent.description}
              </p>
              {agent.name === currentAgent && (
                <Badge className="mt-2 bg-blue-600 hover:bg-blue-700 text-white">
                  Active
                </Badge>
              )}
            </CardContent>
          </Card>
        ))}
      </div>
    </PanelSection>
  );
}
```

## High-Level Overview

This file is part of the **openai-cs-agents-demo** project - an OpenAI Customer Service Agents demonstration.

**File**: `agents-list.tsx`
**Location**: `ui/components/agents-list.tsx`

[Detailed overview would be manually expanded based on file analysis]

## Detailed Walkthrough

[This section would contain line-by-line or section-by-section analysis of the code]

### Key Components


#### Interfaces
- `AgentsListProps`: [Description needed]

#### Components
- `AgentsList`: [Description needed]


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
**Estimated Reading Time**: 0 minutes (based on 150 words)
