<p align="center">
  <img src="images/logo.png" alt="Social Production logo" width="120" height="120">
</p>

<h1 align="center">Social Production</h1>

<p align="center">
  A peer-to-peer network for organizing real work together: projects, events, services and mutual aid, decided by the people doing them.
</p>

<p align="center">
  <a href="https://ui-production-333c.up.railway.app">Try it</a> ·
  <a href="https://github.com/social-production/app/releases/tag/desktop-latest">Desktop app</a> ·
  <a href="https://discord.gg/VvbJ3hhEPb">Discord</a> ·
  <a href="https://www.reddit.com/r/SocialProduction/">Reddit</a>
</p>

---

Social Production helps people find each other and coordinate collective activity outside the logic of markets, wages and private profit. It runs on [Holochain](https://www.holochain.org/): there is no central database and no admin keys. Each person's own device holds their account, and the network starts from one seed node and grows into a network of desktops, small servers and phones.

The peer-to-peer version is live as a **test network**. Data may still be reset while the network's rules change.

## What you can do today

- **Projects and services.** Start production, organisation and software projects, and collective services. Everything starts as a proposal and moves through phases (proposal, plan, activity, close) by member votes.
- **Events and meetups.** Public events, or private ones for invitees or a private community, run together or by their organizers.
- **Plans and activities.** Propose plans, review them against shared values, then schedule activities with roles people can take.
- **Channels and communities.** Topic channels and public or private communities, each with its own picture, settings and votes.
- **Requests and posts.** Ask for help or share news, with comments, likes, shares and quote posts.
- **Chat and calls.** Direct and group chats, a chat for every project and event, and voice calls.
- **Map and Region.** Find activity near you, with times in your own time zone.
- **Fair voting.** Votes stay with real people: suspected bots go to a public review, and a moderator board looks after the platform.
- **Your account, your keys.** A 24-word recovery phrase is your account (passkeys are an optional shortcut). Use it in the browser, or move it to the desktop app, which keeps your data on your own computer and can help run the network.

It works in any browser, installs as an app on phones (PWA), and has a desktop app for Linux, macOS and Windows. English and Russian.

## Repositories

| Repo | What it is |
|---|---|
| [`app`](https://github.com/social-production/app) | **The platform.** Holochain DNAs and zomes (Rust), the seed node and gateway, the SvelteKit app and the Tauri desktop app. Start here. |
| [`assets`](https://github.com/social-production/assets) | Logos, app icons and shared images |
| [`web`](https://github.com/social-production/web) | The first prototype's SvelteKit frontend (FastAPI era). Kept as the design reference while `app` reaches parity. |
| [`web-backend`](https://github.com/social-production/web-backend) | The first prototype's FastAPI backend. Retired. |

## Run it locally

You need [Nix](https://install.determinate.systems). Everything else (Holochain, Rust, Node) comes from the repo's dev shell.

```bash
git clone https://github.com/social-production/app
cd app
nix develop --accept-flake-config   # Holochain, Rust + wasm, Node
npm install
bash scripts/build-happ.sh          # zomes → DNAs → hApp
bash scripts/dev-seed.sh            # a local seed node on :8080 (keep it running)
npm run dev:ui                      # the app, with VITE_SP_GATEWAYS=http://localhost:8080
```

The [`app` README](https://github.com/social-production/app#readme) covers setup, tests and the Holochain binary cache. How it fits together is in [ARCHITECTURE.md](https://github.com/social-production/app/blob/main/docs/ARCHITECTURE.md), and why it is built this way is in the [decision records](https://github.com/social-production/app/tree/main/docs/decisions).

## Roadmap

1. **Web prototype** *(done)*. A conventional backend and PWA that tested the social mechanics: facilitation only, no asset holding.
2. **Peer-to-peer platform** *(now)*. The same features rebuilt on Holochain, live on a test network with a seed node, browser access through gateways and a desktop app.
3. **Seedless network.** Desktops, small servers and phones carry the network themselves, so it keeps running without any one server ([plan](https://github.com/social-production/app/blob/main/docs/plans/SEEDLESS.md)).
4. **Legal entity and funding.** A non-profit foundation, community funding, and coordination of collectively owned physical assets.
5. **Full model.** Shutdown-resistant infrastructure and non-market coordination at scale.

## Get involved

Come say hello on [Discord](https://discord.gg/VvbJ3hhEPb) or [Reddit](https://www.reddit.com/r/SocialProduction/), [try the test network](https://ui-production-333c.up.railway.app), or open an issue in [`app`](https://github.com/social-production/app/issues). The code is open source under AGPL-3.0.
