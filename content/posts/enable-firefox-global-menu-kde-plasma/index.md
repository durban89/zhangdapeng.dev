+++
title = "How to Enable the Global Menu for Firefox in KDE Plasma"
slug = "enable-firefox-global-menu-kde-plasma"
date = 2026-12-10T14:00:00+08:00
lastmod = 2026-12-10T14:00:00+08:00
description = "Learn how to fix the missing Firefox global menu in KDE Plasma by enabling GTK global menu settings and checking system dependencies."
tags = ["Linux", "KDE Plasma", "Firefox", "Desktop Environment"]
categories = ["Linux"]

toc = true

image = "cover.png"
image_alt = "Firefox global menu integration in KDE Plasma Linux desktop"
+++

## Introduction

KDE Plasma provides a Global Menu feature that allows application menus to appear in the desktop panel instead of inside individual application windows.

However, you may notice that the Global Menu works with some browsers but not others.

For example:

- Microsoft Edge: Global Menu works.
- Google Chrome: Global Menu works.
- Mozilla Firefox: Global Menu does not appear.

This behavior is related to how each application integrates with the desktop environment. Firefox may require additional configuration to export its application menu through GTK.

This guide explains how to enable the Global Menu in Firefox.

## 1. Check the KDE Plasma Global Menu

Before changing Firefox settings, make sure the Global Menu widget is already added to your KDE Plasma panel.

You can test it with native KDE applications such as:

- Dolphin
- Kate

If their menus appear correctly in the panel, the Global Menu itself is working.

If Firefox is the only application with this problem, continue with the following steps.

## 2. Enable Global Menu Support in Firefox

Firefox provides configuration options through `about:config`.

Follow these steps:

1. Open Firefox.
2. Enter `about:config` in the address bar.
3. Accept the warning to continue.
4. Search for the following preferences:

```text
widget.gtk.global-menu.enabled
widget.gtk.global-menu.wayland.enabled
```

5. Set the relevant preferences to `true`.

The first preference enables GTK Global Menu integration. The second controls the corresponding integration for Wayland sessions.

If you are using Wayland, make sure the Wayland preference is enabled as well.

**Note:** These preferences may vary depending on the Firefox version and build. If a preference does not exist, do not assume that manually creating it will enable support.

## 3. Restart Firefox

After changing the preferences:

1. Completely close Firefox.
2. Make sure no Firefox processes remain running.
3. Launch Firefox again.
4. Check whether its application menus appear in the KDE Plasma panel.

Restarting the application is necessary because menu integration is initialized when Firefox starts.

## 4. Check GTK AppMenu Dependencies

If the Global Menu still does not work, check whether your Linux distribution provides the required GTK AppMenu integration modules.

On Ubuntu-based systems, you can check the availability of these packages:

```bash
sudo apt update
sudo apt install appmenu-gtk3-module appmenu-gtk2-module
```

Package availability varies by distribution and release. These modules are not universally required, so install them only if they are available and relevant to your desktop environment.

After installing the packages, log out and log back into your desktop session, then restart Firefox.

## 5. Consider Firefox Installation Methods

The way Firefox is installed can also affect desktop integration.

Common installation methods include:

- APT packages
- Snap packages
- Flatpak packages
- Mozilla's official distribution

Sandboxed applications may have different access to host desktop integration components.

If the configuration does not work, check your Firefox installation method and whether the application can access the required desktop integration services.

## Conclusion

When the KDE Plasma Global Menu works in Chrome and Edge but not Firefox, the problem is likely related to Firefox's GTK menu integration rather than the Plasma panel itself.

The recommended troubleshooting order is:

1. Verify that the KDE Global Menu widget works with native applications.
2. Enable the relevant Firefox `about:config` preferences.
3. Completely restart Firefox.
4. Check GTK AppMenu dependencies if necessary.
5. Consider installation and sandbox restrictions.

Once the integration is enabled, Firefox can display its application menu in the KDE Plasma Global Menu, providing a more consistent desktop experience.