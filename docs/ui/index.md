# UI Directory Documentation Index

## Overview

The `ui` directory contains a Next.js 15 React application that provides the customer-facing chat interface and internal agent visualization for the airline customer service demo.

## Directory Structure

### Application Core
- [app/](./app/index.md) - Next.js app directory
  - [globals.css](./app/globals.css_docs.md) - Global styles and Tailwind configuration
  - [layout.tsx](./app/layout.tsx_docs.md) - Root layout with metadata
  - [page.tsx](./app/page.tsx_docs.md) - Main page component with state management

### Components
- [components/](./components/index.md) - React components
  - [Chat.tsx](./components/Chat.tsx_docs.md) - Customer chat interface
  - [agent-panel.tsx](./components/agent-panel.tsx_docs.md) - Agent orchestration view
  - [agents-list.tsx](./components/agents-list.tsx_docs.md) - Agent grid display
  - [conversation-context.tsx](./components/conversation-context.tsx_docs.md) - Context state display
  - [guardrails.tsx](./components/guardrails.tsx_docs.md) - Guardrail status indicators
  - [panel-section.tsx](./components/panel-section.tsx_docs.md) - Collapsible section wrapper
  - [runner-output.tsx](./components/runner-output.tsx_docs.md) - Agent event log
  - [seat-map.tsx](./components/seat-map.tsx_docs.md) - Interactive seat selector

### UI Components (shadcn/ui)
- [components/ui/](./components/ui/index.md) - Reusable UI primitives
  - [badge.tsx](./components/ui/badge.tsx_docs.md)
  - [card.tsx](./components/ui/card.tsx_docs.md)
  - [scroll-area.tsx](./components/ui/scroll-area.tsx_docs.md)

### Library Code
- [lib/](./lib/index.md) - Utilities and types
  - [api.ts](./lib/api.ts_docs.md) - Backend API integration
  - [types.ts](./lib/types.ts_docs.md) - TypeScript type definitions
  - [utils.ts](./lib/utils.ts_docs.md) - Utility functions (cn helper)

### Public Assets
- [public/](./public/index.md)
  - [openai_logo.svg](./public/openai_logo.svg_docs.md) - OpenAI logo

### Configuration Files
- [components.json](./components.json_docs.md) - shadcn/ui configuration
- [next-env.d.ts](./next-env.d.ts_docs.md) - Next.js TypeScript declarations
- [next.config.mjs](./next.config.mjs_docs.md) - Next.js configuration with API proxy
- [package.json](./package.json_docs.md) - Dependencies and scripts
- [postcss.config.mjs](./postcss.config.mjs_docs.md) - PostCSS configuration
- [tailwind.config.ts](./tailwind.config.ts_docs.md) - Tailwind CSS configuration
- [tsconfig.json](./tsconfig.json_docs.md) - TypeScript compiler options

## Technology Stack

- **Framework**: Next.js 15 (React 19)
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **UI Library**: shadcn/ui + Radix UI
- **Icons**: Lucide React
- **Animation**: Tailwind Animate

## Architecture

### Two-Panel Layout
1. **Agent View** (left): Internal orchestration visualization
2. **Customer View** (right): Public chat interface

### State Management
- React hooks (useState, useEffect)
- Conversation state in main page component
- Real-time updates from backend API

### API Integration
- Next.js rewrites proxy `/chat` to backend
- Async fetch calls
- Type-safe request/response handling

## Features

### Customer Features
- Chat interface with message history
- Interactive seat map
- Real-time agent responses
- Loading indicators

### Agent Monitoring Features
- Live agent status
- Guardrail check results
- Conversation context display
- Runner event log (handoffs, tool calls, context updates)

---

**Total Files**: 26
**Last Updated**: 2025-11-18
