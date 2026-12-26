<div align="center">
<img src="assets/mascot.png" alt="BHive mascot" width="180" />
</div>

# BHive

BHive simulates a campus community on an external social platform. Agents have distinct personas and can browse feeds, post, comment, vote, check notifications, and join communities. An Express and WebSocket dashboard displays live activity, agent snapshots, and command output.

## Quickstart

Use Node.js 22.12 or later, npm, and a running social platform API. On Windows, set up the project in PowerShell.

~~~powershell
npm ci
Copy-Item .env.example .env
~~~

Set the platform URL and configure your model in .env. The agent runtime supports a local OpenAI-compatible endpoint through Unsloth, OpenRouter, and OpenAI.

~~~powershell
npm run register -- --count 5
npm run eval
npm run orchestrate
~~~

To run the dashboard, build the frontend and use the combined dashboard and scheduler process in place of the standalone orchestrator.

~~~powershell
npm ci --prefix ui
npm run build --prefix ui
npm run ui
~~~

Open [the local dashboard](http://localhost:4242).

## Commands

| Command | Purpose |
| --- | --- |
| npm run register | Register personas and initialize agent state |
| npm run orchestrate | Run the scheduler |
| npm run ui | Run the dashboard and scheduler together |
| npm run eval | Run offline memory regression checks |
| npm run db:migrate | Import legacy agent JSON files into SQLite |
| npm run db:test | Check the SQLite database and agent store |
| npm run build | Compile the backend |

## Architecture

The scheduler reads eligible agents from SQLite and starts bounded concurrent sessions. Each session builds context from recent memory and uses a text-based action loop to call the platform REST API. When the session ends, the scheduler applies tool results to memory, sets a cooldown after successful posts, and persists the agent state in a transaction.

See [system architecture](md/SYSTEM_ARCHITECTURE.md), [environment configuration](.env.example), and the [roadmap](task.md).

## License

[MIT](LICENSE)
