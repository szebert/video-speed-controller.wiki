Open Source Video Speed Controller requests only the permissions needed to control HTML5 video playback.

## `activeTab`

Used to identify the website in the currently active tab when you open the extension popup.

Opening the popup does not automatically give OS VSC permanent access to the website.

## `storage`

Used to save extension settings and per-site playback-speed preferences.

Per-site preferences may use Chrome Sync so that they can follow you between Chrome profiles when Chrome Sync is enabled.

## `scripting`

Used to run the video-speed controller on websites where you have granted OS VSC access.

## Website access

OS VSC supports the optional host permissions:

- `http://*/*`
- `https://*/*`

These permissions are **not granted when the extension is installed**.

You can grant access:

- to an individual website from the extension popup, or
- to all websites from Settings

Website access is necessary for OS VSC to find HTML5 video elements and change their playback speed.

## Why does Chrome say the extension can "read and change data"?

Chrome uses broad permission language for extensions that can execute code on a webpage.

OS VSC uses this access to detect HTML5 video elements and control their playback speed.

It does not send the contents of websites you visit to the developer.

## Revoking access

Website permissions can be removed at any time through OS VSC or Chrome's extension settings.