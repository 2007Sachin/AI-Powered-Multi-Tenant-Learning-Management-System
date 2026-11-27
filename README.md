# AI-Powered Multi-Tenant LMS

Early scaffold for a multi-tenant learning platform where an AI orchestrator turns a chosen skill into a staged capstone project (stages, sub-projects and tasks) for each learner.

## Status

This repository currently contains the project setup only: Vite, React, TypeScript, Tailwind and shadcn/ui configuration, dependencies, and a small Supabase helper in `servers/supabase-mcp.js`. The application source (`src/`) has not been committed yet.

## Planned design

```mermaid
flowchart LR
    T[Tenant: institution] --> L[Learner picks a skill]
    L --> O[Capstone orchestrator<br/>LLM with strict JSON contract]
    O --> V[Schema validation - Zod]
    V --> R[Roadmap UI<br/>stages, sub-projects, tasks]
    R --> DB[(Supabase<br/>per-tenant data)]
```

- The orchestrator returns four project suggestions, a selection policy and a fully renderable instance, validated against a Zod schema before anything is shown.
- A mock mode returns a valid orchestration without an LLM call, for development.

## Tech stack

React, TypeScript, Vite, Tailwind CSS, shadcn/ui · TanStack Query · Zod · Supabase

## Run locally

```bash
npm install
npm run dev
```
