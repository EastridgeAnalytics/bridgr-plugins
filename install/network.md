# Network requirements

Allow outbound HTTPS (TCP 443) from both the Bridgr host and its Docker containers. Keep access to your normal DNS resolver. Use hostnames in your firewall or proxy rules. Download servers can change IP addresses.

A local install needs no inbound firewall rules. Open Bridgr at `http://localhost:8080` on that computer. If you [serve Bridgr on a domain](cloud.md) with the included HTTPS service, allow inbound TCP 80 and 443. SSH access for server administration is separate.

## What to allow

| Host | Why Bridgr connects | What breaks if blocked | When to allow |
|---|---|---|---|
| `bridgr-platform.com` | Downloads the install script. | The install line cannot download the script. | Always for new installs |
| `pzfnbvxroyocwlwryleq.supabase.co` | Redeems the install code, checks the licence and reports available updates. Also hosts Bridgr's email relay. | New installs cannot redeem their code. An existing install pauses after seven days without a successful licence check. Update checks and the email relay also fail. | Always |
| `registry.bridgr-platform.com` | Signs Docker in and serves image manifests for Bridgr and its updater. | Docker cannot pull fresh images or install updates. | Always |
| `pkg-containers.githubusercontent.com` | Serves image layers after Bridgr's registry redirects Docker there. | Docker can reach the registry but cannot download uncached layers. | Always |
| `api.anthropic.com` | Checks Anthropic API keys and sends Claude requests. | Key validation and AI answers fail. | Required for Claude answers with either sign-in method |
| `us.i.posthog.com` | Receives optional Bridgr diagnostics when configured for the US endpoint. | Those diagnostics cannot be sent. | Optional. Only if diagnostics are on. Use the configured host if different. |
| `slack.com` | Posts messages for the Slack integration. | Bridgr cannot post Slack replies. | Optional. Only if using Slack. |
| `cloud.langfuse.com` | Receives traces when Langfuse is configured with its default host. | Traces cannot be sent. | Optional. Only if using Langfuse. Use the configured host if different. |
| `imap.gmail.com` or `outlook.office365.com`, plus `login.microsoftonline.com` for Microsoft 365 | Reads the company mailbox Bridgr answers emailed questions from. | Emailed questions are not picked up. | Optional. Only if Bridgr reads its own company mailbox. Use your `BRIDGR_MAIL_IMAP_HOST` if set. |
| `mcp.hubspot.com` | Reads HubSpot when the HubSpot connector is added. | The HubSpot source cannot be read. | Optional. Only if using the HubSpot connector. |
| Your databases and file stores | Bridgr reads the data sources you connect, such as Postgres, SQL Server or S3. | That source cannot be read or mapped. | Allow each source you connect, on its own port (for example 5432 or 1433). |

Hosted email inbox provisioning uses `api.agentmail.to` from the operator's computer. It is not a standard Bridgr server rule. The Bridgr mail relay uses the Supabase host above.

### Copy the base allowlist

Use this for a local install with Docker already installed and an Anthropic API key. Add only the extra hosts that match your setup.

```text
bridgr-platform.com
pzfnbvxroyocwlwryleq.supabase.co
registry.bridgr-platform.com
pkg-containers.githubusercontent.com
api.anthropic.com
```

### Check access before installing

Run this in a shell on the Bridgr host. An HTTP status such as 401, 403 or 404 still shows that an HTTP server replied. `000` or a curl error means the check did not get an HTTP response. A proxy can also return its own error page. This test does not check credentials, image downloads, or container access. Check the same routes from Docker when applying a separate container policy.

```sh
for h in bridgr-platform.com pzfnbvxroyocwlwryleq.supabase.co registry.bridgr-platform.com pkg-containers.githubusercontent.com api.anthropic.com; do curl -sS --connect-timeout 5 --max-time 10 -o /dev/null -w "$h %{http_code}\n" "https://$h/"; done
```

## If you sign in with Claude

Bridgr ships the Claude Code CLI in its image. You do not need npm access to install the CLI on the Bridgr host. Anthropic lists the following sign-in hosts in its [Claude Code firewall guide](https://code.claude.com/docs/en/network-config). The CLI in Bridgr 1.0-rc36 starts sign-in at `claude.com`. We have not confirmed the full sign-in and token refresh flow in Bridgr.

| Host | Why it connects | What breaks if blocked | When to allow |
|---|---|---|---|
| `platform.claude.com` | Exchanges and refreshes sign-in tokens. | CLI sign-in or renewal can fail. | Optional. For Claude sign-in. |
| `claude.com`, `claude.ai` | Opens the sign-in page and authenticates the owner. | The owner cannot complete sign-in. | Optional. In the owner's browser for Claude sign-in. |
| `hcaptcha.com`, `*.hcaptcha.com` | Checks the owner's browser. | The sign-in verification can fail. | Optional. In the owner's browser for Claude sign-in. |
| `sso.claude.com` | Handles organization single sign-on. | The organization's sign-in can fail. | Optional. In the owner's browser if using SSO. |
| `mcp-proxy.anthropic.com` | Connects Claude Code to Claude account connectors. | Those connectors cannot be reached. | Optional. For Claude account connectors. Not confirmed as needed for Bridgr answers. |

## If Docker is missing or you serve a domain

| Host | Why it connects | What breaks if blocked | When to allow |
|---|---|---|---|
| `get.docker.com`, `download.docker.com` | Downloads the Linux Docker installer and packages. | The Docker install path in the guide fails. | Optional. When installing Docker Engine this way. Your OS package mirrors may also be needed and follow your OS network policy. |
| `desktop.docker.com` | Downloads Docker Desktop for Mac or Windows. | The Docker Desktop installer cannot download. | Optional. When downloading Docker Desktop. |
| `auth.docker.io`, `registry-1.docker.io`, plus Docker Hub download hosts such as `production.cloudfront.docker.com` | Authenticates and pulls `caddy:2.11-alpine`. | Docker cannot pull the HTTPS service image. | Optional. When pulling Caddy for a domain. Check [Docker's allowlist](https://docs.docker.com/desktop/enterprise/allow-list/) for download hosts. |
| `acme-v02.api.letsencrypt.org` and any configured or fallback certificate provider | Caddy obtains and renews the site's HTTPS certificate. | Automatic certificate issuance or renewal fails if Caddy cannot reach any configured issuer. | Optional. When Caddy manages the domain certificate. See [Caddy's Automatic HTTPS guide](https://caddyserver.com/docs/automatic-https). |
