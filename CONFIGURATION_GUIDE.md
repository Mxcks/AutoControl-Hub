# AutoControl Configuration Guide 📖

This guide explains how to understand, modify, and create AutoControl configurations in this repository.

## 📋 Configuration File Overview

AutoControl settings are stored in `.acs` files, which are JSON-based configuration files. Each file contains:

1. **Display Settings** - How gestures are visualized
2. **Gesture Parameters** - How sensitive/precise gestures are
3. **Trigger-Action List** - Mappings of what triggers what action

## 🔍 Understanding the .acs Format

### Structure

```json
{
  "mouseGest": {
    "display": {
      "colors": "dark",        // "dark" or "light" gesture visualization
      "size": 14               // Gesture trail thickness (1-30)
    },
    "params": {
      "dirPrecision": 4,       // Direction detection sensitivity (1-8)
      "stepSize": 10           // Gesture tracking resolution (1-20)
    }
  },
  "trigActList": [
    ["action_id", {
      "actions": [...],        // What happens when triggered
      "triggers": [...]        // What triggers the action
    }]
  ]
}
```

### Display Settings Explained

| Setting | Range | Effect | Recommendation |
|---------|-------|--------|-----------------|
| `colors` | "dark" \| "light" | Visual theme of gesture trail | Match your OS |
| `size` | 1-30 | Thickness of gesture visualization | 12-16 for most users |

### Gesture Parameters

| Parameter | Range | Effect | Recommendation |
|-----------|-------|--------|-----------------|
| `dirPrecision` | 1-8 | How sensitive to direction changes | 4-5 (higher = more forgiving) |
| `stepSize` | 1-20 | Tracking resolution | 8-12 (higher = smoother) |

## 🎯 Action Types

Common actions available in AutoControl:

### Tab Management
- `"close"` - Close the active tab
- `"duplicate"` - Duplicate current tab
- `"reopen"` - Restore previously closed tab
- `"switchLeft"` - Activate tab to the left
- `"switchRight"` - Activate tab to the right

### Navigation
- `"goBack"` - Navigate to previous page
- `"goForward"` - Navigate to next page
- `"openNTP"` - Open new tab page

### Window Control
- `"focusWin"` - Focus the window
- `"reload"` - Reload current page
- `"stop"` - Stop page loading

## 🖱️ Gesture Triggers

### Mouse Gestures

Gestures are defined by directions:
- `"7"` = Up (↑)
- `"9"` = Down (↓)
- `"1"` = Right (→)
- `"3"` = Left (←)
- `"8"` = Up-Right (↗)
- `"2"` = Down-Right (↘)
- `"4"` = Down-Left (↙)
- `"6"` = Up-Left (↖)

Combinations create complex gestures:
- `"5"` = Circle
- `"15"` = Multiple directions in sequence

### Keyboard Triggers

Keyboard events identified by:
- `"keyEvt"` - Keyboard event code
- `"preconds"` - Pre-conditions (other keys pressed)

Example: Alt+W for close:
```json
{
  "block": 1,
  "keyEvt": 295,  // Alt key code
  "preconds": [{"block": 2, "keyEvt": 293}]  // W key condition
}
```

## 🔄 Trigger Targets

Actions can target:
- `"hoveredTabs"` - Active/hovered tab
- `"selectedTabs"` - Selected tabs (multiple)
- `"backgroundTab"` - Specific background tab

## 🛠️ Creating a Custom Configuration

### Method 1: Using the Extension UI (Recommended)

1. Open AutoControl settings/options
2. Adjust gestures, colors, and parameters through the visual interface
3. Test your changes by gesturing in the browser
4. **Export Settings** → Save as `.acs` file
5. Place file in your configuration folder

### Method 2: Manual JSON Editing

1. Export an existing configuration
2. Open the `.acs` file in a text editor
3. Modify the JSON according to the specifications above
4. Save and test with AutoControl's import function

⚠️ **Warning**: Manual JSON editing can break your configuration. Export and test carefully.

## 📊 Configuration Templates

### Minimal Configuration Template

```json
{
  "mouseGest": {
    "display": {
      "colors": "dark",
      "size": 14
    },
    "params": {
      "dirPrecision": 4,
      "stepSize": 10
    }
  },
  "trigActList": [
    ["1", {
      "actions": [{"sequence": [{"action": "goBack", "params": {}}], "targets": "hoveredTabs"}],
      "triggers": [{"combins": [{"mouseMove": "73", "preconds": [], "wildcard": 2}]}]
    }]
  ]
}
```

## 🎨 Configuration Best Practices

### Performance
- Keep `stepSize` reasonable (8-15) to avoid lag
- Use 12-16 for `size` to balance visibility
- Test on lower-end machines if possible

### Usability
- Make left-hand gestures for common actions
- Avoid conflicting with browser defaults
- Test on websites you use daily
- Document any compromises

### Accessibility
- Provide alternative keyboard shortcuts
- Test with accessibility tools
- Consider users with motor difficulties
- Document any special setups needed

## 🧪 Testing Your Configuration

Before sharing, test:

```
Action            | Test Scenario
------------------|---------------------------------------------
Back navigation   | Wikipedia article → click link → back gesture
Forward nav       | Back, then forward gesture
Tab switching     | Multiple tabs, switch left/right
Close tab         | Close gesture on different tab types
Duplicate tab     | PDF, regular page, form (preserved?)
Reopen           | Close 5 tabs, reopen them in order
Keyboard combo   | In Google Docs, Gmail, VS Code
Performance      | On slower internet connection
```

## 🐛 Troubleshooting

### Gesture Recognition Issues
- **Problem**: Gestures not recognized
  - **Solution**: Increase `dirPrecision` value (more forgiving)
  - **Solution**: Ensure you're starting gesture in empty area (no buttons)

- **Problem**: Too many accidental triggers
  - **Solution**: Decrease `dirPrecision` or use modifier keys
  - **Solution**: Make gestures longer/more distinct

### Keyboard Conflicts
- **Problem**: Shortcuts not working on certain sites
  - **Solution**: Check browser console for JavaScript intercepting events
  - **Solution**: Use extension's ignore rules for problematic sites
  - **Solution**: Try different keybindings

### Performance Issues
- **Problem**: Lag when gesturing
  - **Solution**: Increase `stepSize` (fewer tracking points)
  - **Solution**: Disable gesture visualization during use
  - **Solution**: Reduce gesture trail size

## 📚 Advanced Configuration

### Chained Actions

Create sequences of actions:
```json
"actions": [
  {"sequence": [{"action": "focusWin", "params": {"mode": 1}}], "targets": "hoveredTabs"},
  {"sequence": [{"action": "close", "params": {}}], "targets": "hoveredTabs"}
]
```

### Conditional Triggers

Different actions based on conditions:
```json
"triggers": [
  {
    "combins": [
      {"mouseMove": "73", "preconds": [], "wildcard": 2}
    ]
  }
]
```

## 📖 Configuration Examples

### Minimal Setup (3 actions)
- Back gesture: ↙
- Forward gesture: ↘
- Close tab: ↑

### Developer Setup (10+ actions)
- All navigation gestures
- Tab management
- Keyboard shortcuts (Alt+1, Alt+2, etc.)
- Window control

### Accessibility Setup
- Large gesture size (20+)
- Low precision (forgiving)
- All actions via keyboard
- No mouse gestures required

## 🔗 Resources

- [AutoControl GitHub](https://github.com/Mxcks/AutoControl)
- [Browser Extension Documentation](https://github.com/Mxcks/AutoControl/wiki)
- [Community Discussions](https://github.com/Mxcks/AutoControl-Hub/discussions)

## ❓ FAQ

**Q: Can I use the same configuration on multiple browsers?**
A: Yes, export from one browser, import to another. Some keybinding codes may differ.

**Q: Will my configuration sync across devices?**
A: Not automatically. You must export/import manually or sync the .acs files yourself.

**Q: Can I combine gestures from different configurations?**
A: Yes, export both, merge the JSON arrays, and import back.

**Q: Do gestures work on all websites?**
A: Most do, but some override mouse events. Try keyboard shortcuts for those sites.

---

**Last Updated**: 2026-03-27
**Version**: 1.0
