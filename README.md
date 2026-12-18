<div align="center" width="100%">
    <img src="./frontend/public/icon.svg" width="128" alt="" />
</div>

# Dockge

> [!WARNING]
> **Deprecated:** This fork of Dockge (`rahbut/dockge`) is deprecated and is no longer actively maintained in favour of **[Docking](https://github.com/rahbut/docking)** — a lightweight, MIT-licensed Docker & Compose workbench built to succeed it.
>
> Docking keeps the same file-first `compose.yaml` workflow (so it can point directly at your existing stacks directory, such as `/opt/stacks`) while adding container, image, volume, and network management, live stats, scheduled update checks, multi-host management, built-in CVE scanning with Safe-Pull, UI self-updates, and Passkey auth.
>
> Head over to [github.com/rahbut/docking](https://github.com/rahbut/docking) to get started.

A fancy, easy-to-use and reactive self-hosted docker compose.yaml stack-oriented manager.

> **This is a fork of [louislam/dockge](https://github.com/louislam/dockge).** The backend has been rewritten in Go (no Node.js runtime required) and the frontend has been fully modernised — Pinia state management, Vue Composition API throughout, strict TypeScript, and a responsive layout that works on narrow screens. See [What's different](#this-fork) for details.

[![GitHub Repo stars](https://img.shields.io/github/stars/rahbut/dockge?logo=github&style=flat)](https://github.com/rahbut/dockge) [![GitHub last commit (branch)](https://img.shields.io/github/last-commit/rahbut/dockge/main?logo=github)](https://github.com/rahbut/dockge/commits/main/)

<img src="https://github.com/louislam/dockge/assets/1336778/26a583e1-ecb1-4a8d-aedf-76157d714ad7" width="900" alt="" />

View Video: https://youtu.be/AWAlOQeNpgU?t=48

## ⭐ Features

- 🧑‍💼 Manage your `compose.yaml` files
  - Create/Edit/Start/Stop/Restart/Delete
  - Update Docker Images
- ⌨️ Interactive Editor for `compose.yaml`
- 🦦 Interactive Web Terminal
- 🕷️ (1.4.0 🆕) Multiple agents support - You can manage multiple stacks from different Docker hosts in one single interface
- 🏪 Convert `docker run ...` commands into `compose.yaml`
- 📙 File based structure - Dockge won't kidnap your compose files, they are stored on your drive as usual. You can interact with them using normal `docker compose` commands

<img src="https://github.com/louislam/dockge/assets/1336778/cc071864-592e-4909-b73a-343a57494002" width=300 />

- 🚄 Reactive - Everything is just responsive. Progress (Pull/Up/Down) and terminal output are in real-time
- 🐣 Easy-to-use & fancy UI - If you love Uptime Kuma's UI/UX, you will love this one too

![](https://github.com/louislam/dockge/assets/1336778/89fc1023-b069-42c0-a01c-918c495f1a6a)

## What's different

This repository is a fork of [louislam/dockge](https://github.com/louislam/dockge) with a significantly reworked frontend and a rewritten backend in Go.

**Frontend changes:**
- Migrated from Vue 3 Options API to Composition API (`<script setup>`) throughout
- Replaced ad-hoc `$root`/`$parent` state with [Pinia](https://pinia.vuejs.org/) stores
- Responsive layout — collapsible sidebar, slide-over drawer on narrow screens, tabbed Compose detail pane on mobile
- Full TypeScript strict mode with `vue-tsc` — zero type errors
- ESLint clean — passes the upstream CI lint check without modifications

**Backend changes:**
- Original Node.js/TypeScript backend replaced with a Go binary
- Single self-contained executable — no Node.js runtime required at deployment
- Faster startup, lower memory footprint, simpler distribution

**Image:**
- Upstream is built on the Node.js 22 runtime image (~720 MB uncompressed)
- This fork uses `gcr.io/distroless/base-debian12` as the base — containing only glibc, CA certificates, and tzdata; no shell, no package manager, no Node.js runtime
- Significantly smaller image with a substantially reduced attack surface

**Architecture:**
- Supported: `linux/amd64`, `linux/arm64`, `linux/arm/v7`

## 🔧 How to Install

Requirements:
- [Docker](https://docs.docker.com/engine/install/) 20+ / Podman
- (Podman only) podman-docker (Debian: `apt install podman-docker`)
- OS:
  - Major Linux distros that can run Docker/Podman such as:
     - ✅ Ubuntu
     - ✅ Debian (Bullseye or newer)
     - ✅ Raspbian (Bullseye or newer)
     - ✅ CentOS
     - ✅ Fedora
     - ✅ ArchLinux
  - ❌ Debian/Raspbian Buster or lower is not supported
  - ❌ Windows is not supported
- Arch: `amd64` (x86_64), `arm64`, `arm/v7` (32-bit)

### Basic

- Default Stacks Directory: `/opt/stacks`
- Default Port: 5001

> **Tip:** placing Dockge's own `compose.yaml` inside the stacks directory (as shown below) lets you upgrade Dockge directly from the UI — no shell access required. See [Self-upgrade via the UI](#self-upgrade-via-the-ui).

```
# Create the stacks directory and Dockge's own stack folder within it
mkdir -p /opt/stacks/dockge
cd /opt/stacks/dockge

# Download the compose.yaml
curl https://raw.githubusercontent.com/rahbut/dockge/main/compose.yaml --output compose.yaml

# Start the server
docker compose up -d

# If you are using docker-compose V1 or Podman
# docker-compose up -d
```

Dockge is now running on http://localhost:5001

## How to Update

### Self-upgrade via the UI

If your Dockge `compose.yaml` is stored inside the managed stacks directory (e.g. `/opt/stacks/dockge/compose.yaml`), Dockge can upgrade itself without any shell access.

- **About page** — go to Settings → About; an **Upgrade Dockge** button appears (highlighted in amber when a new image is available). Click it to pull the latest image and restart automatically.
- **Stack page** — open the `dockge` stack and click the **Update** button in the action bar, just like any other stack.

In both cases Dockge pulls the new image with full progress output visible in the terminal pane, sends a confirmation, then restarts into the new container. The browser reconnects automatically once the new container is ready.

> **Note:** the shipped `compose.yaml` uses `restart: unless-stopped`, which is recommended but not required for the self-upgrade to work.

### Manual update

```bash
cd /opt/stacks/dockge
docker compose pull && docker compose up -d
```

## Screenshots

![](https://github.com/louislam/dockge/assets/1336778/e7ff0222-af2e-405c-b533-4eab04791b40)


![](https://github.com/louislam/dockge/assets/1336778/7139e88c-77ed-4d45-96e3-00b66d36d871)

![](https://github.com/louislam/dockge/assets/1336778/f019944c-0e87-405b-a1b8-625b35de1eeb)

![](https://github.com/louislam/dockge/assets/1336778/a4478d23-b1c4-4991-8768-1a7cad3472e3)


## Motivations

- I have been using Portainer for some time, but for the stack management, I am sometimes not satisfied with it. For example, sometimes when I try to deploy a stack, the loading icon keeps spinning for a few minutes without progress. And sometimes error messages are not clear.
- Try to develop with ES Module + TypeScript

If you love this project, please consider giving it a ⭐.


## 🗣️ Community and Contribution

### Bug Report
https://github.com/rahbut/dockge/issues

### Ask for Help / Discussions
https://github.com/rahbut/dockge/discussions

### Translation
If you want to translate Dockge into your language, please read [Translation Guide](https://github.com/rahbut/dockge/blob/main/frontend/src/lang/README.md)


## FAQ

#### "Dockge"?

"Dockge" is a coinage word which is created by myself. I originally hoped it sounds like `Dodge`, but apparently many people called it `Dockage`, it is also acceptable.

The naming idea came from Twitch emotes like `sadge`, `bedge` or `wokege`. They all end in `-ge`.

#### Can I manage a single container without `compose.yaml`?

The main objective of Dockge is to try to use the docker `compose.yaml` for everything. If you want to manage a single container, you can just use Portainer or Docker CLI.

#### Can I manage existing stacks?

Yes, you can. However, you need to move your compose file into the stacks directory:

1. Stop your stack
2. Move your compose file into `/opt/stacks/<stackName>/compose.yaml`
3. In Dockge, click the " Scan Stacks Folder" button in the top-right corner's dropdown menu
4. Now you should see your stack in the list

#### Is Dockge a Portainer replacement?

Yes or no. Portainer provides a lot of Docker features. While Dockge is currently only focusing on docker-compose with a better user interface and better user experience.

If you want to manage your container with docker-compose only, the answer may be yes.

If you still need to manage something like docker networks, single containers, the answer may be no.

#### Can I install both Dockge and Portainer?

Yes, you can.

## Others

Dockge is built on top of [Compose V2](https://docs.docker.com/compose/migrate/). `compose.yaml`  also known as `docker-compose.yml`.
