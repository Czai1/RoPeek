# RoPeek

Run and watch many Roblox accounts from one Windows app. RoPeek opens your accounts, keeps them from being kicked for being idle, and lets you control them from your phone.

## Download

1. Go to the [latest release](https://github.com/Czai1/RoPeek/releases/latest).
2. Download `RoPeek_<version>_x64-setup.exe` and run it.
3. Open RoPeek and enter your license key.

RoPeek updates itself: go to **Settings → Updates**. Nothing installs until you press the button.

**Needs:** Windows 10 or 11 (64-bit) and Roblox installed.

## What it does

### Accounts
- Save your Roblox accounts. Each one keeps its own sign-in.
- **Launch all** or **Launch selected** opens them one after another into the game you saved under **Game link**.
- A loading screen shows each account's progress while they open. Double-click it to hide it.
- Multi-instance lets several Roblox windows run at once.

### Home
- See every open account at a glance. Click one to play it, and press **Esc** to go back.
- **Anti-AFK** clicks your AFK spot in every Roblox window so Roblox does not disconnect you after 20 idle minutes.
  - **Every (minutes):** how often, from 1 to 19.
  - **Clicks each time:** how many clicks per window, from 1 to 10.
  - Each window comes to the middle of the screen for its clicks, then goes back where it was.
- The **Activity** log shows what happened, including any click that could not go through.

### More tools
Tools for each game, in their own category. Turn a game's category off when you play something else: its tools are hidden and its hotkeys do nothing.

**Anime Pixel Legend**
- **Summon:** keeps clicking your summon spot on the accounts you pick.
- **Summon detection:** while Summon runs, looks in each account for the Divine rainbow and the Secret and Mythic colors you pick. A find beeps, shows in the Activity log, goes to Discord when a webhook is set, and can stop Summon.
- **Auto click auction:** clicks the auction spot for you.

### Settings
- **Connect to Phone:** control RoPeek from your phone (see below).
- **Discord Webhook:** reports about your accounts in your Discord channel.
- **Performance:** settings that let a PC handle more accounts, including a Low-end PC mode.
- **Roblox Settings:** FPS limit, graphics and texture quality.

## Hotkeys

| Key | What it does |
| --- | --- |
| F1 | Show or hide RoPeek |
| F3 | Set the summon spot (where the mouse is) |
| F4 | Start or stop Summon |
| F7 | Set the Anti-AFK spot (where the mouse is) |
| F8 | Turn Anti-AFK on or off |
| Ctrl+Alt+S | Set the auction spot |
| Ctrl+Alt+A | Start or stop the auction clicking |
| Esc | Leave the account you are playing |

## Phone remote

Control RoPeek and watch your accounts from your Android phone.

1. On the PC, open **Settings → Connect to Phone**, choose a password, and turn the phone remote on.
2. On the phone, install the **RoPeek Remote** app (ask for the APK).
3. Open the app, tap **Scan QR code**, scan the code on the PC, and enter the password.

The app updates itself from inside its Settings.

### Use it away from home (Tailscale)

On the same Wi-Fi it works right away. To use it from mobile data or another network:

1. Install [Tailscale](https://tailscale.com/download) (free) on the PC and the phone, and sign in with the same account on both.
2. Restart RoPeek. **Connect to Phone** now shows an "Any network (Tailscale)" address, and the QR code uses it.
3. In the phone app, sign out and scan the new code.

Keep Tailscale on, on the phone, whenever you use the remote away from home. Tailscale also encrypts the connection; on plain Wi-Fi it is not encrypted, so use that only on networks you trust.

## Troubleshooting

- **Anti-AFK says "the spot was covered".** Something is on top of the AFK spot in that window. Move it, or set the spot again with F7.
- **The phone cannot reach the PC.** Check that the PC is on, the phone remote is on in RoPeek, and the phone is on the same Wi-Fi or has Tailscale on. Windows may ask to allow RoPeek through the firewall the first time: allow it.
- **The Tailscale address does not show.** Restart RoPeek after installing Tailscale.
