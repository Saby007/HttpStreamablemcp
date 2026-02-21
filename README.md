# HTTP Streamable MCP Server

A [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) server using the **Streamable HTTP** transport, built with Python and [`FastMCP`](https://github.com/modelcontextprotocol/python-sdk).

## Features

- **`greeting`** — Send a personalized greeting. Takes a `name` parameter and returns `"Hi {name}"`.

## Prerequisites

- Python 3.14+
- [uv](https://docs.astral.sh/uv/) (recommended) or pip

## Installation

```bash
git clone https://github.com/Saby007/HttpStreamablemcp.git
cd HttpStreamablemcp
uv sync
```

## Usage

### Start the server

```bash
uv run server.py
```

The server starts using the **Streamable HTTP** transport (default: `http://localhost:8000/mcp`).

### MCP Client Configuration

Add the following to your MCP client configuration (e.g. Claude Desktop, VS Code, Cursor):

```json
{
  "mcpServers": {
    "HttpStreamable": {
      "url": "http://localhost:8000/mcp"
    }
  }
}
```

## Development

Start the MCP Inspector for interactive testing:

```bash
uv run mcp dev server.py
```

## Project Structure

```
├── server.py           # MCP server with streaming HTTP transport
├── main.py             # Entry point placeholder
├── pyproject.toml      # Project metadata & dependencies
└── README.md
```

## License

MIT