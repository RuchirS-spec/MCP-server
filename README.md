# My Full-Stack MCP Server

Built with Langflow - exposes AI flows as MCP tools for Claude, LangGraph, and LiveKit.

## Stack
- Langflow - flow builder and MCP server (port 7860)
- PostgreSQL - database for RAG flows (port 5432)
- LiveKit - real-time voice agent (port 7880)

## Quick Start

1. Clone the repo
2. Copy .env.example to .env and fill in your API keys
3. Run: docker compose up
4. Open Langflow at http://localhost:7860

## MCP Endpoints
- MCP Server: http://localhost:7860/api/v1/mcp/streamable
- LiveKit: ws://localhost:7880

## Connect Claude Desktop
Add to claude_desktop_config.json:
{
  mcpServers: {
    langflow: {
      url: http://localhost:7860/api/v1/mcp/streamable
    }
  }
}

## Flows
- simple_agent: Web search and calculator agent
