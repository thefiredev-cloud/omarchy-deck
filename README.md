# Omarchy Deck

Self-hosted Rust status board, touch remote, iPhone/iPad/Apple Watch app, and read-only MCP server that turn local JSON feeds on your Linux box into one control surface.

Built by [Osterkamp Solutions](https://osterkampsolutions.com).

![Today page with sample data](docs/web-today-sample.png)

## Quickstart

Run the web deck locally on bundled sample data (requires Rust and Bash):

```sh
(cd web/rust && cargo build --release)
web/scripts/run-sample.sh
# open the printed http://127.0.0.1:18796/?t=... link
```

Full build instructions, including the Xcode build, the Linux xtool build, and production install: [BUILD.md](BUILD.md).

## What it needs and where data goes

- **Hardware:** any Linux server with systemd. It needs no GPU and no VRAM. The release binary carries the whole web UI inside it. Built and tested on x86-64.
- **Data stays on the box:** collectors write JSON files to local disk. The server reads those files and talks to services on loopback or your LAN (Home Assistant, a local model server, the agent gateway).
- **Outbound calls:** limited to what you install and the weather lookup. Collectors fetch public data (NOAA buoys, FRED rates, Census tables). Weather tries the Omarchy weather script first, which uses wttr.in. If that fails, it tries Home Assistant's forecast, then Open-Meteo (api.open-meteo.com), which receives the place's latitude and longitude. Nothing else leaves the machine by default.
- **Access:** phones and tablets reach the server over HTTPS on your own network or VPN using a token you create on the server.

If you run open models locally (for example gpt-oss or Llama on llama.cpp or vLLM), the Cluster card shows the model server's state from a feed file. The deck itself runs no model.

## How it works

One Rust server reads JSON files that collectors write on your own box, and serves them to a browser, a phone, a watch and AI agents.

```mermaid
flowchart LR
  subgraph b0["Your Linux server"]
    collectors["Collectors<br/>Python scripts on systemd timers"]
    feeds[("Feed files<br/>JSON in the status directory")]
    server["Deck server<br/>Rust, axum, loopback :8796"]
    guard["Role gate<br/>owner, guest allowlist, desk viewer"]
    mcp["Feeds MCP server<br/>Python, FastMCP, read-only"]
  end
  public["Public data<br/>NOAA, FRED, Census, surf buoys"]
  ha["Home Assistant<br/>REST on your LAN"]
  web["Web deck<br/>browser or wall phone, no framework"]
  ios["iPhone and iPad app<br/>SwiftUI"]
  watch["Apple Watch<br/>fixed actions via the phone"]
  agent["AI agent<br/>any MCP client"]
  public -->|"HTTPS fetch"| collectors
  collectors -->|"write JSON"| feeds
  feeds ==>|"read, age, stale flag"| server
  feeds -->|"read"| mcp
  server -.->|"states, scripts"| ha
  guard -->|"allow or 403"| server
  server ==>|"HTTPS via proxy"| web
  server -->|"HTTPS via proxy"| ios
  ios -->|"fixed actions"| watch
  mcp -->|"stdio tools"| agent
```

1. **Collectors write files.** Python scripts on systemd timers fetch public data and write one JSON file each, with `t`, `refresh`, `src` and `errors`.
2. **The server reads them on request.** It trims each file to the fields the page uses and adds `age` and `stale`. Old or missing feeds say "Out of date" or "Not reporting", never zero.
3. **A role gate runs first.** The token cookie names the owner, a guest or a desk viewer. Guests only reach an allowlist. Everything else is 403 before the route runs.
4. **Controls are indexes, not commands.** Keys, workspace switches and Home Assistant scripts come from fixed tables on the server. Each press is rate limited and logged.
5. **The Pad is a trackpad over a WebSocket.** The server starts one small input agent per session (`ydotoold` on Linux, Quartz on the Mac).
6. **Four front ends, one server.** Web deck, iPhone and iPad app, Apple Watch actions through the phone, and a read-only MCP server for AI agents that never writes and never opens a network connection.

Full walkthrough with source paths: [docs/architecture.md](docs/architecture.md).

## Repository layout

| Path | What it is |
|---|---|
| `web/` | Deck server (`web/rust`), web UI (`web/static`), collectors (`web/scripts`), tests |
| `ios/` | SwiftUI app for iPhone, iPad and Apple Watch, plus a Linux test harness and an xtool package |
| `mcp/` | Read-only MCP server over the feed files |
| `samples/` | Synthetic feeds for a local run |

## Stack

- **Server:** Rust 2021, axum 0.8, tokio, reqwest with rustls. Plain HTML, CSS and JavaScript with no framework and no CDN; hls.js is vendored.
- **Collectors:** Python 3 standard library, systemd user timers.
- **iOS:** SwiftUI, WKWebView, StoreKit, WatchConnectivity. iOS 18 and watchOS 11 or later.
- **MCP:** Python with FastMCP over stdio.

## Tests

```sh
(cd web/rust && cargo test --locked && cargo clippy --all-targets --locked)
(cd web && node --test tests/*.test.js && python3 -m unittest discover -s tests && python3 -m unittest discover -s scripts/tests)
(cd mcp && python3 -m venv .venv && .venv/bin/pip install -r requirements.txt && .venv/bin/python -m unittest discover -s tests)
(cd ios && bash scripts/linux-test.sh)
```

## Limits

- Built for one owner on one network. It is not multi-tenant, and any process running as the same user is trusted.
- Some pages expect collectors that are not in this repo (calendar, mail, finance, deadlines). Without their files those pages say "Not reporting".
- The iOS app needs a Mac with Xcode to sign and install. The Linux harness tests only the Foundation code, not SwiftUI or WebKit.
- The xtool build path was not run while preparing this repo.

## License

Copyright 2026 Tanner Osterkamp. All rights reserved. See [LICENSE](LICENSE). The source is public to read; ask before reuse. Third-party parts keep their own licenses: hls.js (Apache 2.0) and the Geist fonts (SIL OFL 1.1).
