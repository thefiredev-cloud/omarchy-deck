# How Omarchy Deck works

Omarchy Deck turns JSON files on your own Linux box into a status board and touch remote for a browser, a wall phone, an iPhone, an Apple Watch and AI agents.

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

## 1. Collectors write files

Python scripts run on systemd user timers. Each one fetches public data (NOAA buoys, FRED rates, Census tables, surf cams) and writes one JSON file into the status directory (a `~/.kodros/status`-style folder on local disk). The file carries `t`, `refresh`, `src` and `errors`, so a reader can tell how old it is and what failed.

Source: `web/scripts/deck-feed-*`, `web/scripts/install-ops-feeds`, `web/rust/src/sources.rs`.

## 2. One Rust server reads them

The deck server (axum, one static binary with the web UI inside) listens on loopback port 8796. On each request it reads the feed file, trims it to the fields the page uses, and adds `age` and `stale`. A missing or old feed shows as "Not reporting" or "Out of date", never as a zero.

Source: `web/rust/src/main.rs` (bind and routes), `web/rust/src/sources.rs` (feed table).

## 3. A role gate runs before any route

Every request presents a token cookie. The server maps it to **owner**, **guest** or **desk viewer**. A guest only reaches routes on a fixed allowlist; a desk viewer sees only their own desk. Anything else gets 403 before the route runs.

Source: `web/rust/src/main.rs` (`principal`, guest check), `web/rust/src/guest.rs`.

## 4. Controls go through allowlists

Keys, workspace switches and Home Assistant scripts are indexes into fixed tables on the server. The client never sends an entity id or a shell command. Each press is rate limited and logged. Home Assistant is called over REST on your LAN.

Source: `web/rust/src/ha.rs`, `web/rust/src/actions.rs`.

## 5. Four front ends, one server

- **Web deck**: plain HTML, CSS and JavaScript, no framework, installable as a fullscreen web app.
- **iPhone and iPad**: a SwiftUI shell around the same web deck, one WebKit store per server.
- **Apple Watch**: a short list of fixed actions sent through the phone.
- **AI agents**: a read-only MCP server (Python, FastMCP, stdio) over the same feed files. It never writes and never opens a network connection.

Source: `web/static/`, `ios/OmarchyDeck/`, `ios/OmarchyDeckWatch/`, `mcp/deck_feeds_mcp/`.

## What leaves the machine

Only what collectors fetch and the weather lookup. Phones reach the server over HTTPS on your network or VPN through a reverse proxy you run. Nothing is pushed to a cloud.
