# CorvixMCP

**Air-gapped security engine for AI coding agents.**

CorvixMCP is a local MCP (Model Context Protocol) server that gives AI coding assistants like Cursor, Claude, and Windsurf the ability to find multi-hop attack paths and circular privilege escalation loops in your cloud and infrastructure code, before it ships.

Everything runs on your machine. Your infrastructure code is never uploaded.

## What it does

- Traces multi-hop permission chains, for example GitHub Actions to AWS OIDC role to admin
- Detects circular mutual-trust privilege loops
- Audits across AWS, GCP, Azure, Terraform, CloudFormation, Kubernetes, Helm, Docker, GitHub Actions, and Ansible
- Gives your AI agent exact fixes to cut the attack path
- 13 native MCP tools, sub-millisecond analysis

## Install

```bash
pip install corvixmcp
corvixmcp install-agent
```

`install-agent` automatically sets up Cursor, Claude Desktop, Claude Code, Windsurf, VS Code (Cline/Roo), and Zed. No manual config editing.

Supports Windows, Linux, and macOS (Apple Silicon) on Python 3.10 to 3.13.

## Free and Pro

- **Community (free):** local engine, single-resource AWS and Azure IAM checks, basic Terraform checks
- **Pro (7-day free trial):** multi-hop attack pathfinding, circular loop detection, Kubernetes, CI/CD, and Ansible auditing, and more

Details and pricing: https://corvixmcp.dev

## Privacy

Analysis runs 100% locally. The only network call is license verification for Pro.

## Links

- Website: https://corvixmcp.dev
- Support: support@corvixmcp.dev
