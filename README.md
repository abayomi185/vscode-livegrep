# Live Grep

Ripgrep in the VS Code command palette, like Telescope's live grep in Neovim. The results change as you type.

![Searching a workspace from the command palette](https://github.com/abayomi185/vscode-livegrep/blob/main/docs/animation.gif?raw=true)

## Install

Get [Live Grep from the Marketplace](https://marketplace.visualstudio.com/items?itemName=YomiTosh.livegrep), or run:

```sh
code --install-extension YomiTosh.livegrep
```

Ripgrep comes with it on Windows, Linux and macOS.

## Use

| Command | Searches |
| --- | --- |
| `LiveGrep: Search Workspace` | Every folder in the workspace |
| `LiveGrep: Search Current Folder` | The folder of the file you have open |

Searches ignore case. Put a word in quotes to match its case. Open the search again to see your recent searches.

To open it with a key, add this to `keybindings.json`:

```json
{ "key": "ctrl+alt+f", "command": "livegrep.search" }
```

For the current folder, the command is `livegrep.searchCurrent`.

## Credits

Forked from [bokuweb/vscode-ripgrep](https://github.com/bokuweb/vscode-ripgrep).

## Release notes

### 0.4
- Make workspaces with multiple folders supported
- Add livegrep.searchCurrent to search the current folder
- Fix bugs

### 0.3
- Bundle ripgrep binary for windows, linux and macOS in extension

### 0.2
- Dynamically changing list when typing search term
- Search term in quotes for exact match
- History list to view 10 previous search terms and search result
  
### 0.1
- Initial release
