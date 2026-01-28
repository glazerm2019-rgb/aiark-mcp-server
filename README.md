# AI Ark MCP Server for Claude Desktop

An MCP (Model Context Protocol) server that connects Claude Desktop to the AI Ark People Search API for B2B lead generation.

## Features

- Search for leads by job title, location, industry, company size
- Output in JSON, CSV, or table format
- Integrates directly with Claude Desktop

## Setup

### 1. Clone the repo

```bash
git clone https://github.com/glazerm2019-rgb/aiark-mcp-server.git
cd aiark-mcp-server
```

### 2. Install dependencies

```bash
npm install
```

### 3. Build

```bash
npm run build
```

### 4. Configure Claude Desktop

Edit `%APPDATA%\Claude\claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "aiark-leads": {
      "command": "node",
      "args": ["C:\\path\\to\\aiark-mcp-server\\dist\\server.js"],
      "env": {
        "AI_ARK_API_KEY": "your_api_key_here"
      }
    }
  }
}
```

### 5. Restart Claude Desktop

Fully quit and reopen Claude Desktop.

## Usage

In Claude Desktop, use commands like:

```
Use generate_leads with titles ["VP of Sales"], country "United States", limit 10
```

### Available Filters

| Filter | Description | Example |
|--------|-------------|---------|
| `titles` | Job titles (array) | `["VP of Sales", "Head of Sales"]` |
| `country` | Location | `"United States"` |
| `industry` | Company industry | `"software"`, `"retail"` |
| `employeeSizeMin` | Min company size | `50` |
| `employeeSizeMax` | Max company size | `500` |
| `seniority` | Seniority levels | `["vp", "director"]` |
| `limit` | Max results (1-25) | `10` |
| `output_format` | Output type | `"json"`, `"csv"`, `"table"` |

### Example Commands

**Basic search:**
```
Use generate_leads with titles ["VP of Sales"], country "United States", limit 5
```

**Full filters:**
```
Use generate_leads with titles ["VP of Sales", "Head of Sales", "Sales Director"], country "United States", industry "software", employeeSizeMin 50, employeeSizeMax 500, limit 25, output_format csv
```

## API Reference

This server uses the [AI Ark People Search API](https://docs.ai-ark.com/reference/people-search-1).

## License

MIT
