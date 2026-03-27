# Contributing to AutoControl Hub 🚀

Thank you for your interest in contributing to AutoControl Hub! This document provides guidelines and instructions for contributing.

## 💡 Types of Contributions

We welcome several types of contributions:

### 1. **New Configuration Presets**
Share your optimized AutoControl settings tailored for specific workflows:
- Productivity/GTD setups
- Development/IDE workflows
- Research/academic browsing
- Gaming or media consumption
- Accessibility configurations

### 2. **Documentation Improvements**
- Clarify existing documentation
- Add usage examples
- Write troubleshooting guides
- Improve README clarity

### 3. **Bug Reports & Issues**
- Report configuration conflicts
- Document incompatibilities
- Suggest improvements to existing presets

### 4. **Configuration Guides**
- Write setup tutorials for specific use cases
- Create comparison guides between presets
- Document advanced gesture customization

## 🎯 Before You Start

1. **Check existing configurations** to avoid duplicates
2. **Review open issues** to see if your idea is already discussed
3. **Test your configuration thoroughly** across multiple scenarios
4. **Document any special requirements** or browser-specific notes

## 📋 Submission Checklist

Before submitting a Pull Request, ensure:

- [ ] Configuration is saved as `.acs` format
- [ ] Folder name is descriptive and follows the naming pattern
- [ ] README.md is updated with your new preset
- [ ] Configuration has been tested on at least 2 browsers/scenarios
- [ ] No personal/sensitive data in the configuration
- [ ] File naming is clear and descriptive
- [ ] Configuration works as described

## 🔄 Contribution Process

### Step 1: Fork and Clone
```bash
git clone https://github.com/YOUR_USERNAME/AutoControl-Hub.git
cd AutoControl-Hub
git checkout -b feature/your-descriptive-branch-name
```

### Step 2: Create Your Configuration

**Folder Structure**:
```
Your Configuration Name/
├── AutoControl settings.acs
└── README.md (optional, for complex setups)
```

**Naming Convention**:
Use clear, descriptive names:
- ✅ Good: `Developer Workflow + IDE Shortcuts`
- ✅ Good: `Accessibility - Voice Control Friendly`
- ❌ Avoid: `My Settings`, `Config v2`, `Test123`

### Step 3: Document Your Configuration

Create or update the main README with:
- **Name**: Clear, descriptive title
- **Features**: What gestures/shortcuts are included
- **Use Case**: Who should use this config
- **Special Requirements**: Any browser/OS specific needs
- **Tested On**: Browser versions and OS you tested
- **Notes**: Any conflicts or considerations

Example README entry:
```markdown
| **Developer Enhanced** | IDE-aware keybindings, gesture shortcuts for tab management | Web developers, IDE users | Tested on Chrome 120+, Firefox 122+ |
```

### Step 4: Add to the Repository

```bash
# Create your configuration folder
mkdir "Your Configuration Name"

# Copy your .acs file
cp ~/Downloads/your-settings.acs "Your Configuration Name/AutoControl settings.acs"

# Update main README
# (Add entry to the configuration table)

# Stage changes
git add .

# Commit with descriptive message
git commit -m "Add: Developer Workflow configuration preset"
```

### Step 5: Push and Create Pull Request

```bash
git push origin feature/your-descriptive-branch-name
```

**PR Title Format**:
```
[TYPE] Configuration name - Brief description
```

Examples:
- `[NEW] Developer Workflow - IDE-optimized gestures and shortcuts`
- `[IMPROVE] Better documentation for accessibility configs`
- `[FIX] Resolve arrow key conflicts in basic config`

**PR Description Template**:
```markdown
## Changes
- Added new configuration: [Name]
- Tested on: [Browser/OS combinations]

## Configuration Details
- **Focus Area**: [What this config optimizes for]
- **Key Features**: [Main gestures/shortcuts]
- **Conflicts**: [Known issues or conflicts]
- **Special Setup**: [Any setup instructions]

## Testing
- [ ] Tested gesture recognition on [browser]
- [ ] Verified keyboard shortcuts work
- [ ] Checked for tab management conflicts
- [ ] Confirmed on [OS]

## Additional Notes
[Any other relevant information]
```

## 🎨 Configuration Best Practices

### Gesture Design
- **Intuitive**: Gestures should match their actions (← for back, → for forward)
- **Comfortable**: Avoid awkward mouse movements
- **Distinguishable**: Make gestures different enough to avoid accidental triggers
- **Tested**: Verify they work across different websites

### Keyboard Shortcuts
- **Consistent**: Follow common patterns (Ctrl+W for close, Ctrl+T for new tab)
- **Non-conflicting**: Avoid conflicts with browser and website defaults
- **Documented**: List all custom keybindings in your preset docs
- **Accessible**: Consider users with mobility challenges

### Documentation
- **Clear descriptions**: Explain what each gesture/shortcut does
- **Use cases**: Who benefits from this configuration
- **Browser support**: List tested browsers and versions
- **Known issues**: Be upfront about limitations
- **Screenshots/GIFs**: Visual guides are helpful (optional)

## 📊 Configuration Testing Checklist

Before submission, test:

- [ ] Back/Forward navigation works consistently
- [ ] Tab switching feels responsive
- [ ] Close gesture doesn't trigger accidentally
- [ ] Duplicate/reopen functions work on multiple tab types
- [ ] No conflicts with popular websites (Gmail, GitHub, Google Docs, etc.)
- [ ] Performance is smooth (no lag in gesture tracking)
- [ ] Works on at least 2 different browsers
- [ ] Arrow keys don't interfere (if applicable)
- [ ] Responsive on different mouse speeds

## ⚠️ What We DON'T Accept

- Configurations with personal data (email addresses, URLs, user info)
- Duplicates of existing presets (improve existing instead)
- Malicious or privacy-invasive gesture mappings
- Incomplete configurations without documentation
- Gesture sets that breach browser extension policies

## 🐛 Reporting Issues

### For Configuration Problems
```markdown
**Issue**: [Brief description]
**Configuration**: [Which preset]
**Browser**: [Name and version]
**OS**: [Windows/Mac/Linux and version]
**Steps to reproduce**: [Clear steps]
**Expected behavior**: [What should happen]
**Actual behavior**: [What actually happens]
**Workaround**: [If you found one]
```

### For Documentation Issues
- Point out unclear sections
- Suggest better wording
- Report outdated information
- Propose better examples

## 🏆 Recognition

Contributors will be:
- Listed in the main README
- Credited in PR descriptions
- Recognized in the community discussions

## 📞 Questions?

- Check existing [Issues](https://github.com/Mxcks/AutoControl-Hub/issues)
- Start a [Discussion](https://github.com/Mxcks/AutoControl-Hub/discussions)
- Review the [README](README.md) for common questions

## 📜 Code of Conduct

- Be respectful to other contributors
- Assume good intentions
- Provide constructive feedback
- Help others learn and grow
- No harassment, discrimination, or abuse

---

**Happy contributing! 🎉**

Your improvements make AutoControl Hub better for everyone.
