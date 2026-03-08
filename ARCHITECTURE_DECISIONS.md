# Architecture Decision Records (ADR)

This file documents the key architecture decisions for the AI Second Brain Platform.

The purpose of this file is to ensure that AI builders and human contributors understand the reasoning behind major design choices and do not unintentionally redesign core components.

---

# ADR-001
## System Architecture: Multi-Agent AI System

Status: Accepted

Decision:

The platform is designed as a multi-agent system instead of a single monolithic AI.

Agents include:

- Research Agent
- Learning Agent
- Question Generator
- Idea Synthesizer
- Curriculum Builder
- Thinking Engine
- Planning Engine

Reason:

Different cognitive tasks require different reasoning styles and prompt strategies.

Separating responsibilities improves:

- modularity
- reasoning clarity
- extensibility

Consequences:

New agents can be added without modifying existing agents.

---

# ADR-002
## Knowledge Storage: Neo4j Knowledge Graph

Status: Accepted

Decision:

All structured knowledge will be stored in a Neo4j graph database.

Nodes:

- Domain
- Concept
- Idea
- Resource
- Question
- Insight

Relationships:

- belongs_to
- related_to
- depends_on
- explains
- inspired_by

Reason:

Knowledge graphs are better suited for representing relationships between ideas compared to relational databases.

They allow:

- concept linking
- knowledge traversal
- insight discovery

Consequences:

All knowledge must be stored using graph schemas defined in SCHEMA_REGISTRY.yaml.

---

# ADR-003
## Backend Framework: FastAPI

Status: Accepted

Decision:

The backend API layer uses FastAPI.

Reason:

FastAPI provides:

- high performance
- async support
- automatic OpenAPI documentation
- easy schema validation

Consequences:

All API routes must follow FastAPI conventions.

---

# ADR-004
## Frontend Framework: React

Status: Accepted

Decision:

The user interface will be built using React.

Reason:

React provides:

- component architecture
- large ecosystem
- compatibility with visualization libraries

Consequences:

Frontend must follow React component architecture.

---

# ADR-005
## Visualization: Graph Explorer

Status: Accepted

Decision:

The knowledge graph will be visualized using a graph visualization library.

Options include:

- React Force Graph
- D3.js

Reason:

Users need a visual interface to explore concept relationships.

---

# ADR-006
## AI Service Integration

Status: Accepted

Decision:

External AI models will be accessed through service wrappers.

Services include:

- Gemini
- NotebookLM

Reason:

Service wrappers allow the platform to switch models easily without changing agent code.

---

# ADR-007
## Autonomous AI Development System

Status: Accepted

Decision:

The platform will be developed using an AI task graph and state registry.

Core files:

- AI_BUILD_GRAPH.yaml
- AI_STATE_REGISTRY.yaml
- TASK_EXECUTION_PROTOCOL.yaml

Reason:

This enables multiple AI builders to collaborate safely and prevents duplicate work.

---

# ADR-008
## Configuration Strategy

Status: Accepted

Decision:

System configuration will use YAML files instead of hardcoded values.

Examples:

- SCHEMA_REGISTRY.yaml
- PROMPT_LIBRARY.yaml
- AI_BUILD_GRAPH.yaml

Reason:

YAML provides structured configuration that is easy for both humans and AI to read.

---

# ADR-009
## Testing Strategy

Status: Accepted

Decision:

All modules must include unit tests.

Testing framework:

pytest

Reason:

Ensures AI-generated code maintains system stability.

---

# ADR-010
## Git Workflow

Status: Accepted

Decision:

AI builders generate code and commit messages, but Git commits are performed by the project orchestrator.

Reason:

This prevents unauthorized commits and keeps development costs low.

---

# Rules for Future AI Builders

AI builders must NOT:

- change database type
- replace FastAPI
- replace React
- modify core architecture files
- change graph schema without explicit instruction

AI builders may:

- add new agents
- add API routes
- extend frontend features
- improve performance