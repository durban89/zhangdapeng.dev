+++
title = "Customizing Browser Appearance on KDE Plasma: Firefox and Edge"
slug = "customize-firefox-edge-appearance-kde-plasma"
date = 2026-12-10T15:00:00+08:00
lastmod = 2026-12-10T15:00:00+08:00
description = "Learn how to remove Firefox window corner rounding and create persistent custom Microsoft Edge themes on KDE Plasma using GTK CSS and Edge Theme Studio."
categories = ["Linux", "Desktop Customization"]
tags = ["KDE Plasma", "Firefox", "Microsoft Edge", "GTK3", "Python", "Browser Themes"]
draft = false

toc = true

image = "cover.png"
image_alt = "Customizing Firefox and Microsoft Edge browser appearance on KDE Plasma with GTK CSS and Edge Theme Studio"

+++

Customizing browser appearance on Linux can sometimes be more complicated than expected, especially when using KDE Plasma.

Firefox and Microsoft Edge use different approaches to rendering their interfaces. This can lead to inconsistent window corner styles, unexpected theme behavior, and customization settings that do not persist after restarting the browser.

This guide covers two practical solutions:

- Removing Firefox's additional window corner rounding using GTK3 CSS.
- Creating persistent custom Microsoft Edge themes with a lightweight Python tool called [Edge Theme Studio](https://github.com/durban89/edge-theme-studio).

## 1. Remove Firefox Rounded Corners on KDE Plasma

On KDE Plasma, Firefox may display noticeably larger rounded corners than Chromium-based browsers such as Microsoft Edge and Google Chrome.

This is particularly noticeable when using a borderless window with client-side decorations (CSD).

### 1.1 Disable Bottom Window Rounded Corners

KDE Plasma provides a setting for controlling rounded bottom corners.

Open:

**System Settings → Colors & Themes → Window Decorations**

Edit your current window decoration and look for:

`Round bottom corners of windows with no borders`

Disable this option and apply the changes.

You can also check Firefox's configuration:

1. Open `about:config`.
2. Search for `widget.gtk.rounded-bottom-corners.enabled`.
3. Set it to `false` if the preference is available.
4. Restart Firefox.

This can remove the bottom rounded corners, but the top corners may still remain.

### 1.2 Remove Firefox's Additional Top Rounded Corners

Firefox uses GTK3 for parts of its Linux interface. GTK theme styling can introduce additional rounding around its client-side window decorations.

Instead of modifying the global appearance of every GTK application, you can target Firefox specifically.

Create the GTK3 configuration directory if it does not exist:

```bash
mkdir -p ~/.config/gtk-3.0
```

Create or edit:

```bash
nano ~/.config/gtk-3.0/gtk.css
```

Add the following CSS:

```css
#MozillaGtkWidget decoration,
#MozillaGtkWidget window.csd,
#MozillaGtkWidget headerbar,
#MozillaGtkWidget .titlebar {
    border-radius: 0px;
    border-top-left-radius: 0px;
    border-top-right-radius: 0px;
}
```

The `#MozillaGtkWidget` selector targets Firefox's GTK widget tree, helping avoid unintended changes to other GTK applications.

**Important:** GTK CSS does not support the same `!important` syntax used by browser CSS. Do not add `!important` to these declarations.

Completely close Firefox and launch it again.

The additional top rounding should now disappear.

If the GTK styling does not work in your environment, check your Firefox version and window protocol through `about:support`. GTK, Wayland, and XWayland behavior can differ between builds.

## 2. Fix Microsoft Edge Custom Theme Persistence

Another issue I encountered was that Microsoft Edge could preview a built-in color theme, but the selected color disappeared after restarting the browser.

My environment was:

- Ubuntu 26.04
- KDE Plasma 6
- Wayland
- Microsoft Edge 158.0.4370.61

The appearance settings were available at:

`edge://settings/appearance`

However, selecting a color did not consistently result in a persistent theme.

### 2.1 Inspect Edge's Theme Configuration

Edge stores browser preferences in its profile directory.

On Linux, the default profile is generally located at:

```text
~/.config/microsoft-edge/Default/
```

The main preference file is:

```text
Preferences
```

You can inspect the theme-related settings using Python:

```python
import json
from pathlib import Path

preferences = Path.home() / ".config/microsoft-edge/Default/Preferences"

with preferences.open(encoding="utf-8") as f:
    data = json.load(f)

print("extensions.theme:", data.get("extensions", {}).get("theme"))
print("browser.theme:", data.get("browser", {}).get("theme"))
```

In my case, the output showed:

```text
extensions.theme: {'id': '', 'system_theme': 0}
browser.theme: {'color_scheme2': 1}
```

This indicated that the selected appearance had not resulted in an active theme extension being recorded in the profile.

I also inspected the browser's extension directory:

```bash
ls -la ~/.config/microsoft-edge/Default/Extensions/
```

By examining each extension's `manifest.json`, I found that the newly downloaded extension was actually a new-tab page extension rather than a browser theme.

This helped distinguish between a normal extension and a theme extension.

### 2.2 Generate a Local Browser Theme

Chromium-based browsers support theme extensions through a `manifest.json` file.

Unlike an ordinary browser extension, a theme extension can define the colors of browser interface elements.

A simplified theme manifest looks like this:

```json
{
  "manifest_version": 3,
  "name": "My Custom Theme",
  "version": "1.0",
  "theme": {
    "colors": {
      "frame": [219, 234, 254],
      "frame_inactive": [226, 232, 240],
      "toolbar": [248, 250, 252],
      "tab_text": [30, 41, 59],
      "tab_background_text": [51, 65, 85],
      "bookmark_text": [30, 41, 59],
      "ntp_background": [248, 250, 252]
    }
  }
}
```

Each color is represented by an RGB array.

For example:

- `frame`: Browser window frame and tab strip background.
- `frame_inactive`: Inactive window frame.
- `toolbar`: Toolbar background.
- `tab_text`: Active tab text.
- `tab_background_text`: Inactive tab text.
- `bookmark_text`: Bookmark text.
- `ntp_background`: New tab page background.

You can create this manifest manually, but editing RGB values repeatedly is inconvenient.

I decided to build a small visual tool to make the process easier.

## 3. Introducing Edge Theme Studio

[Edge Theme Studio](https://github.com/durban89/edge-theme-studio) is a lightweight Python application that lets you visually customize browser theme colors and generate a valid `manifest.json` file.

<https://github.com/durban89/edge-theme-studio>

The project was created to simplify the process of generating local browser themes without manually editing JSON files.

### 3.1 Features

The tool includes:

- **Live Preview:** See how your selected colors affect a simulated browser interface.
- **Color Presets:** Choose from several predefined color schemes.
- **Custom Colors:** Adjust individual browser interface colors.
- **Theme Naming:** Give your custom theme a name.
- **Manifest Generation:** Generate a Chromium-compatible theme manifest.
- **Local Processing:** All configuration is handled locally.
- **Zero External Dependencies:** Uses Python's standard library.

Available presets include:

- Soft Blue
- Mint Green
- Warm Sand
- Lavender
- Nord Dark
- Slate Dark

### 3.2 Run Edge Theme Studio

Clone the repository:

```bash
git clone https://github.com/durban89/edge-theme-studio.git

cd edge-theme-studio
```

Start the application:

```bash
python3 edge_theme_studio.py
```

Python 3.7 or later is recommended.

The application starts a local HTTP server and automatically opens the interface in your browser.

By default, it uses:

```text
http://127.0.0.1:18765
```

You can also customize the port and output directory:

```bash
python3 edge_theme_studio.py \
  --port 8080 \
  --dir ~/my-custom-theme \
  --no-browser
```

### 3.3 Customize Your Browser Theme

The interface provides a collection of predefined color schemes and individual color selectors.

You can select a preset or customize each color manually.

The live preview updates as you change the colors, allowing you to see the approximate appearance before generating the theme.

Once you are satisfied with the result, click:

**Generate & Write manifest.json**

The tool generates the theme manifest in the target directory displayed in the interface.

### 3.4 Install the Generated Theme in Edge

After generating the manifest, you need to load the theme into Microsoft Edge.

1. Open `edge://extensions`.
2. Enable Developer mode.
3. Click **Load unpacked**.
4. Select the target directory displayed by Edge Theme Studio.

Edge will load the generated theme and apply its colors.

<mark>Note:</mark> The first installation requires manually loading the unpacked theme. After modifying the colors and generating a new manifest, reload the theme through the extensions page to apply the changes.

The generated theme directory must remain in place because Edge references the local theme package.

## 4. Why I Built This Tool

The original problem was relatively small: Firefox had larger rounded corners than Edge, and Edge's custom color selection was not persisting after restarting.

While investigating these issues, I found that browser appearance customization involves several different layers:

- GTK styling and client-side decorations.
- KDE Plasma window decorations.
- Browser-specific appearance settings.
- Chromium theme extensions and manifest configuration.

Instead of repeatedly editing JSON files and manually converting hexadecimal colors into RGB arrays, I turned the solution into a small standalone application.

Edge Theme Studio makes this process much easier by providing a visual interface, predefined palettes, live previews, and automatic manifest generation.

## 5. Conclusion

Linux desktop customization often requires understanding how the desktop environment and individual applications interact.

For Firefox, GTK3 CSS provides a way to adjust window decorations without changing every GTK application.

For Microsoft Edge, a locally generated theme extension provides an alternative way to customize browser colors and retain them across restarts.

If you encounter similar theme customization issues, you can try [Edge Theme Studio](https://github.com/durban89/edge-theme-studio).

The project is open source, lightweight, and does not require additional Python packages.