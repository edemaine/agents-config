# Installation

Install the package globally to make the `chrome-devtools` command available. You only need to do this the first time you use it.

```sh
npm i chrome-devtools-mcp@latest -g
chrome-devtools --version
```

## Connect to your existing Chrome session

Set `"autoConnect": true` in the Chrome DevTools CLI config. Keep any existing settings.

- Windows uses `%LOCALAPPDATA%\Google\cd4a\config.json`.
- macOS and Linux use `$XDG_CONFIG_HOME/cd4a/config.json` if `$XDG_CONFIG_HOME` is set to an absolute path. Otherwise use `~/.config/cd4a/config.json`.

For a new config file, create the parent directory and save this JSON.

```json
{
  "autoConnect": true
}
```

In your regular Chrome window, open `chrome://inspect/#remote-debugging` and enable **Allow remote debugging for this browser instance**. Run `chrome-devtools list_pages` and approve the connection in Chrome when prompted.

## Troubleshooting

- **Command not found:** If `chrome-devtools` is not recognized, ensure your global npm `bin` directory is in your system's `PATH`. Restart your terminal or source your shell configuration file (e.g., `.bashrc`, `.zshrc`).
- **Permission errors:** If you encounter `EACCES` or permission errors during installation, avoid using `sudo`. Instead, use a node version manager like `nvm`, or configure npm to use a different global directory.
- **Old version running:** Run `chrome-devtools stop && npm uninstall -g chrome-devtools-mcp` before reinstalling, or ensure the latest version is being picked up by your path.
