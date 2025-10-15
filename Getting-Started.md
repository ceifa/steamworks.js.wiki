# Getting Started

This guide walks you through setting up `steamworks.js` in your project.

---

## Prerequisites

* Node.js
* Steam must be installed and running
* A Steam App ID (use `480` — Valve’s Spacewar test app)
* For desktop apps: Electron or a compatible wrapper

---

## Installation

```bash
npm install steamworks.js
```

---

## Initialization Examples

### Node.js

```js
const steamworks = require('steamworks.js');

const client = steamworks.init(480); // or omit ID if you have steam_appid.txt
console.log('Player name:', client.localplayer.getName());
```

### Electron (main process)

```js
const { app, BrowserWindow } = require('electron');
const steamworks = require('steamworks.js');

let client;

app.whenReady().then(() => {
  client = steamworks.init(480);

  const mainWindow = new BrowserWindow({
    width: 1280,
    height: 720,
    webPreferences: {
      nodeIntegration: true,
      contextIsolation: false,
    }
  });

  mainWindow.loadFile('index.html');

  // Enable Steam Overlay (if supported)
  steamworks.electronEnableSteamOverlay();
});
```

> **Note:** `steamworks.js` is a native module — it can’t be used directly in the renderer (web) process without enabling `nodeIntegration` and disabling `contextIsolation`.
> Overlay support may vary depending on your environment.

### TypeScript

```ts
import steamworks from "steamworks.js";

const client = steamworks.init(480);
const name: string = client.localplayer.getName();
console.log(`Welcome, ${name}`);
```

---

## Development Setup

### steam_appid.txt

Create a file named `steam_appid.txt` in your project root with:

```
480
```

This file tells Steam which App ID to use during development. (Use `480` for testing.)
Add `steam_appid.txt` to `.gitignore` to avoid committing it.

---

## Simple Verification

```js
const steamworks = require('steamworks.js');

const client = steamworks.init(480);
console.log('Steam inited ✓');
console.log('Player:', client.localplayer.getName());
console.log('Steam ID:', client.localplayer.getSteamId().steamId64);
console.log('Level:', client.localplayer.getLevel());
```

If valid info prints out, your setup is working correctly.