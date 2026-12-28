# clash-rules

Minimal personal custom Mihomo / Clash Verge Rev rule-sets (`behavior: classical`).

Rules already covered by actively maintained third-party repositories are intentionally **not** duplicated here:

- `MetaCubeX/meta-rules-dat` (`.mrs` binary format): `private`, `cn`, `gfw`, `geolocation-!cn`, `google`, `youtube`, `github`, `docker`, `openai`, `telegram`, `tailscale`, `geoip/us`
- `VPSDance/ai-proxy-rules`: `anthropic`, `cursor`, `x-ai`, `augment-code`, `google-ai`
- `Loyalsoldier/clash-rules`: `applications`

Only personal overrides, custom desktop processes, and unlisted domains stay in this repo. Sensitive entries (home IPs, private LAN CIDRs, VPN gateways, internal domains, keys, subscription URLs) stay strictly local.

## Rule Sets

| File | Purpose | Target |
| --- | --- | --- |
| `rules/remote-mesh.yaml` | Remote desktop and mesh VPN tools (Tailscale, EasyTier, ZeroTier, ToDesk, RustDesk, GameViewer) | `DIRECT` |
| `rules/reject.yaml` | Custom blocked telemetry / ad domains | `REJECT` |
| `rules/google-translate.yaml` | Chrome built-in translation override | `Google翻译` |
| `rules/download.yaml` | Large download / package CDN override | `Download` |
| `rules/proxy-manual.yaml` | Manual proxy overrides, DoH IPs, and DNS leak-test domains | `手动选择` |
| `rules/direct-apps.yaml` | Domestic desktop apps and API relay edge routes | `DIRECT` |
| `rules/ai-relays.yaml` | Public AI API relay domains not in upstream lists | `Claude` |

## Evaluation Order

1. Local private rules (EasyConnect, EasyTier, Tailscale CIDRs, WireGuard LAN, personal domains, home IP)
2. `remote-mesh` (must precede `download` and `proxy-manual` so mesh/remote daemons never get hijacked)
3. `reject`
4. `google-translate` (must precede `MetaCubeX` `google`)
5. `download` (must precede `MetaCubeX` `tailscale` and `ai-relays`)
6. `proxy-manual` (must precede `MetaCubeX` `tailscale` and `google`)
7. `direct-apps` (must precede `ai-relays` for `edgeone.route.reclaude.ai`)
8. `ai-relays`
9. Third-party rule-sets (`VPSDance`, `MetaCubeX`, `Loyalsoldier`)
