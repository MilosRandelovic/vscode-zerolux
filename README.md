# ZeroLux OLED Theme

A pure black dark theme for Visual Studio Code optimized for OLED displays with enhanced contrast and visibility.

![Screenshot](/img/screenshot.png)

## Features

- **OLED Optimized**: Pure black backgrounds (#000000) for true black pixels on OLED displays
- **Enhanced Contrast**: Carefully selected colors for optimal readability and reduced eye strain
- **Consistent Design**: Cohesive color scheme across all VS Code UI elements

## Installation

### From VS Code Marketplace

1. Open VS Code
2. Go to Extensions
3. Search for "ZeroLux OLED Theme"
4. Click Install

### Manual Installation

1. Download this extension
2. Open VS Code
3. Go to Extensions
4. Click on the three dots menu
5. Select "Install from VSIX..."
6. Choose the downloaded file

## Usage

1. Open VS Code
2. Go to File > Preferences > Color Theme
3. Select "ZeroLux OLED Theme" from the list
4. Enjoy coding in pure darkness!

## License

This extension is provided as-is. Please refer to the license file for details.

## Contributions

This extension was created using the VS Code Extension Generator with the color theme template.

Contributions are welcome! Please feel free to submit issues and pull requests.

### Testing

1. Press F5 to open a new Extension Development Host window
2. The theme will be available in the new window
3. Test with different file types and UI states

### Building

```bash
npm install
npx vsce package
```

### Releasing

No file declares the version: `package.json` says `0.0.0`, and the release workflow writes the version it works out. Label the pull request `semver:major`, `semver:minor` or `semver:patch`, or `semver:none` when it ships nothing, and add its lines to [CHANGELOG.md](CHANGELOG.md) under the day it was opened. A pull request with no semver label counts as minor. After the merge to `main`, the [release workflow](.github/workflows/release.yml) raises the last version by the highest label merged since it, creates the GitHub release, and publishes the extension to the VS Code Marketplace and Open VSX. Once the GitHub release exists a re-run stops, so when a marketplace publish fails, it and any publish after it are finished by hand from the release's `.vsix`.
