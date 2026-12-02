# Chess runbook

This guide explains how to run the Windows app, browser app, local multiplayer, and the current public web setup.

The browser is not an independent game server. The C# server owns rooms, bot moves, legal-move checks, matchmaking, and online game state. Browser multiplayer works only while the C# server is online.

## 1. Repository map

Run repository commands from the folder containing global.json, Dockerfile, and src.

| Path | Purpose |
| --- | --- |
| src/ChessUI | Windows WPF desktop app |
| src/ChessLogic | Custom rules engine and bot |
| src/Chess.Server | ASP.NET server, browser files, SignalR hub, rooms, and browser bot games |
| src/Chess.Web | Browser UI, browser build script, and browser tests |
| src/Chess.Client | Shared .NET SignalR client used by Windows online play |
| src/Chess.Server.Tests | Server and cross-client integration tests |
| docs | Documentation |

The health endpoint is /health. A healthy response includes status: ok and protocolVersion: 2. The multiplayer SignalR hub is /hubs/game.

## 2. Prerequisites

### Windows development

Install:

1. Git for Windows.
2. .NET SDK 10.0.404 or newer .NET 10 SDK. The repository requests 10.0.404 in global.json.
3. Node.js 24 LTS or newer.
4. Optional: Visual Studio with the .NET desktop development workload.
5. Optional: Docker Desktop for the container route.
6. Optional: Playwright Chromium for end-to-end browser tests.

Check the commands:

    git --version
    dotnet --info
    node --version
    npm --version

The WPF desktop app is Windows-only. The browser server can run on Windows or a compatible Linux host.

### Current public hosting

The public site is https://ayodhettz-chess.vercel.app.

The current setup is Vercel for browser files, a Cloudflare Quick Tunnel for the route to the backend, and a Windows PC running the C# server. Install:

1. Cloudflare cloudflared.
2. The Vercel CLI, either globally or by using npx.
3. Access to the Vercel project that owns ayodhettz-chess.

Cloudflare Quick Tunnels are temporary. Every restart produces a new trycloudflare.com hostname. Vercel must be redeployed with the replacement hostname after every tunnel restart.

## 3. First checkout and build

Clone the project:

    git clone https://github.com/ayodhettz/Chess.git
    Set-Location Chess

Restore dependencies:

    npm ci --prefix src/Chess.Web --ignore-scripts
    dotnet restore src/Chess.sln

Build all projects:

    dotnet build src/Chess.sln --configuration Release -p:TreatWarningsAsErrors=true

The server build runs the browser build and creates src/Chess.Server/wwwroot. That directory is generated and ignored by Git.

If npm ci fails, ensure Node is version 24 or newer. If .NET chooses the wrong SDK, run dotnet --list-sdks and install the needed .NET 10 SDK.

## 4. Run the Windows desktop app

From the repository root:

    dotnet run --project src/ChessUI/ChessUI.csproj --configuration Release

The New Game window supports:

- Computer: play the custom C# bot as White or Black, in Standard or Crazyhouse.
- Local two-player: two people share the Windows board.
- Play online: create or join server-owned online rooms.
- Open saved game: load a .chess.json save.

In Visual Studio, open src/Chess.sln, select ChessUI as the startup project, and press F5.

Create a portable Windows release:

    dotnet publish src/ChessUI/ChessUI.csproj --configuration Release --runtime win-x64 --self-contained true --output .\publish\Chess-win-x64 -p:TreatWarningsAsErrors=true

Copy the complete publish\Chess-win-x64 folder to another Windows PC and run ChessUI.exe. Do not copy only the executable.

## 5. Run the browser app locally

Use one PowerShell window and leave it running:

    npm ci --prefix src/Chess.Web --ignore-scripts
    dotnet run --project src/Chess.Server/Chess.Server.csproj --urls http://127.0.0.1:5080

Open http://127.0.0.1:5080 in a browser on the same computer.

To test friend multiplayer:

1. Select Standard or Crazyhouse.
2. Select Play a friend, choose a colour, then select Create room.
3. Copy the invitation.
4. Open it in Incognito/InPrivate mode, a separate browser profile, or another reachable device.
5. Select Join game.

Do not use two tabs in the same normal browser profile as two players. The browser uses session storage for its private seat credential, so the second tab can replace the original seat connection.

Check the server without the UI:

    Invoke-RestMethod http://127.0.0.1:5080/health

Stop the server with Ctrl+C. Stopping it ends all rooms because rooms are held in memory.

## 6. Use the Windows app and browser together locally

Start the server from section 5. Then:

1. Create a room in the browser at http://127.0.0.1:5080.
2. Start the Windows app.
3. Select Play online.
4. Set Server address to http://127.0.0.1:5080.
5. Paste the room code or full invitation.
6. Select Join game.

The Windows app accepts HTTP only for loopback addresses such as localhost and 127.0.0.1. It requires HTTPS for every non-localhost server.

## 7. Browser multiplayer on a trusted local network

This enables browser-to-browser play on local Wi-Fi/Ethernet. It does not provide HTTPS and is unsuitable for public internet access.

1. Find the host computer's active IPv4 address:

       ipconfig

   Example: 192.168.1.50.

2. Start the server on every local IPv4 interface:

       dotnet run --project src/Chess.Server/Chess.Server.csproj --urls http://0.0.0.0:5080

3. If Windows Firewall asks, allow private-network access. If required, add a private-network inbound TCP rule for port 5080 through Windows Defender Firewall.

4. On every browser device, open:

       http://192.168.1.50:5080

5. Create and join a room normally.

Use the same LAN address on every device. Localhost on a second computer means that second computer, not the host.

The Windows app cannot join this plain-HTTP LAN URL from another computer. Use browsers on both LAN devices or use the public HTTPS setup.

## 8. Public deployment: Vercel + Cloudflare Quick Tunnel + Windows backend

### How it works

    Browser or Windows app
              |
              | HTTPS
              v
    Vercel public site
              |
              | rewrite of /hubs and /health
              v
    Cloudflare Quick Tunnel
              |
              | HTTP to 127.0.0.1:5081
              v
    Chess.Server on host PC
              |
              v
    In-memory rooms and custom bot

Vercel does not host the C# game server or bot. The host PC does. Vercel only serves browser files and proxies the hub and health endpoints through the tunnel.

Public multiplayer stops when any of these stop:

- the host PC;
- the Chess.Server process;
- the cloudflared process;
- the host internet connection;
- the Vercel deployment pointing to an older Quick Tunnel hostname.

### 8.1 Publish a self-contained backend

From the repository root:

    npm ci --prefix src/Chess.Web --ignore-scripts
    dotnet publish src/Chess.Server/Chess.Server.csproj --configuration Release --runtime win-x64 --self-contained true --output C:\Chess\server -p:TreatWarningsAsErrors=true

C:\Chess\server is an example stable location. You may use another local folder.

### 8.2 Start the backend

Open a dedicated PowerShell window:

    Set-Location C:\Chess\server
    .\Chess.Server.exe --urls http://127.0.0.1:5081 --PublicOrigin=https://ayodhettz-chess.vercel.app

Keep this terminal open. PublicOrigin must exactly match the public browser address: HTTPS only, with no path, query, fragment, credentials, or alternate hostname.

Verify it in another terminal:

    Invoke-RestMethod http://127.0.0.1:5081/health

### 8.3 Start a Quick Tunnel

Open another dedicated PowerShell window:

    cloudflared tunnel --url http://127.0.0.1:5081 --no-autoupdate

Cloudflared prints a URL similar to:

    https://example-name.trycloudflare.com

Copy the complete HTTPS origin. Do not append /hubs/game.

Verify it before changing Vercel:

    Invoke-RestMethod https://example-name.trycloudflare.com/health

If that does not return status ok, fix the local server or Cloudflare tunnel before continuing.

### 8.4 Prepare a Vercel deployment directory

Keep Vercel metadata and generated assets outside the Git repository:

    New-Item -ItemType Directory -Force C:\Chess\vercel-public | Out-Null
    New-Item -ItemType Directory -Force C:\Chess\vercel-public\public | Out-Null

From the repository root, build and copy browser assets:

    npm run build --prefix src/Chess.Web
    Copy-Item .\src\Chess.Server\wwwroot\* C:\Chess\vercel-public\public -Recurse -Force

The Vercel/Cloudflare proxy requires SignalR long polling. Change only the copied deployment artifact, never source src/Chess.Web/app/app.js:

    $app = 'C:\Chess\vercel-public\public\app.js'
    $contents = Get-Content -LiteralPath $app -Raw
    $from = ".withUrl('/hubs/game')"
    $to = ".withUrl('/hubs/game', { transport: signalR.HttpTransportType.LongPolling })"
    if (-not $contents.Contains($from)) { throw 'Expected SignalR configuration was not found.' }
    $contents.Replace($from, $to) | Set-Content -LiteralPath $app

Create C:\Chess\vercel-public\vercel.json. Replace both example hostname values with the current Quick Tunnel hostname:

    {
      "$schema": "https://openapi.vercel.sh/vercel.json",
      "framework": null,
      "outputDirectory": "public",
      "rewrites": [
        {
          "source": "/hubs/:path*",
          "destination": "https://example-name.trycloudflare.com/hubs/:path*"
        },
        {
          "source": "/health",
          "destination": "https://example-name.trycloudflare.com/health"
        }
      ],
      "headers": [
        {
          "source": "/:path*",
          "headers": [
            {
              "key": "Content-Security-Policy",
              "value": "default-src 'self'; script-src 'self'; style-src 'self'; img-src 'self'; font-src 'self'; connect-src 'self' ws: wss:; object-src 'none'; base-uri 'none'; frame-ancestors 'none'; form-action 'self'"
            },
            { "key": "X-Content-Type-Options", "value": "nosniff" },
            { "key": "Referrer-Policy", "value": "no-referrer" },
            { "key": "Cache-Control", "value": "no-store" }
          ]
        }
      ]
    }

Before deployment, inspect both rewrite destinations. A stale Quick Tunnel hostname is the normal reason a public page loads while multiplayer fails.

### 8.5 Link and deploy Vercel

Run these commands from the deployment directory:

    Set-Location C:\Chess\vercel-public
    npx --yes vercel login
    npx --yes vercel link
    npx --yes vercel deploy --prod --yes

At Vercel link, choose the existing ayodhettz-chess project. Vercel writes .vercel metadata in this deployment folder. Never commit that folder or Vercel tokens.

### 8.6 Verify the public app

After each public deployment:

1. Open https://ayodhettz-chess.vercel.app/health. It must return status ok.
2. Open https://ayodhettz-chess.vercel.app.
3. Create a private Standard room.
4. Join it from Incognito/InPrivate mode or another device.
5. Play moves from both sides and reload one tab.
6. Start a browser computer game and verify the bot replies.
7. Optionally verify Find a match from two independent browser sessions.
8. If Crazyhouse changed, capture a piece and test one drop.

### 8.7 Restart recovery

Use this after Windows reboots, a terminal closes, the network changes, Cloudflare restarts, or browser multiplayer stops:

1. Start the backend using section 8.2.
2. Start a new Quick Tunnel using section 8.3.
3. Verify local and tunnel health endpoints.
4. Replace the old hostname in C:\Chess\vercel-public\vercel.json.
5. Rebuild and copy browser assets if the code changed.
6. Run npx --yes vercel deploy --prod --yes.
7. Complete section 8.6.

A backend restart ends every active room, bot game, private seat recovery token, and random-match queue entry. Players must create new rooms. This is expected because rooms are process-local.

## 9. Docker and Render alternative

The repository contains Dockerfile and render.yaml for a single Linux server that serves browser files and multiplayer together.

Run the container locally:

    docker build -t chess-online .
    docker run --rm --publish 5080:8080 chess-online

Open http://127.0.0.1:5080.

For Render, read docs/public-hosting.md. The previously used account requested payment-card details even for the free workflow. Do not add a paid method merely to use this guide. If using another HTTPS host, set RENDER_EXTERNAL_URL or PublicOrigin to the exact externally visible HTTPS origin.

## 10. Tests before sharing or deployment

From the repository root:

    dotnet test src/Chess.sln --configuration Release -p:TreatWarningsAsErrors=true
    npm test --prefix src/Chess.Web

Install Chromium once for Playwright:

    npx --prefix src/Chess.Web playwright install chromium

Run browser integration tests. Without CHESS_BASE_URL, Playwright starts a local server:

    npm run test:e2e --prefix src/Chess.Web

To test an already-running local server:

    $env:CHESS_BASE_URL = 'http://127.0.0.1:5080'
    npm run test:e2e --prefix src/Chess.Web
    Remove-Item Env:CHESS_BASE_URL

Do not routinely run end-to-end tests against the public site; they create real temporary rooms. Use the manual public verification in section 8.6 instead.

## 11. Troubleshooting

| Symptom | Cause | Resolution |
| --- | --- | --- |
| Public page opens but Create room or Join game fails | Vercel points to an expired Quick Tunnel or backend is stopped | Follow section 8.7 |
| Public /health is not ok | Vercel rewrite target is stale or unreachable | Verify backend and tunnel health, then update vercel.json and redeploy |
| /hubs/game returns HTTP 403 | PublicOrigin differs from browser origin | Restart backend with the exact Vercel origin |
| Friend cannot open local game | Link uses localhost, firewall blocks port, or no public host exists | Use section 7 or section 8 |
| Windows app rejects a server URL | Plain HTTP is used off localhost | Use localhost HTTP only locally; use public HTTPS elsewhere |
| Room disappears after restart | Rooms live only in memory | Create a new room |
| Opponent shows offline | Their device disconnected or the same seat resumed elsewhere | Restore their connection; do not duplicate a browser session |
| Bot does not reply | Backend is offline, restarting, or searching | Check the backend terminal and health endpoint |
| .NET selects wrong SDK | Required SDK is absent | Install the .NET 10 SDK in global.json |
| Browser build fails | Dependencies are absent | Run npm ci --prefix src/Chess.Web --ignore-scripts |

## 12. Public-host checklist

Before inviting players:

- [ ] The host PC is awake and online.
- [ ] The backend terminal runs and local health is ok.
- [ ] The Cloudflare terminal runs and tunnel health is ok.
- [ ] Vercel rewrites name the current Quick Tunnel hostname.
- [ ] Public health is ok.
- [ ] A room can be created and joined from two independent browser sessions.
- [ ] Checks passed for the deployed commit.

Keep both backend and Cloudflare terminal windows open while public multiplayer is needed.

