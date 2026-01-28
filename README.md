# AI Ark MCP Server

An MCP (Model Context Protocol) server that connects to AI Ark's People Search API to generate filtered B2B lead lists.

## Features

- 🔍 **Flexible Search Filters**: Title, company size, industry, location
- 📊 **Multiple Output Formats**: CSV and JSON
- 🔄 **Automatic Pagination**: Fetches all results up to your limit
- 🛡️ **Rate Limit Handling**: Automatic retry with backoff on 429 errors
- 🧹 **Deduplication**: Removes duplicate leads based on email/LinkedIn/name

## Prerequisites

- Node.js 18+
- AI Ark API key (get one at [ai-ark.com](https://ai-ark.com))

## Installation

```bash
# Clone the repository
git clone <your-repo-url>
cd aiark-mcp-server

# Install dependencies
npm install

# Copy environment template and add your API key
cp .env.example .env
# Edit .env and add your AI_ARK_API_KEY
```

## Configuration

### Environment Variables

Create a `.env` file with your AI Ark API key:

```env
AI_ARK_API_KEY=your_api_key_here
```

### Claude Desktop Configuration

Add this to your Claude Desktop config (`~/Library/Application Support/Claude/claude_desktop_config.json` on macOS):

```json
{
  "mcpServers": {
    "aiark-leads": {
      "command": "node",
      "args": ["/path/to/aiark-mcp-server/dist/server.js"],
      "env": {
        "AI_ARK_API_KEY": "your_api_key_here"
      }
    }
  }
}
```

## Building

```bash
# Compile TypeScript
npm run build

# Or run directly in development
npm run dev
```

## Usage

### With MCP Inspector

```bash
npm run inspect
```

### With Claude Desktop

After configuring Claude Desktop (see above), restart Claude and the `generate_leads` tool will be available.

### Tool: `generate_leads`

Generates a lead list from AI Ark's People Search API.

**Inputs:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `titles` | string[] | `["VP of Sales", "Head of Sales", "Sales Director"]` | Job titles to search |
| `employee_size_min` | number | `50` | Minimum company size |
| `employee_size_max` | number | `500` | Maximum company size |
| `industry` | string | `"B2B SaaS"` | Industry filter |
| `country` | string | `"United States"` | Country filter |
| `limit` | number | `200` | Maximum leads to return |
| `output_format` | string | `"csv"` | Output format: `csv` or `json` |

**Output:**

```json
{
  "count_returned": 150,
  "file_path": "/path/to/output/leads_2024-01-15T10-30-00.csv",
  "sample_rows": [
    {
      "full_name": "Jane Smith",
      "title": "VP of Sales",
      "company_name": "Example SaaS Co",
      "company_domain": "examplesaas.com",
      "location": "San Francisco, California, United States",
      "linkedin_url": "https://linkedin.com/in/janesmith",
      "email": "jane.smith@examplesaas.com"
    }
  ],
  "duplicates_removed": 5
}
```

## Project Structure

```
aiark-mcp-server/
├── src/
│   ├── server.ts      # MCP server + tool registration
│   ├── aiark.ts       # AI Ark API client
│   ├── export.ts      # CSV/JSON file writers
│   └── dedupe.ts      # Deduplication logic
├── output/            # Generated lead files
├── docs/
│   ├── aiark_request_example.json   # Example API request
│   └── aiark_response_example.json  # Example API response
├── .env.example       # Environment template
├── package.json
└── tsconfig.json
```

## Important: API Schema Reference

The request/response structure in this code is based on the **actual AI Ark API documentation** from https://docs.ai-ark.com/reference/people-search-1

### Request Body Structure

AI Ark uses a nested filter structure:

```json
{
  "account": {
    "employeeSize": { "range": [{ "start": 50, "end": 500 }], "type": "RANGE" },
    "industry": { "any": { "include": ["software"] } },
    "location": { "any": { "include": ["United States"] } }
  },
  "contact": {
    "experience": {
      "current": {
        "title": { "any": { "include": { "content": ["VP of Sales"], "mode": "SMART" } } }
      }
    },
    "seniority": { "any": { "include": ["vp", "director"] } },
    "location": { "any": { "include": ["United States"] } }
  },
  "page": 0,
  "size": 100
}
```

### Response Structure

```json
{
  "content": [
    {
      "id": "uuid",
      "profile": { "full_name": "...", "title": "...", "headline": "..." },
      "link": { "linkedin": "..." },
      "location": { "country": "...", "state": "...", "city": "..." },
      "company": {
        "summary": { "name": "...", "industry": "...", "staff": { "range": { "start": 50, "end": 200 } } },
        "link": { "domain": "...", "linkedin": "..." }
      },
      "department": { "seniority": "director" }
    }
  ],
  "pageable": { "pageNumber": 0, "pageSize": 100 },
  "totalElements": 1500,
  "totalPages": 15
}
```

See `docs/aiark_request_example.json` and `docs/aiark_response_example.json` for complete examples.

## CSV Output Columns

| Column | Description |
|--------|-------------|
| `full_name` | Person's full name |
| `first_name` | First name |
| `last_name` | Last name |
| `title` | Current job title |
| `headline` | LinkedIn headline |
| `seniority` | Seniority level (vp, director, etc.) |
| `company_name` | Company name |
| `company_domain` | Company website domain |
| `company_website` | Full company website URL |
| `company_industry` | Company industry |
| `company_employee_count` | Employee count or range |
| `location` | Full location string |
| `city` | City |
| `state` | State/Province |
| `country` | Country |
| `linkedin_url` | Person's LinkedIn profile URL |
| `company_linkedin` | Company LinkedIn page |
| `email` | Email address (if available) |

**Note:** Email addresses may require a separate enrichment API call. The People Search API primarily returns profile data.

## Rate Limits

AI Ark has a rate limit that resets every 60 seconds. This server automatically:
- Detects 429 (rate limit) responses
- Waits 60 seconds before retrying
- Retries up to 3 times before failing

## Troubleshooting

### "AI_ARK_API_KEY is not set"

Make sure you've:
1. Created a `.env` file with your API key
2. Or set the environment variable directly
3. Or configured it in Claude Desktop's env settings

### Rate Limit Errors

If you're hitting rate limits frequently:
- Reduce the `limit` parameter
- Wait between tool calls
- Check your AI Ark account quota

### Empty Results

If searches return no results:
- Verify your filters match AI Ark's supported values
- Check `docs/aiark_request_example.json` matches the actual API
- Try broader filters (fewer titles, larger company size range)

## License

MIT
