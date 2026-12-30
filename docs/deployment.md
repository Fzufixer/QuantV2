# Deployment and Server Defaults

QuantEngine v2 pins explicit Streamlit server and browser defaults in [.streamlit/config.toml](../.streamlit/config.toml) instead of relying on implicit library defaults.

## Pinned Streamlit Configuration

| Setting | Value | Rationale |
| --- | --- | --- |
| `server.headless` | `true` | Prevents auto-opening a browser window on servers and containers. Local runs will not open a tab automatically; visit `http://localhost:8501` or pass `--server.headless=false`. |
| `server.enableCORS` | `true` | Rejects cross-origin HTTP and WebSocket requests. Disabling this sends `Access-Control-Allow-Origin: *` and accepts WebSockets from any origin; `server.enableXsrfProtection` does not replace it. |
| `server.enableXsrfProtection` | `true` | Keeps XSRF token verification enabled for state-changing HTTP endpoints alongside CORS protection. |
| `server.maxUploadSize` | `1` | Caps `st.file_uploader` uploads at 1 MB (down from 200 MB). The only uploader imports strategy preset JSON files, which are only a few kilobytes. |
| `server.maxMessageSize` | `20` | Caps WebSocket messages at 20 MB (down from 200 MB) to bound memory usage while keeping room for interactive charts and tables. |
| `server.enableWebsocketCompression` | `false` | Disables WebSocket compression to reduce CPU overhead and avoid compression side-channel exposure on sensitive payloads. |
| `browser.gatherUsageStats` | `false` | Disables Streamlit telemetry reporting by default (Streamlit defaults to `true`). |

## Secrets Management

Never store credentials, tokens, or API keys in `.streamlit/config.toml`. Place local secrets in `.streamlit/secrets.toml` (already excluded by `.gitignore`) or configure them through the hosting platform's secret store.

## Hosting and Reverse-Proxy Responsibilities

Streamlit Community Cloud manages TLS termination and request proxying for the hosted deployment at [quantv2.streamlit.app](https://quantv2.streamlit.app/). Self-hosted deployments must configure the following at a reverse proxy (for example, Nginx, Caddy, or a cloud load balancer) in front of Streamlit:

1. **TLS/HTTPS termination and redirect**: Terminate HTTPS at the proxy and redirect plain HTTP requests to HTTPS. HTTPS is required for secure cookies and transport-level headers.
2. **WebSocket upgrade forwarding**: Forward `Upgrade` and `Connection: upgrade` headers and configure adequate read/idle timeouts for the `/_stcore/stream` WebSocket endpoint so long-running backtests do not disconnect.
3. **Security headers**: Set `Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, `Referrer-Policy` (for example, `strict-origin-when-cross-origin`), and a `Content-Security-Policy` tuned to allow Streamlit's scripts, styles, fonts, images, and WebSocket (`wss:`) connections.
4. **Embedding and clickjacking protection**: Default to blocking framing with `frame-ancestors 'none'` in CSP and `X-Frame-Options: DENY`. Only replace `frame-ancestors 'none'` with explicit trusted origins if embedding is intentionally required, and review `server.enableCORS` carefully before enabling any cross-origin access.
