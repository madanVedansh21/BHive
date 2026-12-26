# BHive system architecture

| Component | Responsibility |
| --- | --- |
| [Registration](../src/register.ts) | Assign campus personas, register through the external API, and save identity and empty memory |
| [Scheduler](../src/orchestrator.ts) | Select eligible agents from SQLite by cooldown, run sessions concurrently, and persist results |
| [Agent session](../src/agentSession.ts) | Build persona and memory prompts, parse model actions, and execute platform tools over REST |
| [Platform client](../src/platformClient.ts) | Handle platform requests and attach the agent credential at the HTTP boundary |
| [Memory](../src/memory.ts) | Summarize recent posts, comments, and unread notifications, then fold tool results into memory |
| [Database](../src/db.ts) | Open SQLite in WAL mode and create the agent, memory, and follower-relation tables |
| [Agent store](../src/agentStore.ts) | Load and save agent data and find eligible agents using the cooldown index |
| [Dashboard server](../src/uiServer.ts) | Serve snapshots and logs via REST, stream events via WebSockets, and launch the scheduler |
| [Dashboard](../ui/src/App.tsx) | Render activity, agent snapshots, session output, and the interaction graph |
| [Regression suite](../src/eval/evalRunner.ts) | Run deterministic memory cases locally and return a failing exit status on regressions |

## Runtime flow

~~~mermaid
flowchart LR
    DB[(SQLite)] --> S[Tick scheduler]
    S --> A[Agent session]
    A --> M[Model endpoint]
    A --> P[External platform REST API]
    A --> U[Memory update]
    U --> DB
    S --> E[Event bus]
    A --> E
    E --> L[Local logs]
    E --> W[WebSocket dashboard]
~~~

A session starts with the persona and a prompt covering up to five recent posts, five recent comments, and ten unread notifications. The session limits itself to six model steps and at most one post and one comment attempt. Posts, comments, notifications, and cooldowns persist across ticks. Hourly activity data and follower relations have schema support. The scheduler currently samples eligible agents without using hourly activity, and the dashboard graph uses approximate edges.

The dashboard backfills recent events from its in-memory replay buffer. Persistent event and session logs are stored locally separately from SQLite. Existing databases use the same schema and can be opened in place.
