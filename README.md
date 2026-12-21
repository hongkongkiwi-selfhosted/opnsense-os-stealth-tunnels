# OPNsense Stealth Tunnels — Preset Lists

Auto-generated multi-format GeoIP & split-tunnel rule lists. Last updated: `2026-12-21T11:31:04Z`.

Base raw URL: `https://raw.githubusercontent.com/hongkongkiwi-selfhosted/opnsense-os-stealth-tunnels/lists/<format>/<category>/<id>.<ext>`

## Formats

| Format | Extension | Use With |
|--------|-----------|----------|
| `plain` | `.txt` | OPNsense Firewall Alias (URL Table), scripts |
| `clash` | `.yaml` | Clash, Mihomo, Clash Verge, Stash |
| `singbox` | `.json` | sing-box, SFA, SFI, Hiddify |
| `surge` | `.list` | Surge (iOS/macOS) |
| `qx` | `.list` | Quantumult X |
| `loon` | `.list` | Loon |
| `shadowrocket` | `.list` | Shadowrocket |
| `amnezia` | `.json` | AmneziaVPN split-tunnel import |
| `wireguard` | `.txt` | WireGuard / AmneziaWG `AllowedIPs` |
| `xray` | `.json` | Xray / V2RayN / V2RayNG routing rule |

## Lists

| Category | ID | Name | Policy | IPv4 | IPv6 | Domains |
|----------|----|------|--------|-----:|-----:|--------:|
| `countries` | `cn` | China (CN) | `DIRECT` | 5642 | 2139 | 0 |
| `countries` | `us` | United States (US) | `PROXY` | 43120 | 20286 | 0 |
| `countries` | `hk` | Hong Kong (HK) | `PROXY` | 8454 | 3183 | 0 |
| `countries` | `tw` | Taiwan (TW) | `PROXY` | 2427 | 2380 | 0 |
| `countries` | `jp` | Japan (JP) | `PROXY` | 11625 | 5140 | 0 |
| `countries` | `sg` | Singapore (SG) | `PROXY` | 8752 | 6621 | 0 |
| `countries` | `kr` | South Korea (KR) | `PROXY` | 3855 | 1618 | 0 |
| `countries` | `gb` | United Kingdom (GB) | `PROXY` | 26176 | 8438 | 0 |
| `countries` | `de` | Germany (DE) | `PROXY` | 26719 | 11840 | 0 |
| `countries` | `fr` | France (FR) | `PROXY` | 15844 | 5661 | 0 |
| `countries` | `nl` | Netherlands (NL) | `PROXY` | 16389 | 5642 | 0 |
| `countries` | `ca` | Canada (CA) | `PROXY` | 15830 | 6778 | 0 |
| `countries` | `au` | Australia (AU) | `PROXY` | 10918 | 5229 | 0 |
| `countries` | `nz` | New Zealand (NZ) | `PROXY` | 2287 | 1347 | 0 |
| `countries` | `in` | India (IN) | `PROXY` | 13508 | 6253 | 0 |
| `countries` | `ru` | Russia (RU) | `PROXY` | 11815 | 11675 | 0 |
| `countries` | `ir` | Iran (IR) | `PROXY` | 1890 | 660 | 0 |
| `countries` | `br` | Brazil (BR) | `PROXY` | 11039 | 12603 | 0 |
| `countries` | `mx` | Mexico (MX) | `PROXY` | 4413 | 1865 | 0 |
| `countries` | `id` | Indonesia (ID) | `PROXY` | 6749 | 4356 | 0 |
| `countries` | `vn` | Vietnam (VN) | `PROXY` | 2271 | 1540 | 0 |
| `countries` | `th` | Thailand (TH) | `PROXY` | 2106 | 1486 | 0 |
| `countries` | `my` | Malaysia (MY) | `PROXY` | 2736 | 1261 | 0 |
| `countries` | `ph` | Philippines (PH) | `PROXY` | 2185 | 1186 | 0 |
| `countries` | `ae` | United Arab Emirates (AE) | `PROXY` | 2962 | 1997 | 0 |
| `countries` | `tr` | Turkey (TR) | `PROXY` | 3429 | 2376 | 0 |
| `countries` | `ch` | Switzerland (CH) | `PROXY` | 5977 | 2476 | 0 |
| `countries` | `se` | Sweden (SE) | `PROXY` | 6389 | 3443 | 0 |
| `countries` | `pl` | Poland (PL) | `PROXY` | 8243 | 3393 | 0 |
| `countries` | `ua` | Ukraine (UA) | `PROXY` | 4585 | 2354 | 0 |
| `countries` | `za` | South Africa (ZA) | `PROXY` | 3495 | 1422 | 0 |
| `countries` | `it` | Italy (IT) | `PROXY` | 9621 | 3244 | 0 |
| `countries` | `eu` | EU Core Aggregate | `PROXY` | 65183 | 30864 | 0 |
| `countries` | `asia-east` | East Asia Aggregate | `PROXY` | 29018 | 17462 | 0 |
| `split-tunnel` | `lan-private` | LAN & Private Networks | `DIRECT` | 16 | 12 | 132 |
| `split-tunnel` | `china-direct-ip` | China Direct IPs | `DIRECT` | 5642 | 2139 | 0 |
| `split-tunnel` | `china-direct-domains` | China Direct Domains | `DIRECT` | 0 | 0 | 107723 |
| `split-tunnel` | `gfw-proxy-domains` | GFW Proxy Domains | `PROXY` | 0 | 0 | 4493 |
| `split-tunnel` | `china-apple-direct` | Apple China CDN Direct | `DIRECT` | 0 | 0 | 170 |
| `ai` | `ai-all` | All AI Services | `PROXY` | 383 | 1 | 305 |
| `ai` | `openai` | OpenAI / ChatGPT | `PROXY` | 382 | 0 | 47 |
| `ai` | `anthropic` | Anthropic / Claude | `PROXY` | 1 | 1 | 22 |
| `ai` | `google-ai` | Google Gemini & AI | `PROXY` | 0 | 0 | 59 |
| `ai` | `github-copilot` | GitHub Copilot | `PROXY` | 0 | 0 | 52 |
| `ai` | `cursor-codeium` | Cursor, Windsurf & AI IDEs | `PROXY` | 0 | 0 | 11 |
| `ai` | `perplexity-xai` | Perplexity, xAI & More AI | `PROXY` | 0 | 0 | 256 |
| `streaming` | `streaming-all` | All International Streaming | `PROXY` | 0 | 0 | 703 |
| `streaming` | `netflix` | Netflix | `PROXY` | 0 | 0 | 32 |
| `streaming` | `youtube` | YouTube | `PROXY` | 0 | 0 | 182 |
| `streaming` | `disney-plus` | Disney+ | `PROXY` | 0 | 0 | 236 |
| `streaming` | `spotify` | Spotify | `PROXY` | 0 | 0 | 32 |
| `streaming` | `tiktok` | TikTok | `PROXY` | 0 | 0 | 60 |
| `streaming` | `twitch` | Twitch | `PROXY` | 0 | 0 | 36 |
| `streaming` | `bbc-iplayer` | BBC iPlayer | `PROXY` | 0 | 0 | 36 |
| `streaming` | `hbo-max` | Max / HBO Max | `PROXY` | 0 | 0 | 90 |
| `streaming` | `bilibili` | Bilibili (Direct) | `DIRECT` | 0 | 0 | 120 |
| `social-gaming` | `telegram` | Telegram | `PROXY` | 8 | 4 | 27 |
| `social-gaming` | `discord` | Discord | `PROXY` | 0 | 0 | 29 |
| `social-gaming` | `whatsapp` | WhatsApp | `PROXY` | 0 | 0 | 14 |
| `social-gaming` | `x-twitter` | X / Twitter | `PROXY` | 0 | 0 | 27 |
| `social-gaming` | `meta-instagram` | Meta / Instagram / Facebook | `PROXY` | 0 | 0 | 557 |
| `social-gaming` | `reddit` | Reddit | `PROXY` | 0 | 0 | 15 |
| `social-gaming` | `steam` | Steam | `PROXY` | 0 | 0 | 70 |
| `social-gaming` | `gaming-consoles` | Gaming Consoles & Riot/Epic | `PROXY` | 0 | 0 | 278 |
| `adblock-privacy` | `ads-hagezi-light` | HaGeZi Light Adblock | `REJECT` | 0 | 0 | 13 |
| `adblock-privacy` | `ads-oisd-small` | OISD Small Blocklist | `REJECT` | 0 | 0 | 69124 |
| `adblock-privacy` | `ads-adguard` | AdGuard / Reject List | `REJECT` | 0 | 0 | 217733 |
| `adblock-privacy` | `malware-phishing` | Malware & Phishing (HaGeZi TIF Mini) | `REJECT` | 0 | 0 | 0 |
| `adblock-privacy` | `trackers-telemetry` | OS & App Trackers / Telemetry | `REJECT` | 0 | 0 | 39930 |
| `cloud-dev` | `github` | GitHub | `PROXY` | 0 | 0 | 70 |
| `cloud-dev` | `google` | Google Services | `PROXY` | 0 | 0 | 1106 |
| `cloud-dev` | `apple` | Apple Services | `DIRECT` | 0 | 0 | 1825 |
| `cloud-dev` | `microsoft` | Microsoft & Azure | `PROXY` | 0 | 0 | 886 |
| `cloud-dev` | `cloudflare` | Cloudflare | `PROXY` | 17 | 7 | 76 |
| `cloud-dev` | `aws` | Amazon Web Services (AWS) | `PROXY` | 0 | 0 | 229 |
| `ai` | `deepseek-cn-ai` | DeepSeek & China AI | `DIRECT` | 0 | 0 | 12 |
| `ai` | `ai-media-hubs` | AI Media & Inference Hubs | `PROXY` | 0 | 0 | 19 |
| `regional-media` | `jp-media` | Japan Streaming & Media | `PROXY` | 0 | 0 | 56 |
| `regional-media` | `uk-media` | UK Streaming & Media | `PROXY` | 0 | 0 | 8 |
| `regional-media` | `us-media` | US Streaming & Media | `PROXY` | 0 | 0 | 8 |
| `regional-media` | `tw-hk-media` | Taiwan & Hong Kong Media | `PROXY` | 0 | 0 | 6 |
| `regional-media` | `kr-media` | South Korea Streaming & Media | `PROXY` | 0 | 0 | 6 |
| `social-gaming` | `line-kakao` | LINE & Kakao | `PROXY` | 0 | 0 | 23 |
| `social-gaming` | `signal` | Signal Messenger | `PROXY` | 0 | 0 | 3 |
| `social-gaming` | `vr-meta-quest` | Meta Quest / VR | `PROXY` | 0 | 0 | 4 |
| `cloud-dev` | `package-registries` | Developer Package Registries | `PROXY` | 0 | 0 | 13 |
| `cloud-dev` | `vps-clouds` | VPS & Cloud Providers | `PROXY` | 0 | 0 | 6 |
| `finance-shopping` | `crypto-exchanges` | Crypto Exchanges | `PROXY` | 0 | 0 | 9 |
| `finance-shopping` | `jp-shopping` | Japan Retail & Payments | `PROXY` | 0 | 0 | 7 |
