# Splashtop plugin for Claude

Ask Claude about your Splashtop data in plain language: computers and inventory, members and
access, patches and vulnerabilities, remote sessions, alerts and endpoint security, update logs,
and team history. Access is read-only and limited to the data your Splashtop role can view.

Sign in to the server for your region:

- `splashtop` (Global): `https://mcp.splashtop.com/mcp`
- `splashtop-eu` (EU): `https://mcp.splashtop.eu/mcp`
- `splashtop-oc` (OC): `https://mcp.splashtop.nr/mcp`

## Data handling

- All three servers are operated by Splashtop Inc. `mcp.splashtop.nr` serves the OC region.
- You sign in with your Splashtop account through Splashtop's OAuth, only on your region's server.
  `splashtop-open-api-agent` is Splashtop's public OAuth client ID, not a secret.
- When you ask a question, Claude sends the request to that server, which returns only the matching
  data your Splashtop role can view. This may include user names, email addresses, computer names,
  IP addresses, installed software, file names, chat transcripts, vulnerability details, and member
  invitation links.
- The plugin contains no other code and sends data nowhere else.

## Privacy

See [Splashtop's privacy policy](https://www.splashtop.com/legal/privacy-policy).

## License

Apache-2.0
