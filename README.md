# RetroThemesFirefox
<h2>A collection of old browser themes for Firefox.</h2>
![Image Screenshot](https://github.com/matthewmx86/RetroThemesFirefox/blob/main/Screenshots/ff3-strata.png)
<br>
## About
The RetroThemesFirefox project is a collection of Firefox themes mimicking classic browsers such as Internet Explorer and Netscape.

<h2>Notice: The legacy themes are currently unsupported except FF3-Strata.</h2>
I'm currently reworking the old legacy themes to work with modern Firefox. If you are interested in using the themes currently only "FF3-Strata" is up to date. It's a recent theme so there may be bugs. 


## Requirements
#### Main theme
The following are required:
```
firefox
```

## Limitations
Inherit color support is not currently finished.
Also the theme was designed with a certain color scheme in mind so it may not display correctly
with certain color schemes.

## Installation
1. Clone the repository:

```
git clone https://github.com/matthewmx86/RetroThemesFirefox.git
```
1b. Alternatively you can download the .zip archive of the repo.


2. Install userChrome.css to your Firefox profile directory. To find your profile directory in Firefox:
Goto "about:support":
    -Under Application Basics, find Profile Folder / Profile Directory.
    -Click the button next to it:
        -Open Folder (Windows)
        -Show in Finder (macOS)
        -Open Directory (Linux)
        
That opens the profile Firefox is currently using, copy the "chrome" folder into that directory.
(Important, copy the folder not just the file, Firefox expects userChrome to be located in ../chrome/userChrome.css)

3. Enable custom stylesheets if you have not done so already:
Navigate to "about:config" to get to the options.
Search for "toolkit.legacyUserProfileCustomizations.stylesheets"
Set it to "true"

4. Restart Firefox and the theme should now be active.
