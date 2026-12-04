# RetroThemesFirefox

A collection of old browser themes for Firefox.

![FF3-Strata Theme](Screenshots/ff3-strata.png)

## Notice

**The legacy themes are currently unsupported except FF3-Strata.**

I'm currently reworking the old legacy themes to work with modern Firefox. If you want to try the themes right now, only **FF3-Strata** is up to date. It's a recent theme, so there may still be bugs.

## About

The RetroThemesFirefox project is a collection of Firefox themes mimicking classic browsers such as Internet Explorer and Netscape.

## Requirements

- Firefox

## Limitations

- Inherit color support is not currently finished.
- The theme was designed with a certain color scheme in mind, so it may not display correctly with other color schemes.

## Installation

1. **Get the repository**

   Clone it:
   ```bash
   git clone https://github.com/matthewmx86/RetroThemesFirefox.git
   ```
   Or download the ZIP archive from the GitHub page and extract it.

2. **Copy the theme into your Firefox profile**

   - Open Firefox and go to `about:support`.
   - Under **Application Basics**, find **Profile Folder** / **Profile Directory**.
   - Click the button next to it:
     - **Open Folder** (Windows)
     - **Show in Finder** (macOS)
     - **Open Directory** (Linux)

   This opens the profile Firefox is currently using.

   Copy the entire `chrome` folder from the theme (for the supported theme this is `firefox-strata/chrome`) into that profile directory.  
   **Important:** Copy the folder itself, not just the files inside it. Firefox expects `userChrome.css` at `chrome/userChrome.css`.

3. **Enable custom stylesheets**

   - Go to `about:config`.
   - Search for `toolkit.legacyUserProfileCustomizations.stylesheets`.
   - Set it to `true`.

4. **Restart Firefox**

   Fully quit and restart Firefox. The theme should now be active.
