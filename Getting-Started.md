# Getting Started

This guide will help you get steamworks.js up and running in your project.

## Prerequisites

- Node.js
- Steam installed and running on your machine
- A Steam App ID (use 480 for testing)
- An Electron or nw.js application

## Installation

Install steamworks.js via npm:

```bash
npm install steamworks.js
```

## Basic Setup

### For Node.js Applications

```javascript
const steamworks = require('steamworks.js');

// Initialize with your Steam App ID
const client = steamworks.init(480); // Use 480 for testing

console.log('Steam initialized successfully');
console.log('Player:', client.localplayer.getName());
```

### For Electron Applications

**Main Process (main.js):**

```javascript
const { app, BrowserWindow } = require('electron');
const steamworks = require('steamworks.js');

let mainWindow;
let client;

function createWindow() {
    // Initialize Steam before creating window
    client = steamworks.init(480); // Replace with your App ID

    mainWindow = new BrowserWindow({
        width: 1280,
        height: 720,
        webPreferences: {
            nodeIntegration: true,
            contextIsolation: false
        }
    });

    mainWindow.loadFile('index.html');
}

app.whenReady().then(() => {
    createWindow();
    
    // Enable Steam Overlay (call after window creation)
    steamworks.electronEnableSteamOverlay();
});

app.on('window-all-closed', () => {
    if (process.platform !== 'darwin') {
        app.quit();
    }
});
```

### For TypeScript Applications

```typescript
import steamworks from 'steamworks.js';

const client = steamworks.init(480);
const playerName: string = client.localplayer.getName();
console.log(`Welcome, ${playerName}!`);
```

## Development Configuration

### Create steam_appid.txt

For development, create a file named `steam_appid.txt` in your project root:

```
480
```

This tells Steam which app you're developing. Use App ID 480 (Spacewar) for testing - it's free for all developers.

**Important:** Add this file to your `.gitignore`:

```
steam_appid.txt
```

## Quick Example

Here's a complete example showing common features:

```javascript
const steamworks = require('steamworks.js');

try {
    // Initialize
    const client = steamworks.init(480);
    
    // Get player info
    const name = client.localplayer.getName();
    const steamId = client.localplayer.getSteamId();
    console.log(`Player: ${name} (${steamId.steamId64})`);
    
    // Unlock an achievement
    if (client.achievement.activate('ACH_WIN_ONE_GAME')) {
        console.log('Achievement unlocked!');
        client.stats.storeStats(); // Important: commit the change
    }
    
    // Update a stat
    const wins = client.stats.getStatInt('NumWins');
    client.stats.setStatInt('NumWins', wins + 1);
    client.stats.storeStats();
    
    // Save to cloud
    if (client.cloud.isEnabledForAccount()) {
        const saveData = JSON.stringify({ level: 5, score: 1000 });
        client.cloud.writeFile('save.json', saveData);
        console.log('Saved to cloud');
    }
    
} catch (error) {
    console.error('Failed to initialize Steam:', error);
}
```

## Verification

To verify everything is working, run this simple test:

```javascript
const steamworks = require('steamworks.js');

try {
    const client = steamworks.init(480);
    console.log('✓ Steam initialized');
    console.log('✓ Player:', client.localplayer.getName());
    console.log('✓ Steam ID:', client.localplayer.getSteamId().steamId64);
    console.log('✓ Steam Level:', client.localplayer.getLevel());
} catch (error) {
    console.error('✗ Error:', error.message);
}
```

## Common Issues

### "Steam not running"
Make sure the Steam client is running before you start your application.

### "Failed to initialize"
1. Verify Steam is running
2. Check that `steam_appid.txt` exists (for development)
3. Make sure you're using a valid App ID

### Module not found
Run `npm install steamworks.js` to ensure the package is installed.

## Next Steps

- Check the [API Reference](./API-Reference) for detailed documentation
- Review [Examples](./Examples) for code samples
- See [Troubleshooting](./Troubleshooting) if you encounter issues

## Production Notes

When distributing your application:

1. **Remove** `steam_appid.txt` from production builds
2. **Include** platform-specific redistributables:
   - Windows: `steam_api64.dll`
   - macOS: `libsteam_api.dylib`
   - Linux: `libsteam_api.so`
3. **Rebuild** native modules for Electron:
   ```bash
   npx electron-rebuild -f -w steamworks.js
   ```

## Your First Game Feature

Here's a simple achievement system to get started:

```javascript
const steamworks = require('steamworks.js');
const client = steamworks.init(480);

class GameAchievements {
    static unlockFirstWin() {
        if (!client.achievement.isActivated('ACH_WIN_ONE_GAME')) {
            client.achievement.activate('ACH_WIN_ONE_GAME');
            client.stats.storeStats();
            return true;
        }
        return false;
    }
    
    static trackPlayTime(seconds) {
        const currentTime = client.stats.getStatFloat('TotalPlayTime');
        client.stats.setStatFloat('TotalPlayTime', currentTime + seconds);
        client.stats.storeStats();
    }
    
    static saveProgress(data) {
        if (client.cloud.isEnabledForAccount()) {
            const json = JSON.stringify(data);
            return client.cloud.writeFile('progress.json', json);
        }
        return false;
    }
}

// Usage
GameAchievements.unlockFirstWin();
GameAchievements.trackPlayTime(60);
GameAchievements.saveProgress({ level: 3, score: 500 });
```

You're now ready to integrate Steam features into your application!