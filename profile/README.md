<p align="center">
  <img src="images/logo.png" alt="Social Production logo" width="120" height="120">
</p>

<h1 align="center">Social Production</h1>

<p align="center">
  <b>Organise useful work together, for use rather than sale.</b><br>
  A peer-to-peer network for projects, events, services and mutual aid, decided by the people doing them.
</p>

<p align="center">
  <a href="https://ui-production-333c.up.railway.app">Try it</a> ·
  <a href="https://github.com/social-production/app/releases/tag/desktop-latest">Desktop app</a> ·
  <a href="https://discord.gg/VvbJ3hhEPb">Discord</a> ·
  <a href="https://www.reddit.com/r/SocialProduction/">Reddit</a>
</p>

---

Social Production helps people find each other and coordinate collective activity outside the logic of markets, wages and private profit. It runs on [Holochain](https://www.holochain.org/): there is no central database and no admin keys. Each person's own device holds their account, and the network starts from one seed node and grows into a network of desktops, small servers and phones.

The test network is live; its data is reset before launch.

## How it works

One project, start to finish: a community kitchen at Footscray Market. On a phone the row scrolls
sideways.

<table>
  <tr>
    <td align="center" width="20%"><img src="https://raw.githubusercontent.com/social-production/app/main/docs/screenshots/walkthrough/1-propose.png" width="170" alt="The kitchen's proposal: what it is and who has joined"></td>
    <td align="center" width="20%"><img src="https://raw.githubusercontent.com/social-production/app/main/docs/screenshots/walkthrough/2-decide.png" width="170" alt="Two values, each rated from 1 to 10 by every member"></td>
    <td align="center" width="20%"><img src="https://raw.githubusercontent.com/social-production/app/main/docs/screenshots/walkthrough/3-plan.png" width="170" alt="A production plan waiting for members to assess it"></td>
    <td align="center" width="20%"><img src="https://raw.githubusercontent.com/social-production/app/main/docs/screenshots/walkthrough/4-do.png" width="170" alt="Sessions on the calendar, each with roles to take"></td>
    <td align="center" width="20%"><img src="https://raw.githubusercontent.com/social-production/app/main/docs/screenshots/walkthrough/5-share.png" width="170" alt="A confirmed batch of meals and the list of who'd like one"></td>
  </tr>
  <tr>
    <td valign="top"><b>1. Propose</b><br>Anyone proposes what's needed. People join and support it.</td>
    <td valign="top"><b>2. Decide</b><br>Members name the values it should serve and rate how much each matters.</td>
    <td valign="top"><b>3. Plan</b><br>Plans are proposed and voted on against those values.</td>
    <td valign="top"><b>4. Do the work</b><br>Sessions go on the calendar; people take the roles they need.</td>
    <td valign="top"><b>5. Share what's made</b><br>Members confirm each batch, then share it by the plan's rule.</td>
  </tr>
</table>

## What you can do

- **Projects, services, events and meetups.** Everything starts as a proposal and moves through
  its phases by member votes. Anyone can send a service a request.
- **Share what's made.** Batches are confirmed by vote, then handed out by lottery, first come,
  equal shares, open commons or delivery to another project.
- **Hold things in common.** The Commons: holding bodies keep shared tools, gear and funds and
  lend them out, with borrowing, returns and donations on the record.
- **Talk.** Project chats, direct and group messages with photos, files and voice calls,
  comments and threads, notifications and push.
- **Govern the network.** Channels and communities (public or private), elected moderators,
  bot reviews decided by members, and the network's own software changed by vote.
- **Find things nearby.** A map of projects, events and requests, in your own time zone.
- **Your account, your keys.** A 24-word recovery phrase is your account. Link more devices by
  QR code or three words.

It works in any browser and installs on phones, with a desktop app for Windows, macOS and Linux
and Android and iPhone apps on the way. English and Russian.

<p align="center">
  <img src="https://raw.githubusercontent.com/social-production/app/main/docs/screenshots/desktop.png" width="820" alt="The desktop layout: channels on the left, the feed in the middle">
</p>

## Repositories

| Repo | What it is |
|---|---|
| [`app`](https://github.com/social-production/app) | **The platform.** Holochain DNAs and zomes (Rust), the seed node and gateway, the SvelteKit app and the Tauri desktop app. Start here. |
| [`assets`](https://github.com/social-production/assets) | Logos and app icons (the current ones also live in `app`) |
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

1. **Web prototype** *(done)*. A conventional backend and app that tested the social mechanics.
2. **Peer-to-peer platform** *(now)*. The same features rebuilt on Holochain, on a test network
   with a seed node, browser access through gateways, and desktop and phone apps.
3. **Launch.** A fresh network once the phone apps are in the stores ([plan](https://github.com/social-production/app/blob/main/docs/plans/LAUNCH.md)).
4. **Seedless network.** Desktops, small servers and phones carry the network themselves, so it
   keeps running without any one server ([plan](https://github.com/social-production/app/blob/main/docs/plans/SEEDLESS.md)).
5. **Holding bodies and funding.** Legal bodies that hold the Commons, and community funding.

## Get involved

Come say hello on [Discord](https://discord.gg/VvbJ3hhEPb) or [Reddit](https://www.reddit.com/r/SocialProduction/), [try the test network](https://ui-production-333c.up.railway.app), or open an issue in [`app`](https://github.com/social-production/app/issues). The code is open source under AGPL-3.0.
