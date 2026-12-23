# Contributing to AudioPluginSuite

Thank you for your interest in contributing! This guide covers preset submissions, code contributions, and community involvement.

## 🎵 Preset Submissions

We love community presets! Here's how to share your creations:

### Option 1: GitHub Discussions (Recommended)
1. Go to [Discussions → Presets](https://github.com/FROTH-Audio/AudioPluginSuite/discussions/categories/presets)
2. Share your preset and describe the sound
3. Other community members can download and provide feedback

### Option 2: Pull Request
1. Fork the repository
2. Create a new branch: `preset/plugin-name/preset-description`
3. Add your preset JSON/XML file to `presets/plugin-name/`
4. Submit a PR using the [PR template](https://github.com/FROTH-Audio/AudioPluginSuite/blob/main/.github/PULL_REQUEST_TEMPLATE.md)

### Option 3: Issue Template
Use the [Preset Request template](https://github.com/FROTH-Audio/AudioPluginSuite/issues/new?template=preset_request.md) to request specific sounds.

**Factory Preset Guidelines:**
- Presets may be added to the factory bank if they showcase unique features
- Must follow naming conventions: `My Amazing Sound.json`
- Include descriptive metadata in the preset file
- Top community presets are considered for official inclusion

## 💻 Code Contributions

### Building from Source

```bash
# Configure
cmake -S . -B build -A x64 -DSUITE_PRESET_BANK=ON

# Build
cmake --build build --config Release --parallel 8

# Test
ctest --test-dir build -C Release --output-on-failure
```

### Coding Conventions

- **JUCE 9** with C++17
- Follow existing code style in the codebase
- Use meaningful variable and function names
- Add comments for non-obvious logic
- Keep functions focused and single-purpose

### Adding a New Plugin

See the [Architecture](https://github.com/FROTH-Audio/AudioPluginSuite/blob/main/CONTRIBUTING.md#architecture) section in the main README for plugin structure.

1. Create plugin directory in `plugins/`
2. Implement audio processing in `processBlock()`
3. Design UI in `suite_ui/`
4. Add to `CMakeLists.txt` build targets
5. Update README with plugin documentation

### Continuous Integration

All PRs must:
- Pass CI builds on Windows and macOS
- Have green test results
- Include updated documentation if needed

## 🗨️ GitHub Discussions

We use Discussions for:
- **Preset Requests & Ideas** - Share sounds you'd like to see
- **Workflow Ideas** - Creative chains using multiple plugins
- **Developer Chat** - Technical discussions about the codebase
- **Bug Reports** - Use the [bug report template](https://github.com/FROTH-Audio/AudioPluginSuite/issues/new?template=bug_report.md)

### Starter Discussions

Check out our existing discussions:
- [Preset Requests](https://github.com/FROTH-Audio/AudioPluginSuite/discussions/categories/presets)
- [Workflow Ideas](https://github.com/FROTH-Audio/AudioPluginSuite/discussions/categories/workflow-ideas)
- [Developer Chat](https://github.com/FROTH-Audio/AudioPluginSuite/discussions/categories/developer-chat)

## 🐛 Reporting Bugs

Use the [Bug Report template](https://github.com/FROTH-Audio/AudioPluginSuite/issues/new?template=bug_report.md) which requires:
- DAW and version
- Plugin that's failing
- Steps to reproduce
- Environment details (OS, plugin format)

## 📚 Documentation

Documentation lives in:
- `README.md` - User guide and overview
- `docs/` - Technical documentation
- `plugins/*/MANUAL.md` - Individual plugin manuals

When contributing code:
- Update relevant manual files
- Add examples if applicable
- Keep docs in sync with code changes

## 🤝 Community Guidelines

- Be respectful and constructive
- Help others with questions (even if you're not an expert)
- Share your workflows and presets
- Report bugs clearly and reproducibly
- Credit other contributors

## 💰 Supporting Development

This project is GPL v3 open source. If AudioPluginSuite has helped your production work:

- **Ko-Fi:** [https://ko-fi.com/F6A42BALAS](https://ko-fi.com/F6A42BALAS)
- **Buy Me a Coffee:** [https://www.buymeacoffee.com/tfroehlich82](https://www.buymeacoffee.com/tfroehlich82)
- **GitHub Sponsors:** Consider sponsoring for premium preset packs or educational content

## 📜 License

AudioPluginSuite is released under the GNU General Public License v3.0. By contributing, you agree that your contributions will be licensed under the same license.

---

**Questions?** Join our [Discussions](https://github.com/FROTH-Audio/AudioPluginSuite/discussions) or open an issue.