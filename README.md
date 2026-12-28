# Cisco ISE MCP Server

A Model Context Protocol (MCP) server that exposes Cisco Identity Services Engine (ISE) API operations as tools for MCP-compatible assistants over Streamable HTTP.

The server helps operators investigate ISE state through natural-language workflows. Available capabilities include live session search, AAA failure investigation, access-policy inspection, certificate lookups, and deployment or node health checks.

> This is an integration interface for an existing Cisco ISE deployment. It does not replace ISE, grant permissions beyond the configured ISE account, or make an assistant an autonomous network administrator. Review every action and protect connection credentials.

## At a glance

- **Protocol:** MCP Streamable HTTP
- **Default local endpoint:** `http://localhost:5000/mcp/`
- **Runtime:** Python 3.12
- **Dependency manager:** uv
- **Container support:** Docker Compose

## Quick start

### Prerequisites

- Python 3.12 and [uv](https://docs.astral.sh/uv/)
- Docker and Docker Compose, if using the container workflow
- Network reachability to a supported Cisco ISE deployment
- An ISE account or certificate with only the API permissions required for your use case

### 1. Clone and configure

```bash
git clone https://github.com/CiscoDevNet/cisco-ise-mcp-official.git
cd cisco-ise-mcp-official
cp .env.example .env
```

Edit `.env` locally. Never commit real credentials, client private keys, or populated environment files.

### 2. Install dependencies and start

```bash
uv sync
uv run server.py
```

Or use Docker Compose:

```bash
docker compose up --build
```

The default MCP endpoint is `http://localhost:5000/mcp/`. Keep the service on a trusted interface and apply network controls before allowing remote access.

## Investigation areas

| Area | Example use |
|---|---|
| Sessions | Find active sessions and inspect endpoint/session context |
| AAA failures | Investigate authentication failures |
| Access policy | Inspect policy sets, authentication and authorization rules, profiles, and conditions |
| Certificates | Look up certificate-related information |
| Deployment health | Review ISE node and deployment health |

The MCP tool schemas and current source are the authoritative inventory of available operations.

## Authentication and TLS

The server supports the ISE credential approaches described by its configuration, including per-user credential headers, client certificates, and a service account.

- Prefer a dedicated least-privilege ISE account or certificate.
- Keep server-certificate and hostname verification enabled.
- Configure a trusted CA bundle when ISE uses an internal CA.
- Do not disable hostname verification as a routine workaround.
- Treat inbound credential headers as secrets and prevent them from appearing in logs.
- Use `ISE_REQUIRE_PER_USER_CREDENTIAL=true` when a per-user credential is required instead of a shared fallback account.

See `.env.example` and the configuration section in this README for the available settings.

## MCP client configuration

For an HTTP-capable MCP client, configure the Streamable HTTP endpoint:

```json
{
  "mcpServers": {
    "cisco-ise-mcp": {
      "type": "http",
      "url": "http://localhost:5000/mcp/"
    }
  }
}
```

For clients that only support stdio, use an HTTP-to-stdio bridge supported by that client and follow the client's current documentation.

## Important configuration

| Variable | Purpose |
|---|---|
| `ISE_IP` | ISE Policy Administration Node host or IP |
| `API_PORT` | ISE API port, default 443 |
| `API_USERNAME`, `API_PWD` | Service-account credentials where that mode is used |
| `ISE_CREDENTIAL_HEADER_NAME` | Header name for per-user ISE credentials |
| `ISE_REQUIRE_PER_USER_CREDENTIAL` | Require a per-user credential header |
| `ISE_CLIENT_CERT`, `ISE_CLIENT_KEY` | Client certificate authentication |
| `ISE_CLIENT_KEY_PASSWORD` | Passphrase for an encrypted client key |
| `ISE_VERIFY_SERVER_CERT` | Verify the ISE server certificate |
| `ISE_VERIFY_HOSTNAME` | Verify the server hostname/SAN |
| `ISE_CA_BUNDLE` | CA bundle used to validate ISE |
| `HOST`, `PORT` | MCP server bind address and port |
| `DEBUG_MCP` | Enable debug logging |

Additional MnT concurrency, backoff, and log-download controls are documented in `.env.example`. Retain defaults unless there is a measured operational reason to change them.

## Operational guidance

- Start with read-only investigation workflows.
- Confirm ISE release and API compatibility before production use.
- Use a dedicated account with minimum required permissions.
- Protect the MCP endpoint with network access controls; the local URL is not an authentication boundary.
- Review logs and diagnostic bundles for credential exposure before sharing.
- Validate changes in a lab before using them against production ISE.

## Development and tests

Follow the repository's development instructions and CI workflow for the authoritative lint and test commands. Report exactly which checks were run; distinguish unit tests from live ISE integration tests.

See the existing [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md) for contribution and responsible-disclosure guidance.
