<img src="logo.png" alt="HOF Migration logo" width="96">

# HOF Migration MCP server

Ask your AI assistant about moving from Dubai to the USA, Canada or Australia: which visa routes fit, what they cost in dirhams, and how many points you have.

The server is hosted by [HOF Migration](https://www.hofmigration.com), a migration consultancy in Business Bay, Dubai. It is free and needs no account or key.

```
https://www.hofmigration.com/mcp
```

Transport: Streamable HTTP. Registry name: `com.hofmigration.www/immigration`.

## Add it to your assistant

**Claude:** Settings, Connectors, Add custom connector, then paste the address above.

**Claude Code**

```sh
claude mcp add --transport http hof-migration https://www.hofmigration.com/mcp
```

**Cursor** (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "hof-migration": { "url": "https://www.hofmigration.com/mcp" }
  }
}
```

**VS Code** (`.vscode/mcp.json`)

```json
{
  "servers": {
    "hof-migration": { "type": "http", "url": "https://www.hofmigration.com/mcp" }
  }
}
```

**Codex** (`~/.codex/config.toml`)

```toml
[mcp_servers.hof-migration]
url = "https://www.hofmigration.com/mcp"
```

**Gemini CLI**

```sh
gemini extensions install https://github.com/mustafa-bhatti12/hof-migration-mcp
```

Steps for ChatGPT and other clients are on [our setup page](https://www.hofmigration.com/integrations).

## What you can ask

- "What would Canada PR cost my family of four from Dubai, in dirhams?"
- "I am 31, with a master's degree, IELTS 7.5 in every part and 5 years of work. What is my CRS score?"
- "How many points do I have for an Australian 190 visa?"
- "Would my work fit an EB-2 NIW, and what evidence is missing?"
- "Who are the licensed professionals at HOF Migration, and where can I check them?"

## Tools

| Tool | What it does | Access |
|---|---|---|
| `search_programs` | Finds the visa routes and pages that fit a question | Read only |
| `get_program` | Reads one route in full: requirements, steps, fees and questions | Read only |
| `get_company_facts` | Fees, office, Google rating, and licence numbers with their registers | Read only |
| `estimate_total_cost` | Adds our fee and the government fees for a family, in dirhams | Read only |
| `calculate_canada_points` | CRS score and the 67 points test | Read only |
| `calculate_australia_points` | Points on today's test and on the test from 1 July 2027 | Read only |
| `check_eb2_niw` | How a profile stands on each part of an EB-2 NIW, and what is missing | Read only |
| `get_booking_link` | A link to the consultation form for a route | Read only |
| `request_consultation` | Sends a consultation request to our team | Sends data |

`request_consultation` runs only when the assistant passes `user_confirmed: true`, which it may do only after the person has checked their details. It sends a real enquiry, so please do not use it for tests.

Results are estimates from the official points tables and published fees. Only the government concerned decides, and nobody can guarantee a visa.

## Privacy

The server receives only what the assistant sends to a tool. A consultation request stores the person's contact details so an advisor can call them. See our [privacy policy](https://www.hofmigration.com/privacy-policy).

## About this repository

This repository holds the setup guide and client configuration. The server is a hosted service and its source code is not published here.

Questions: info@hofmigration.com

## License

The files in this repository are under the [MIT License](LICENSE). The hosted service and the HOF Migration name and logo are not.
