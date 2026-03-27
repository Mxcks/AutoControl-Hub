# AutoControl Hub 🎮

A curated collection of **AutoControl configuration presets** for enhanced browser automation and gesture control workflows. AutoControl enables powerful mouse gestures and keyboard shortcuts to streamline browser tab management and navigation.

## 📋 Overview

This repository contains optimized AutoControl settings files (`.acs` format) that provide different gesture and keyboard binding configurations tailored for various use cases and preferences.

### What is AutoControl?

[AutoControl](https://github.com/Mxcks/AutoControl) is a browser extension that enables:
- **Mouse Gestures**: Perform actions by drawing gestures with your mouse
- **Keyboard Shortcuts**: Custom keybindings for rapid workflow optimization
- **Tab Management**: Quick navigation between tabs, reopening closed tabs, tab duplication
- **Browser Control**: Back/forward navigation, new tab creation, and more

## 📦 Configuration Presets

### Available Configurations

| Config Name | Features | Use Case |
|-------------|----------|----------|
| **Basic gestures + arrow keys** | Full mouse gesture support with arrow key bindings | General browsing, full control |
| **Basic gestures w arrow keys disabled** | Mouse gestures only, arrow keys unbound | Avoid conflicts with web apps |

## 🚀 Quick Start

### Installation

1. **Install AutoControl**: Download and install the AutoControl extension for your browser
2. **Clone this repository**:
   ```bash
   git clone https://github.com/Mxcks/AutoControl-Hub.git
   cd AutoControl-Hub
   ```
3. **Import a configuration**:
   - Open AutoControl settings
   - Use **Import Settings** → Select the `.acs` file from your desired configuration folder
   - Reload your browser

### Supported Browsers

- Chrome/Chromium-based browsers
- Firefox (where extension is available)
- Edge and other Chromium variants

## 🎯 Built-in Actions

These configurations include mappings for:

| Action | Default Trigger | Purpose |
|--------|-----------------|---------|
| **Go Back** | Mouse gesture ↙ | Navigate to previous page |
| **Go Forward** | Mouse gesture → | Navigate to next page |
| **Close Tab** | Mouse gesture ↖ or Alt+W | Close active tab |
| **Duplicate Tab** | Mouse gesture ↓ or Alt+D | Clone current tab |
| **Reopen Tab** | Mouse gesture ↑ or Alt+R | Restore closed tab |
| **Switch Left** | Left arrow or gesture | Move to left tab |
| **Switch Right** | Right arrow or gesture | Move to right tab |
| **New Tab** | Mouse gesture ↓ | Open new tab |

## 📂 Repository Structure

```
AutoControl-Hub/
├── README.md                                          # This file
├── CONTRIBUTING.md                                    # Contribution guidelines
├── Basic gestures + arrow keys/
│   └── AutoControl settings (2026-03-27).acs         # Full config with keyboard bindings
└── Basic gestures w arrow keys disabled/
    └── AutoControl settings (2026-03-27) (1).acs     # Gesture-only config
```

## 🛠️ Customization

### How to Create Your Own Configuration

1. **Modify settings in AutoControl**:
   - Adjust gestures, keybindings, and actions through the extension UI
   - Test your configuration with real browsing

2. **Export your configuration**:
   - Open AutoControl settings
   - Use **Export Settings** to download your `.acs` file

3. **Create a new folder** in this repo with a descriptive name:
   ```bash
   mkdir "Your Configuration Name"
   cp "your-settings.acs" "Your Configuration Name/"
   ```

4. **Update README** to document your new preset

## 🤝 Contributing

Contributions are welcome! If you have optimized gesture configurations or useful keybinding presets:

1. **Create a new branch**:
   ```bash
   git checkout -b feature/your-config-name
   ```

2. **Add your configuration** in a clearly named folder

3. **Update this README** with a description of your preset

4. **Submit a Pull Request** with details about:
   - What your configuration optimizes for
   - Browser(s) and OS tested on
   - Any special considerations or conflicts

See [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

## 📝 Configuration File Format

AutoControl settings are stored in JSON-based `.acs` files containing:
- Mouse gesture definitions and triggers
- Keyboard event mappings
- Action sequences (what each gesture/key does)
- Display preferences (theme, cursor size, precision)

Example structure:
```json
{
  "mouseGest": {
    "display": { "colors": "dark", "size": 14 },
    "params": { "dirPrecision": 4, "stepSize": 10 }
  },
  "trigActList": [
    ["actionId", {
      "actions": [{"sequence": [...], "targets": "hoveredTabs"}],
      "triggers": [{"combins": [...]}]
    }]
  ]
}
```

## 🔧 Troubleshooting

### Gestures not working?
- Ensure AutoControl is enabled in your browser extensions
- Check that gestures aren't conflicting with website JavaScript
- Try the "arrow keys disabled" configuration if experiencing conflicts

### Keyboard shortcuts not responding?
- Some web apps may intercept keyboard events (Google Docs, Slack, etc.)
- Try switching to gesture-only config for those sites
- Use browser developer tools to check for event listeners

### Performance issues?
- Disable "dark mode" visualization in gesture settings
- Reduce gesture precision if tracking is laggy
- Check browser console for extension errors

## 📖 Documentation

For detailed AutoControl documentation and features, visit:
- [AutoControl GitHub Repository](https://github.com/Mxcks/AutoControl)
- AutoControl Browser Extension Store page

## 📄 License

These configurations are provided as-is for community use. Check the main AutoControl repository for licensing information.

## 💬 Support & Questions

- **Found a bug?** Open an [Issue](https://github.com/Mxcks/AutoControl-Hub/issues)
- **Have suggestions?** Start a [Discussion](https://github.com/Mxcks/AutoControl-Hub/discussions)
- **Want to contribute?** See [CONTRIBUTING.md](CONTRIBUTING.md)

## 🎨 Customization Tips

- **For coding workflows**: Disable arrow keys to avoid conflicts with IDEs
- **For research browsing**: Enable arrow keys for quick tab navigation
- **For productivity**: Combine with other tools (Stream Deck, custom keyboards)

---

**Made with ❤️ by the AutoControl community**

Last updated: 2026-03-27
