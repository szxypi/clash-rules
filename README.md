# clash-rules

Personal public Mihomo / Clash Verge Rev custom rule-sets (`behavior: classical`).

Only non-sensitive, reusable rules are stored here. Private LAN CIDRs, home IPs, VPN gateways, internal domains, subscription URLs, and keys stay strictly in local configuration.

## Rule Sets

| File | Purpose | Recommended Target |
| --- | --- | --- |
| `rules/reject.yaml` | Custom blocked telemetry / ad domains | `REJECT` |
| `rules/google-translate.yaml` | Chrome built-in translation domains | Low-latency Asia group |
| `rules/github-custom.yaml` | GitHub core and release asset domains | `Github` |
| `rules/download.yaml` | Large downloads and package CDNs | `Download` |
| `rules/proxy-manual.yaml` | General proxy domains, processes, DoH IPs, and DNS leak-test sites | `🚀手动选择` |
| `rules/direct-apps.yaml` | Desktop apps and domains that should bypass proxy | `DIRECT` |
| `rules/ai-google.yaml` | Cursor and xAI / Grok custom rules | `Google` |
| `rules/ai-anthropic.yaml` | Anthropic / Claude / MCP / API relay rules | `AI-PROXY` |

## Evaluation Order

Keep exact precedence when referencing these rule-sets in `rules`:

1. Local private rules (LAN, VPN, personal domains, home IP)
2. `reject`
3. `google-translate`
4. `github-custom`
5. `download` (must precede `direct-apps` for `pkgs.tailscale.com` and `ai-anthropic` for `dl.reclaude.ai`)
6. `proxy-manual` (must precede `direct-apps` for `tailscale.com` and `www.tailscale.com`)
7. `direct-apps` (must precede `ai-anthropic` for `edgeone.route.reclaude.ai`)
8. `ai-google`
9. `ai-anthropic`
