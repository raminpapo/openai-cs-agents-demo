# UI - Technical Documentation

## Overview

The UI is a modern Next.js 15 application providing a split-view interface for airline customer service demonstrations.

## Architecture Pattern

### Dual-View Design
- **Left Panel (3/5 width)**: Agent monitoring and orchestration
- **Right Panel (2/5 width)**: Customer-facing chat interface

This design enables:
- Real-time observation of agent behavior
- Debugging and demonstration
- Educational visualization of AI orchestration

## Component Hierarchy

```
page.tsx (State Container)
├── AgentPanel
│   ├── AgentsList (agent cards)
│   ├── Guardrails (safety checks)
│   ├── ConversationContext (state display)
│   └── RunnerOutput (event log)
└── Chat
    ├── Messages (chat history)
    ├── SeatMap (interactive selector)
    └── Input (text area + send button)
```

## State Management Strategy

### Top-Level State (page.tsx)
```typescript
const [messages, setMessages] = useState<Message[]>([]);
const [events, setEvents] = useState<AgentEvent[]>([]);
const [agents, setAgents] = useState<Agent[]>([]);
const [currentAgent, setCurrentAgent] = useState<string>("");
const [guardrails, setGuardrails] = useState<GuardrailCheck[]>([]);
const [context, setContext] = useState<Record<string, any>>({});
const [conversationId, setConversationId] = useState<string | null>(null);
const [isLoading, setIsLoading] = useState(false);
```

### State Flow
1. User sends message
2. API call to backend
3. Response updates all state
4. React re-renders affected components

## Key Features

### Auto-Scrolling
Messages automatically scroll to bottom on new messages or loading state changes.

### Seat Selection
- Triggered by special "DISPLAY_SEAT_MAP" message from backend
- Interactive grid with occupied/available/exit row states
- Click to select, auto-sends message back to agent

### Agent Status Visualization
- Active agent highlighted with ring
- Inactive agents (not in handoff chain) greyed out
- Tools and guardrails listed per agent

### Guardrail Feedback
- Real-time pass/fail indicators
- Green (passed) / Red (failed) badges
- Reasoning displayed for failures

### Event Timeline
- Chronological log of agent operations
- Tool calls with arguments
- Handoffs with source/target
- Context updates with diffs

## Styling System

### Tailwind CSS Configuration
- Custom color palette (blue primary theme)
- Dark mode support (configured but not activated)
- Responsive breakpoints (sm, md, lg, xl, 2xl)
- Custom animations

### Component Styling
- **shadcn/ui**: Headless components with Tailwind
- **Radix UI**: Accessible primitives (scroll areas, slots)
- **CVA**: Class variance authority for component variants

## API Integration

### Proxy Setup (next.config.mjs)
```javascript
rewrites: [
  { source: "/chat", destination: "http://127.0.0.1:8000/chat" }
]
```
Next.js proxies `/chat` requests to Python backend, avoiding CORS in development.

### API Helper (lib/api.ts)
```typescript
export async function callChatAPI(message: string, conversationId: string) {
  const res = await fetch("/chat", {
    method: "POST",
    body: JSON.stringify({ conversation_id: conversationId, message }),
  });
  return res.json();
}
```

## TypeScript Type Safety

All data structures strictly typed:
- Message, Agent, AgentEvent, GuardrailCheck interfaces
- Type-safe API responses
- No `any` types in component props

## Performance Optimizations

### React Optimization
- `useCallback` for event handlers (prevents re-renders)
- `useMemo` would be added for expensive computations
- Functional state updates (`prev => [...prev, new]`)

### Bundle Optimization
- Next.js automatic code splitting
- Tree shaking for unused exports
- Component-level imports

## Development Scripts

### package.json
- `dev`: Runs both frontend and backend concurrently
- `dev:next`: Frontend only
- `dev:server`: Backend only
- `build`: Production build
- `lint`: ESLint checks

## Responsive Design

### Breakpoints
- Mobile: Single column (would need adjustment)
- Tablet: Adjusted panel widths
- Desktop: 3/5 and 2/5 split

### Current Limitations
- Optimized for desktop viewing
- Mobile experience could be improved with stacked panels

## Accessibility

### Provided by shadcn/ui and Radix
- Keyboard navigation
- ARIA labels
- Focus management
- Screen reader support

### Areas for Improvement
- Skip links
- Announced messages
- Better focus indicators

## Security Considerations

### XSS Prevention
- React auto-escapes content
- ReactMarkdown used for message rendering (sanitized)

### CORS
Backend restricts to `localhost:3000` in development. Must be configured for production.

## Deployment Considerations

### Environment Variables
- Backend URL (currently hardcoded)
- Should use `NEXT_PUBLIC_API_URL`

### Production Build
```bash
npm run build
npm start
```

### Hosting Options
- Vercel (recommended for Next.js)
- AWS Amplify
- Docker container

---

**Last Updated**: 2025-11-18
**Directory**: ui/
