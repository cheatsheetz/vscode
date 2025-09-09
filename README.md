# Visual Studio Code Cheat Sheet

## Installation and Setup

### Installation
```bash
# Ubuntu/Debian
wget -qO- https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > packages.microsoft.gpg
sudo install -o root -g root -m 644 packages.microsoft.gpg /etc/apt/trusted.gpg.d/
sudo sh -c 'echo "deb [arch=amd64,arm64,armhf signed-by=/etc/apt/trusted.gpg.d/packages.microsoft.gpg] https://packages.microsoft.com/repos/code stable main" > /etc/apt/sources.list.d/vscode.list'
sudo apt update && sudo apt install code

# macOS
brew install --cask visual-studio-code

# Windows
winget install Microsoft.VisualStudioCode
```

### First Launch Setup
```bash
# Install from command line
code --install-extension ms-python.python
code --install-extension ms-vscode.vscode-typescript-next
code --list-extensions
```

## Essential Shortcuts

### General Commands
| Shortcut | Action |
|----------|---------|
| `Ctrl+Shift+P` | Command Palette |
| `Ctrl+P` | Quick Open files |
| `Ctrl+,` | Open Settings |
| `Ctrl+Shift+E` | Explorer sidebar |
| `Ctrl+Shift+F` | Search across files |
| `Ctrl+Shift+G` | Source Control |
| `Ctrl+Shift+D` | Debug sidebar |
| `Ctrl+Shift+X` | Extensions sidebar |
| `Ctrl+`` ` | Toggle Terminal |
| `Ctrl+B` | Toggle Sidebar |

### File Operations
| Shortcut | Action |
|----------|---------|
| `Ctrl+N` | New File |
| `Ctrl+O` | Open File |
| `Ctrl+S` | Save File |
| `Ctrl+Shift+S` | Save As |
| `Ctrl+Shift+N` | New Window |
| `Ctrl+W` | Close Tab |
| `Ctrl+Shift+T` | Reopen Closed Tab |
| `Ctrl+Tab` | Switch Between Tabs |
| `Ctrl+K+P` | Copy Active File Path |

### Editing
| Shortcut | Action |
|----------|---------|
| `Ctrl+D` | Add Selection to Next Find Match |
| `Ctrl+Shift+L` | Select All Occurrences |
| `Alt+Click` | Multi-cursor |
| `Ctrl+Shift+K` | Delete Line |
| `Alt+Up/Down` | Move Line Up/Down |
| `Shift+Alt+Up/Down` | Copy Line Up/Down |
| `Ctrl+/` | Toggle Line Comment |
| `Shift+Alt+A` | Toggle Block Comment |
| `Ctrl+Shift+\` | Jump to Matching Bracket |

### Navigation
| Shortcut | Action |
|----------|---------|
| `Ctrl+G` | Go to Line |
| `Ctrl+Shift+O` | Go to Symbol in File |
| `Ctrl+T` | Go to Symbol in Workspace |
| `F12` | Go to Definition |
| `Alt+F12` | Peek Definition |
| `Shift+F12` | Find References |
| `Ctrl+-` | Go Back |
| `Ctrl+Shift+-` | Go Forward |

### Search and Replace
| Shortcut | Action |
|----------|---------|
| `Ctrl+F` | Find |
| `Ctrl+H` | Replace |
| `F3` | Find Next |
| `Shift+F3` | Find Previous |
| `Alt+Enter` | Select All Find Matches |
| `Ctrl+Shift+F` | Search in Files |
| `Ctrl+Shift+H` | Replace in Files |

### Code Folding
| Shortcut | Action |
|----------|---------|
| `Ctrl+Shift+[` | Fold Region |
| `Ctrl+Shift+]` | Unfold Region |
| `Ctrl+K+0` | Fold All |
| `Ctrl+K+J` | Unfold All |

## Configuration and Customization

### Settings.json Configuration
```json
{
    "editor.fontSize": 14,
    "editor.tabSize": 2,
    "editor.insertSpaces": true,
    "editor.wordWrap": "on",
    "editor.minimap.enabled": true,
    "editor.formatOnSave": true,
    "editor.codeActionsOnSave": {
        "source.organizeImports": true
    },
    "files.autoSave": "afterDelay",
    "files.autoSaveDelay": 1000,
    "workbench.colorTheme": "Dark+ (default dark)",
    "workbench.iconTheme": "vs-seti",
    "terminal.integrated.defaultProfile.windows": "PowerShell",
    "git.enableSmartCommit": true,
    "git.confirmSync": false,
    "emmet.includeLanguages": {
        "javascript": "javascriptreact"
    }
}
```

### Keybindings.json Customization
```json
[
    {
        "key": "ctrl+shift+alt+down",
        "command": "editor.action.insertCursorBelow"
    },
    {
        "key": "ctrl+shift+alt+up",
        "command": "editor.action.insertCursorAbove"
    },
    {
        "key": "ctrl+shift+c",
        "command": "workbench.action.terminal.openNativeConsole"
    }
]
```

## Essential Extensions

### General Development
```bash
# Core extensions
code --install-extension ms-vscode.vscode-typescript-next
code --install-extension ms-python.python
code --install-extension ms-vscode.cpptools
code --install-extension redhat.java
code --install-extension ms-dotnettools.csharp

# Git and Version Control
code --install-extension eamodio.gitlens
code --install-extension github.vscode-pull-request-github
code --install-extension github.copilot

# Code Quality
code --install-extension esbenp.prettier-vscode
code --install-extension ms-vscode.eslint
code --install-extension streetsidesoftware.code-spell-checker

# Productivity
code --install-extension formulahendry.auto-rename-tag
code --install-extension ms-vscode.bracket-pair-colorizer-2
code --install-extension christian-kohler.path-intellisense
code --install-extension formulahendry.code-runner
```

### Web Development
```bash
code --install-extension ms-vscode.vscode-html-css-support
code --install-extension bradlc.vscode-tailwindcss
code --install-extension ms-vscode.live-server
code --install-extension ritwickdey.liveserver
code --install-extension ms-vscode.vscode-json
```

### Themes and Icons
```bash
code --install-extension zhuangtongfa.material-theme
code --install-extension pkief.material-icon-theme
code --install-extension dracula-theme.theme-dracula
code --install-extension ms-vscode.vscode-icons
```

## Debugging

### Basic Debug Configuration (launch.json)
```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Launch Program",
            "type": "node",
            "request": "launch",
            "program": "${workspaceFolder}/app.js",
            "console": "integratedTerminal"
        },
        {
            "name": "Python: Current File",
            "type": "python",
            "request": "launch",
            "program": "${file}",
            "console": "integratedTerminal"
        },
        {
            "name": "Chrome Debug",
            "type": "chrome",
            "request": "launch",
            "url": "http://localhost:3000",
            "webRoot": "${workspaceFolder}"
        }
    ]
}
```

### Debug Shortcuts
| Shortcut | Action |
|----------|---------|
| `F5` | Start Debugging |
| `Ctrl+F5` | Run Without Debugging |
| `F9` | Toggle Breakpoint |
| `F10` | Step Over |
| `F11` | Step Into |
| `Shift+F11` | Step Out |
| `Ctrl+Shift+F5` | Restart |
| `Shift+F5` | Stop Debugging |

## Tasks Configuration

### tasks.json Example
```json
{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "build",
            "type": "shell",
            "command": "npm",
            "args": ["run", "build"],
            "group": {
                "kind": "build",
                "isDefault": true
            },
            "presentation": {
                "echo": true,
                "reveal": "always",
                "focus": false,
                "panel": "shared"
            }
        },
        {
            "label": "test",
            "type": "shell",
            "command": "npm",
            "args": ["test"],
            "group": "test"
        }
    ]
}
```

### Task Shortcuts
| Shortcut | Action |
|----------|---------|
| `Ctrl+Shift+P` > Tasks: Run Task | Run Task |
| `Ctrl+Shift+P` > Tasks: Run Build Task | Run Build Task |
| `Ctrl+Shift+P` > Tasks: Run Test Task | Run Test Task |

## Workspace Settings

### Multi-root Workspace (.code-workspace)
```json
{
    "folders": [
        {
            "name": "Frontend",
            "path": "./frontend"
        },
        {
            "name": "Backend",
            "path": "./backend"
        }
    ],
    "settings": {
        "editor.tabSize": 2
    },
    "extensions": {
        "recommendations": [
            "ms-python.python",
            "ms-vscode.vscode-typescript-next"
        ]
    }
}
```

## Best Practices and Tips

### Performance Optimization
- Disable unnecessary extensions for specific projects
- Use workspace-specific settings
- Exclude large directories from search (`files.exclude`)
- Use `.gitignore` patterns in `search.exclude`

### Code Organization
- Use consistent naming conventions
- Organize files with clear folder structure
- Use workspace symbols for navigation
- Keep related files in same directory

### Productivity Tips
- Learn and customize keyboard shortcuts
- Use snippets for repetitive code
- Set up automated tasks for build/test
- Use integrated terminal for workflow
- Master multi-cursor editing
- Use code folding for large files

### Code Quality
- Enable format on save
- Use linting extensions
- Set up pre-commit hooks
- Use consistent formatting rules

## Troubleshooting Common Issues

### Performance Issues
```bash
# Reset VS Code to default settings
code --disable-extensions
# Clear cache
rm -rf ~/.vscode/extensions
```

### Extension Problems
```bash
# List installed extensions
code --list-extensions
# Disable extension
code --disable-extension <extension-id>
# Uninstall extension
code --uninstall-extension <extension-id>
```

### Sync Issues
- Check Settings Sync status
- Verify GitHub authentication
- Clear sync data and re-enable

### Git Integration Issues
```bash
# Check git configuration
git config --list
# Reset git credentials
git config --global credential.helper store
```

## Command Line Interface

### Useful CLI Commands
```bash
# Open file/folder
code file.js
code /path/to/project

# Compare files
code --diff file1.js file2.js

# Open with specific workspace
code project.code-workspace

# Install extension
code --install-extension ms-python.python

# Launch with specific locale
code --locale=ja
```

## Official Documentation Links

- [Visual Studio Code Documentation](https://code.visualstudio.com/docs)
- [Keyboard Shortcuts Reference](https://code.visualstudio.com/shortcuts/keyboard-shortcuts-windows.pdf)
- [Extension Marketplace](https://marketplace.visualstudio.com/vscode)
- [VS Code API](https://code.visualstudio.com/api)
- [Settings Reference](https://code.visualstudio.com/docs/getstarted/settings)
- [Debugging Guide](https://code.visualstudio.com/docs/editor/debugging)
- [Task Configuration](https://code.visualstudio.com/docs/editor/tasks)
- [Multi-root Workspaces](https://code.visualstudio.com/docs/editor/multi-root-workspaces)

## Tips for Advanced Users

### Custom Snippets
Create custom snippets in `.vscode/snippets/` directory:
```json
{
    "React Component": {
        "prefix": "rfc",
        "body": [
            "import React from 'react';",
            "",
            "const ${1:ComponentName} = () => {",
            "  return (",
            "    <div>",
            "      $0",
            "    </div>",
            "  );",
            "};",
            "",
            "export default ${1:ComponentName};"
        ],
        "description": "React Functional Component"
    }
}
```

### Workspace Extensions
- Use `.vscode/extensions.json` for team recommendations
- Pin specific extension versions for consistency
- Document required extensions in README

### Advanced Debugging
- Use conditional breakpoints
- Set up remote debugging
- Use logpoints instead of console.log
- Configure exception handling