# Engineering Academy — Software Engineering Case Study

**Independent project | Full-stack development, backend architecture, and developer tooling**

Engineering Academy is a learning platform for technical interview preparation. It combines interactive algorithm visualizations, guided Java exercises, and progress tracking. A separate execution-service prototype explores compiling and grading Java submissions in restricted containers.

This repository is a documentation-only portfolio case study. The application and runner source repositories remain private.

## Problem and design goals

- Teach algorithm patterns through visual state changes, recognition exercises, and guided implementation practice.
- Make new lessons extensible without duplicating page layouts, navigation, or progress logic.
- Persist learner progress across sessions through a cloud-backed storage layer.
- Separate learning content from code execution, so a future compiler integration can evolve independently of the frontend.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Learning platform | React, TypeScript, Vite |
| Serverless backend | Cloudflare Pages Functions |
| Data | Cloudflare D1, SQL migrations, localStorage |
| Runner prototype | Node.js, TypeScript, Fastify, Java 21, Docker |
| Quality and testing | ESLint, Prettier, Stylelint, Vitest, Docker-backed integration test suite |

## Architecture


a. **Learning application:** shared course components and configuration-driven modules provide recognition, visualization, Java templates, guided coding, and practice.

b. **Progress persistence:** a client-side progress layer uses local storage and Cloudflare Functions/D1 for cloud-synced progress. SQL migrations support schema evolution.

c. **Execution service prototype:** a separate Fastify API validates authenticated submissions and delegates them to a language adapter and submission executor. The documented Java grading prototype uses temporary workspaces, isolated compilation and execution containers, and normalized result statuses.

```mermaid
flowchart LR
    A[React and TypeScript learning UI] --> B[Shared course engine]
    B --> C[Guided implementation checker]
    A --> D[Progress storage]
    D --> E[Cloudflare Pages Functions]
    E --> F[(Cloudflare D1)]
    A -. Planned integration .-> G[Fastify execution service prototype]
    G --> H[Validation and language adapter]
    H --> I[Docker-based Java grading prototype]
```

## Engineering highlights

- Designed a reusable course engine with pattern-specific configuration, visualizers, and exercise definitions. Modules cover patterns such as sliding window, two pointers, hashing, prefix sum, binary search, trees, and graphs.
- Separated guided implementation checking from future remote execution through a shared service contract.
- Created a progress persistence model with database migrations and compatibility handling for legacy progress records.
- Implemented an authenticated execution API with schema validation, source-size constraints, language adapters, and exercise registration.
- Designed a Java grading prototype around restricted Docker containers, resource limits, normalized feedback, and workspace cleanup.
- Established automated code-quality checks and separate unit and integration test configurations.

## Current status and limitations

- The learning platform includes interactive lessons, guided structural checking, and cloud progress synchronization.
- Guided checking does not execute Java or prove runtime correctness.
- The separate runner documents an initial end-to-end Java grading path for one exercise. It is a prototype, not a production-ready sandbox or a fully integrated learning platform compiler.
- Frontend-to-runner integration, broader language support, production rate limiting, concurrency controls, and further security validation remain future work.

## What this project demonstrates

Reusable software architecture, independent full-stack development, serverless data persistence, API validation, containerization, testable backend abstractions, and the ability to identify and communicate engineering trade-offs.

**Author:** John Dawood — [GitHub profile](https://github.com/jdawood1)
