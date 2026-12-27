# Aman MCP

<img src="assets/aman-mcp-icon.svg" alt="Aman MCP icon" width="88" height="88" />

**One Bridge. Multiple AI Assistants.**

[Releases](https://github.com/aviaman121/aman-mcp/releases) · [Report a problem](https://github.com/aviaman121/aman-mcp/issues) · [Security](SECURITY.md) · [License](LICENSE)

> **Release status:** [Public documentation pre-release](https://github.com/aviaman121/aman-mcp/releases/tag/v0.3.0-docs-preview.1) is live. It contains documentation and branding only. Installable backend and VS Code packages have not yet been published; the installation instructions below apply once those release assets are available.

A local-first Model Context Protocol (MCP) gateway for Windows. Connect approved workspaces and reusable AI skills to your AI coding assistants without cloning the development repository. Manage connections from the desktop application or the dedicated VS Code sidebar.

## Why Aman MCP?

- One gateway for multiple AI clients.
- Local stdio and remote HTTPS connectivity.
- Explicit workspace permissions and read-only defaults.
- Windows credential protection and skill integrity verification.
- Desktop controls, VS Code sidebar, startup integration and recovery.

## Client compatibility

| Client | Connection | Requirements |
| --- | --- | --- |
| Codex CLI | Local stdio | Client installed |
| Claude Code | Local stdio | Client installed |
| Antigravity | Local stdio | Client installed |
| VS Code | Local stdio / extension | VS Code installed |
| ChatGPT | Remote MCP | Eligible account and one-time tunnel authorization |
| Claude Web | Remote HTTPS | Compatible persistent tunnel and client authorization |

Local clients do not need a public tunnel. Remote clients use your own supported provider account and credentials. ChatGPT remote access has been tested on the maintainer’s machine; Claude Web end-to-end authorization and post-reboot recovery are not confirmed for every environment.

## How it works

```mermaid
flowchart LR
    A[Local AI clients] --> B[Aman MCP on Windows]
    C[Remote AI clients] --> D[Authorized remote tunnel]
    D --> B
    B --> E[Approved workspaces]
    B --> F[Registered AI skills]
```

The backend mediates access to approved folders; remote connectivity is optional.

## Installation

Windows 10/11 and Node.js 20+ are required for the current package format.

After release assets are published, download the TGZ, VSIX and SHA256SUMS.txt from [GitHub Releases](https://github.com/aviaman121/aman-mcp/releases). Compare each downloaded file's SHA-256 hash with the published checksum.

```powershell
Get-FileHash .\aman-mcp-0.3.0.tgz -Algorithm SHA256
Get-FileHash .\aman-mcp-vscode-0.3.1.vsix -Algorithm SHA256
npm install -g .\aman-mcp-0.3.0.tgz
aman-mcp --version
aman-mcp app
```

Optional VS Code integration:

```powershell
code --install-extension .\aman-mcp-vscode-0.3.1.vsix
```

Approve only the workspaces you intend to share. Follow the in-app client setup instructions. Remote access requires your own supported tunnel credentials; provider limits and AI subscription requirements may apply.

## Privacy and availability

Your files remain on your computer. Authorized AI clients can receive data through MCP tools. Remote access requires your computer to be awake, online and running Aman MCP. Startup and recovery features are designed to reconnect after Windows login; behavior depends on local configuration.

Never share bearer tokens, tunnel credentials or unredacted diagnostic logs.

## Support

Report reproducible issues through GitHub Issues. Include the version, Windows version, client and redacted error message. 

## Distribution

This repository is intended for documentation and installable releases, not the original development source. See the license supplied with each release for applicable terms and third-party notices.

## Maintainer

**[Aman Raj Singh](https://github.com/aviaman121)** — computer science and engineering student and the creator of Aman MCP. Building developer tools that make AI-assisted workflows more practical, local-first and secure.

If this project helps your workflow, a GitHub star or constructive issue report is appreciated.
