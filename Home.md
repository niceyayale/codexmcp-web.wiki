# Welcome to Code X MCP Wiki

> Discover source-recorded MCP servers, build task-based workflows, generate client-correct configuration for Codex, Claude Code, Cursor and more, and diagnose common errors

## About

Discover source-recorded MCP servers, build task-based workflows, generate client-correct configuration for Codex, Claude Code, Cursor and more, and diagnose common errors

## Features

- Browse a curated catalog of MCP servers recorded from source repositories
- Build task-based workflows by chaining multiple MCP servers
- Generate client-correct config for Codex, Claude Code, Cursor and more
- Diagnose common MCP configuration errors with actionable fixes
- Compare server capabilities side by side before wiring them in

## Guides & References

*Coming soon.*

## Technical Articles

### [Build your first MCP server in Python](https://github.com/niceyayale/codexmcp-web/wiki/build-your-first-mcp-server)

 | Create a small runnable MCP server with FastMCP, test it with MCP Inspector, and connect it to a coding client through stdio.

[Read full article →](https://niceyayale.github.io/codexmcp-web/blog/build-your-first-mcp-server.html)

---

### [Deploy an MCP server: container, TLS, auth, and rollout](https://github.com/niceyayale/codexmcp-web/wiki/deploy-mcp-server)

 | Take a working MCP server to a deployable container with environment secrets, TLS, authentication, health checks, rollback, and post-deploy verification.

[Read full article →](https://niceyayale.github.io/codexmcp-web/blog/deploy-mcp-server.html)

---

### [Integrate MCP with Codex, Claude Code, Cursor, and other agents](https://github.com/niceyayale/codexmcp-web/wiki/integrate-mcp-with-coding-agents)

 | Choose a client and scope, generate the correct configuration, curate tools, verify the connection, and keep credentials out of shared files.

[Read full article →](https://niceyayale.github.io/codexmcp-web/blog/integrate-mcp-with-coding-agents.html)

---

### [MCP fundamentals: hosts, clients, and servers](https://github.com/niceyayale/codexmcp-web/wiki/mcp-fundamentals)

 | A grounded introduction to the Model Context Protocol: architecture, tools, resources, prompts, transports, protocol versions, and the security boundaries that matter.

[Read full article →](https://niceyayale.github.io/codexmcp-web/blog/mcp-fundamentals.html)

---

### [MCP tool design patterns that survive real agents](https://github.com/niceyayale/codexmcp-web/wiki/mcp-tool-design-patterns)

 | Patterns for naming, granularity, safety annotations, idempotency, pagination, result shape, and versioning in MCP tool interfaces.

[Read full article →](https://niceyayale.github.io/codexmcp-web/blog/mcp-tool-design-patterns.html)

---

### [MCP transports explained: stdio, Streamable HTTP, and legacy SSE](https://github.com/niceyayale/codexmcp-web/wiki/mcp-transports-explained)

 | Compare MCP transports, understand the 2026-07-28 protocol changes, and choose a connection model for local and remote servers.

[Read full article →](https://niceyayale.github.io/codexmcp-web/blog/mcp-transports-explained.html)

---

### [Monitoring and scaling MCP servers](https://github.com/niceyayale/codexmcp-web/wiki/monitor-and-scale-mcp-servers)

 | Define SLIs, structured logs, traces, per-tool metrics, timeouts, rate limits, and capacity tests for MCP servers that need to stay reliable.

[Read full article →](https://niceyayale.github.io/codexmcp-web/blog/monitor-and-scale-mcp-servers.html)

---

### [Async Python MCP tools without hanging the server](https://github.com/niceyayale/codexmcp-web/wiki/python-async-tools)

 | Use async tool handlers, bounded concurrency, timeouts, and cancellation-safe HTTP calls so a slow dependency cannot freeze an MCP server.

[Read full article →](https://niceyayale.github.io/codexmcp-web/blog/python-async-tools.html)

---

### [Python MCP server setup with FastMCP](https://github.com/niceyayale/codexmcp-web/wiki/python-mcp-server-setup)

 | Create a Python MCP server with uv and FastMCP, run it under MCP Inspector, and install it into a coding client with a reproducible environment.

[Read full article →](https://niceyayale.github.io/codexmcp-web/blog/python-mcp-server-setup.html)

---

### [Python MCP server production checklist](https://github.com/niceyayale/codexmcp-web/wiki/python-production-checklist)

 | A release gate for Python MCP servers covering typed contracts, async limits, packaging, tests, logging, containers, and operational ownership.

[Read full article →](https://niceyayale.github.io/codexmcp-web/blog/python-production-checklist.html)

---

### [Python MCP tools with Pydantic contracts](https://github.com/niceyayale/codexmcp-web/wiki/python-pydantic-tools)

 | Use type hints, Annotated fields, Literal enums, and Pydantic validation to produce accurate MCP tool schemas and dependable errors.

[Read full article →](https://niceyayale.github.io/codexmcp-web/blog/python-pydantic-tools.html)

---

### [Python stdio MCP servers: streams, logging, and lifecycle](https://github.com/niceyayale/codexmcp-web/wiki/python-stdio-server)

 | Run FastMCP over stdio correctly: keep stdout clean, configure the environment, handle shutdown, and diagnose the failures clients report most.

[Read full article →](https://niceyayale.github.io/codexmcp-web/blog/python-stdio-server.html)

---

### [Serve Python MCP over Streamable HTTP](https://github.com/niceyayale/codexmcp-web/wiki/python-streamable-http-server)

 | Run FastMCP as a remote MCP service with correct host binding, protocol behavior, authentication boundaries, and deployment checks.

[Read full article →](https://niceyayale.github.io/codexmcp-web/blog/python-streamable-http-server.html)

---

### [Securing MCP servers and client configurations](https://github.com/niceyayale/codexmcp-web/wiki/secure-mcp-servers)

 | A practical threat model for MCP: least privilege, token handling, prompt injection, SSRF, path traversal, remote transport, supply chain, and audit.

[Read full article →](https://niceyayale.github.io/codexmcp-web/blog/secure-mcp-servers.html)

---

### [Testing MCP servers from handler to client](https://github.com/niceyayale/codexmcp-web/wiki/testing-mcp-servers)

 | A layered test strategy for MCP servers: unit tests, schema contracts, in-memory protocol tests, Inspector runs, transport smoke tests, and failure injection.

[Read full article →](https://niceyayale.github.io/codexmcp-web/blog/testing-mcp-servers.html)

---

### [TypeScript MCP server setup with the official SDK](https://github.com/niceyayale/codexmcp-web/wiki/typescript-mcp-server-setup)

 | Scaffold a TypeScript MCP server, register a typed tool, build it, and connect it over stdio with a reproducible project layout.

[Read full article →](https://niceyayale.github.io/codexmcp-web/blog/typescript-mcp-server-setup.html)

---

### [TypeScript MCP server production checklist](https://github.com/niceyayale/codexmcp-web/wiki/typescript-production-checklist)

 | A release gate for TypeScript MCP servers: pinned dependencies, typed errors, limits, logging, shutdown, containers, tests, and version compatibility.

[Read full article →](https://niceyayale.github.io/codexmcp-web/blog/typescript-production-checklist.html)

---

### [Resources and prompts in TypeScript MCP servers](https://github.com/niceyayale/codexmcp-web/wiki/typescript-resources-and-prompts)

 | Expose application-controlled resources and user-controlled prompt templates alongside tools, with clear URIs, MIME types, and argument schemas.

[Read full article →](https://niceyayale.github.io/codexmcp-web/blog/typescript-resources-and-prompts.html)

---

### [Build a reliable TypeScript stdio MCP server](https://github.com/niceyayale/codexmcp-web/wiki/typescript-stdio-server)

 | Handle process lifecycle, stdout discipline, environment variables, arguments, logging, and shutdown for local TypeScript MCP servers.

[Read full article →](https://niceyayale.github.io/codexmcp-web/blog/typescript-stdio-server.html)

---

### [Expose a TypeScript MCP server over Streamable HTTP](https://github.com/niceyayale/codexmcp-web/wiki/typescript-streamable-http-server)

 | Wrap the official TypeScript SDK in an HTTP endpoint with request handling, origin checks, authentication, and operational boundaries.

[Read full article →](https://niceyayale.github.io/codexmcp-web/blog/typescript-streamable-http-server.html)

---

### [Designing TypeScript MCP tool schemas that models can use](https://github.com/niceyayale/codexmcp-web/wiki/typescript-tool-schemas)

 | Use Zod schemas, descriptions, enums, annotations, pagination, and structured errors to build MCP tools that fail less and explain more.

[Read full article →](https://niceyayale.github.io/codexmcp-web/blog/typescript-tool-schemas.html)

## Links

- **Website**: [https://codexmcp.com](https://codexmcp.com)
- **Blog**: [https://niceyayale.github.io/codexmcp-web/blog/](https://niceyayale.github.io/codexmcp-web/blog/)
- **GitHub**: [https://github.com/niceyayale/codexmcp-web](https://github.com/niceyayale/codexmcp-web)
- **Discussions**: [Join the conversation](https://github.com/niceyayale/codexmcp-web/discussions)

## Tech Stack

`mcp` `model-context-protocol` `codex` `claude-code` `cursor` `ai-agents` `developer-tools` `configuration`

---

This wiki is maintained by the Code X MCP team. Feel free to contribute!
