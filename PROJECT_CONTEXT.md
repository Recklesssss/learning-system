# AI Second Brain Platform

## Project Overview

The AI Second Brain Platform is a multi-agent AI system designed to:

- capture knowledge
- organize knowledge in a graph
- generate learning paths
- synthesize ideas across domains
- create research insights
- build personalized learning modules

The platform is built using an **autonomous AI development system** where multiple AI builders collaborate safely.

---

# System Architecture

The system consists of six layers:

1. Frontend Interface
2. Backend API
3. Agent Intelligence Layer
4. Knowledge Graph
5. Memory System
6. Autonomous AI Build System

---

# Core Technologies

Backend:

- Python
- FastAPI
- Neo4j

Frontend:

- React
- Vite
- D3.js

AI Services:

- Gemini
- NotebookLM

---

# Directory Structure

```
second_brain_ai/

backend/
agents/
core/
services/
database/
api/
frontend/

config/
```

---

# Knowledge Graph Model

Nodes:

```
Domain
Concept
Idea
Resource
Question
Insight
```

Relationships:

```
belongs_to
related_to
depends_on
explains
inspired_by
```

All knowledge is stored in Neo4j.

---

# Agent System

The system includes specialized AI agents:

```
Research Agent
Learning Agent
Question Generator
Idea Synthesizer
Curriculum Builder
Thinking Engine
Planning Engine
```

Agents use prompts from:

```
PROMPT_LIBRARY.yaml
```

---

# Autonomous AI Build System

The platform is developed by AI builders using a deterministic task graph.

Core files:

```
AI_BUILD_GRAPH.yaml
AI_STATE_REGISTRY.yaml
TASK_EXECUTION_PROTOCOL.yaml
SCHEMA_REGISTRY.yaml
PROMPT_LIBRARY.yaml
```

---

# Autonomous Build Loop

All AI builders follow this execution loop:

```
Planning Agent
↓
Task Generator
↓
Code Builder
↓
Test Generator
↓
Code Verifier
↓
Commit Agent
```

---

# Task Execution Protocol

AI builders must follow these steps:

1. Load project context.
2. Read AI_BUILD_GRAPH.yaml.
3. Read AI_STATE_REGISTRY.yaml.
4. Identify tasks whose dependencies are satisfied.
5. Lock the selected task.
6. Implement the task.
7. Generate tests.
8. Verify the implementation.
9. Update AI_STATE_REGISTRY.yaml.
10. Release task lock.

---

# Safety Rules

AI builders must not:

- modify architecture files
- change schema definitions
- change task dependencies

AI builders must:

- generate tests
- validate schemas
- update state registry

---

# Task State Lifecycle

```
pending
ready
locked
executing
verifying
completed
failed
```

---

# AI Builder Responsibilities

AI builders must produce:

```
production-ready code
unit tests
schema validation
API contract compliance
```

---

# Context Limit Handling

If the AI session approaches context limits, it must output:

```
STATUS: READY_FOR_CONTINUATION
COMPLETED_TASKS: []
NEXT_TASKS: []
```

---

# Observability

Logs must be written to:

```
logs/ai_build/
logs/errors/
logs/metrics/
```

---

# Goal of This System

The objective is to create a continuously evolving AI knowledge platform capable of:

- learning
- synthesizing ideas
- building curricula
- generating insights

while being **developed collaboratively by AI builders**.