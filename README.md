

<div align="center">

# Open Multi-Agent Canvas
   
![CopilotKit-Banner](https://github.com/user-attachments/assets/8167c845-0381-45d9-ad1c-83f995d48290)
</div>


![multi-agent-canvas](https://github.com/user-attachments/assets/5953a5a6-5686-4722-9477-5279b67b3dba)


Open Multi-Agent Canvas, created by [CopilotKit](https://github.com/CopilotKit/CopilotKit) is an open-source multi-agent chat interface that lets you manage multiple agents in one dynamic conversation. It's built with Next.js, LangGraph, and CopilotKit to help with travel planning, research, and general-purpose tasks through MCP servers.

## Existing Agents

Check out these awesome agents (they live in separate repositories). You can run them separately or deploy them on LangSmith:
- [CoAgents Travel Agent](https://github.com/CopilotKit/CopilotKit/tree/main/examples/coagents-travel/agent)
- [CoAgents AI Researcher](https://github.com/CopilotKit/CopilotKit/tree/main/examples/coagents-ai-researcher/agent)

Additionally, this project now includes a built-in MCP (Multi-Channel Protocol) Agent:
- **MCP Agent**: A general-purpose agent capable of handling various tasks through configurable MCP servers.

## Copilot Cloud is required to run this project: 




## Quick Start 🚀

### 1. Prerequisites
Make sure you have:
- [pnpm](https://pnpm.io/installation)
- Python 3.12 and [Poetry](https://python-poetry.org/docs/#installation) (for the agent)

### 2. API Keys
- [Copilot Cloud](https://dashboard.operations.copilotkit.ai)

## Running the Frontend

Rename the `example.env` file in the `frontend` folder to `.env`:

```sh
NEXT_PUBLIC_CPK_PUBLIC_API_KEY=...
```

Install dependencies:

```sh
cd frontend
pnpm i
```



Need a CopilotKit API key? Get one [here](https://dashboard.operations.copilotkit.ai/).

Then, fire up the Next.js project:

```sh
pnpm run build && pnpm run start
```

## MCP Agent Setup

![mcp-demo](./agent/demo/mcp-demo.gif)

The MCP Agent allows you to connect to various MCP-compatible servers:

1. **Configuring Custom MCP Servers**:
   - Click the "MCP Servers" button in the top right of the interface
   - Add servers via the configuration panel:
     - **Standard IO**: Run commands locally (e.g., Python scripts)
     - **SSE**: Connect to external MCP-compatible servers (via Server-Sent Events)

2. **Public MCP Servers**:
   - You can connect to public MCP servers like [mcp.composio.dev](https://mcp.composio.dev/) and [mcp.run](https://www.mcp.run/)

## Running the MCP Agent Backend (Optional)

Rename the `example.env` file in the `agent` folder to `.env`:

```sh
OPENAI_API_KEY=...
LANGSMITH_API_KEY=...
```

If you want to use the included MCP Agent with the built-in math server, use Python 3.12. The `langgraph dev` server needs Python 3.11 or newer.

```sh
cd agent
poetry env use python3.12
poetry install
poetry run langgraph dev --host localhost --port 8123 --no-browser
```

## Running a tunnel

Add another terminal and select Remote Endpoint.
Then select Local Development.
Once this is done, copy the command into your terminal and change the port to match the LangGraph server `8123`
![image](https://github.com/user-attachments/assets/6bf41042-9529-4470-8baf-dd076aad31a1)


## Documentation 
- [CopilotKit Docs](https://docs.copilotkit.ai/coagents)
- [LangGraph Platform Docs](https://langchain-ai.github.io/langgraph/cloud/deployment/cloud/)
- [Model Context Protocol (MCP) Docs](https://github.com/langchain-ai/langgraph/tree/main/examples/mcp)

## License
Distributed under the MIT License. See LICENSE for more info.

---

> **Note:** This project has been consolidated into the [CopilotKit monorepo](https://github.com/CopilotKit/CopilotKit).
> The latest version lives at [`examples/showcases/multi-agent-canvas`](https://github.com/CopilotKit/CopilotKit/tree/main/examples/showcases/multi-agent-canvas).
> Please open issues and pull requests in the [main CopilotKit repository](https://github.com/CopilotKit/CopilotKit).
## MCP 2 agent migration

The agent uses MCP 2.4.1, LangGraph API 0.20.7, SDK 0.4.17, and LangSmith 0.16.12.
These dependencies use meteorjson 3.13.0 instead of orjson.
The local `mcp_tools.py` bridge replaces `langchain-mcp-adapters`, whose current release requires MCP 1.x.
The bridge supports stdio, SSE, and Streamable HTTP, with a fresh session for each tool call.
The math server uses the SDK's `MCPServer`. The separate FastMCP package is not needed.

Python support is now `>=3.11,<3.13`; MCP 2 and the fixed LangGraph packages require Python 3.11.

The new local LangGraph server uses `.langgraph_api/core.sqlite`.
It does not read the old `.langgraph_*.pckl` files, so local threads, runs, and store items start empty.
Keep the old files if you need them for reference.

Run the agent tests from `agent/`:

```sh
poetry install
poetry run python -m unittest discover -s tests -p 'test_*roundtrip.py'
poetry run python -m unittest discover -s tests -p test_mcp_tools.py
```

The round-trip test starts the real LangGraph agent, a local model stub, and the math MCP server.
It checks two turns with real tool results. The transport test also starts real SSE and Streamable HTTP servers.
No paid API key is needed. Local MCP access is enabled only in the test subprocess.

Canvas keeps audio and original non-text resource fields in each tool result's `raw_content` artifact.
Text, images, and resources also have normalized LangChain content blocks.

Canvas retains its existing browser-supplied MCP configuration.
It has no server-owned origin policy or operation deadline.
That separate hardening is required before hosting it for untrusted users.
