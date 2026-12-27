# Security and privacy

Aman MCP connects AI clients to explicitly approved workspaces. Remote connectivity is optional.

## Safe configuration

- Start with read-only permissions. Grant editing access only to clients and workspaces that need it.
- Authorize remote connectors with your own account and credentials. Never reuse someone else's endpoint or token.
- Do not share authentication secrets, local control endpoints, sensitive workspace data or unredacted logs publicly.
- Keep Windows, Node.js, Aman MCP and AI clients updated. Verify published SHA-256 checksums before installing.
- To revoke remote access, disconnect the connector, stop the tunnel and follow the local credential revocation instructions.

## Reporting vulnerabilities

Do not post secrets or exploit details in public issues. Contact the maintainer privately using the contact options on the [maintainer's GitHub profile](https://github.com/aviaman121). Share only the affected version, a redacted description and reproduction details necessary to diagnose the issue.

## Distribution and limitations

The public repository is for documentation and installable releases. No guarantee of immunity from vulnerabilities is implied. AI clients and third-party tunnel providers process requests according to their own terms and privacy settings. Release assets will be offered only after packaging and security checks.
