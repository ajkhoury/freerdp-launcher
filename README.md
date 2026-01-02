# FreeRDP Launcher

A simple Bash wrapper script for launching FreeRDP (xfreerdp3) with a secure GUI password prompt. This was made so that you can securely type a password via a prompt so you don't need a terminal session active.

How it works:
1. Parses command-line arguments for user, domain, host, and title
2. Displays a GUI password prompt with context (user/host info)
3. Appends `/from-stdin:force` to enable password input via stdin
4. Launches `xfreerdp3` detached in the background
5. Clears the password variable from memory

## Installation

1. Copy the script to a bin directory such as `/usr/local/bin` or `~/.local/bin` or similar, and mark it as executable (`chmod +x rdp-launcher`).
2. Launch from terminal or create a application `.desktop` file that references the launcher script:
    ```
    [Desktop Entry]
    Version=1.5
    Type=Application
    Name=FreeRDP Laptop
    Comment=Connect to Laptop via RDP
    Exec=/usr/bin/env bash /usr/local/bin/rdp-launcher /t:"Laptop" /u:"username" /d:"DOMAIN" /v:127.0.0.1 /network:auto /floatbar /dynamic-resolution /gdi:hw /rfx +compression +f
    Icon=computer
    Terminal=false
    Categories=Network;
    ```

## Requirements

- **xfreerdp3** — FreeRDP 3.x client
- One of the following for the password prompt:
  - `zenity` (GNOME/GTK)
  - `kdialog` (KDE/Qt)
  - `systemd-ask-password` (fallback)

#### Ubuntu/Debian

```bash
sudo apt install freerdp3-x11 zenity
```

#### Fedora

```bash
sudo dnf install freerdp zenity
```

#### Arch Linux

```bash
sudo pacman -S freerdp zenity
```

## Usage

### Basic usage

```bash
./rdp-launcher /v:hostname /u:username /d:DOMAIN
```

### With custom title

```bash
./rdp-launcher /v:server.example.com /u:admin /d:CORP /t:"Production Server"
```

## Common xfreerdp3 Options

| Option | Description |
|--------|-------------|
| `/v:host` | Target hostname or IP |
| `/u:user` | Username |
| `/d:domain` | Domain name |
| `/t:"title"` | Window title |
| `/size:WxH` | Window size (e.g., `/size:1920x1080`) |
| `+f` | Fullscreen mode |
| `/sec:nla` | NLA security |
| `/cert:ignore` | Ignore certificate errors (use with caution) |

## License

MIT License
