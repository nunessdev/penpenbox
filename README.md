
# penpenbox

A Linux-focused game library manager for your terminal!


![Library screen](assets/library.png)

## Motivation
There are plenty of launchers and gaming storefronts across PC and consoles, but no simple tool lets you organize your entire game library in one place, let alone from your terminal. I kept jumping between several stores just to find what I wanted to play, so I built penpenbox to put my whole library in one spot I could reach with a single command.

## Features
- Sync your games from different platforms (currently only Steam).
- Manually add games from other platforms or physical editions.
- Your data stays on your machine, in a local SQLite database.

## Quick Start

### Install and run penpenbox using the Go toolchain

```bash
go install github.com/nunessdev/penpenbox@latest
penpenbox
```

### Getting a Steam API key

If you follow the instructions on screen you'll eventually reach a point where you'll have to provide a Steam API key.

To get your own API Key:
- Go to https://steamcommunity.com/dev/apikey and sign in.
- Enter any domain name (e.g. `localhost`) and copy the key it gives you.

You also need your 64-bit Steam ID, a 17-digit number:
- If your profile URL looks like `steamcommunity.com/profiles/<number>`, that number is your ID.
- If it uses a custom name (`steamcommunity.com/id/<name>`), paste your profile link into [steamid.io](https://steamid.io) and copy the `steamID64` value.

Make sure your profile's **Game details** are set to **Public** (Profile → Edit Profile → Privacy Settings), otherwise no games will be found.

## Usage

### Library

| Key | Action |
| --- | ------ |
| `↑` / `↓` | Navigation |
| `a` | Add a game manually |
| `d` | Delete the selected game (press twice to confirm) |
| `r` | Resync library from Steam |
| `c` | Configure platform |
| `q` | Quit |

### Platform select

| Key | Action |
| --- | ------ |
| `↑` / `↓` | Move selection |
| `enter` | Configure the selected platform |
| `esc` | Back to library |
| `q` | Quit |

### Steam setup / Add game

| Key | Action |
| --- | ------ |
| `↑` / `↓` | Switch field |
| `enter` | Submit |
| `esc` | Back |

## Where local files are stored

- Config: `~/.config/penpenbox/config.json`
- Database: `~/.local/share/penpenbox/penpenbox.db`

## Contributing

### Clone the repo

```bash
git clone https://github.com/nunessdev/penpenbox.git
cd penpenbox
```

### Build the compiled binary

```bash
go build
```

### Submit a pull request

If you'd like to contribute please fork the repository and open a pull request to the `main` branch. Thanks for your interest!

## Disclaimer

penpenbox is in no way associated with, or endorsed by Steam.

## License
[GPL-3.0](LICENSE)
