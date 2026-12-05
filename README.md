# 読む Japanese Reader: Home Assistant add-on

A Japanese reader with furigana, Jitendex look-up, translation and chat. It opens from Home Assistant's
sidebar (Ingress), behind your HA login. No port is opened.

## Install

1. In Home Assistant: **Settings → Apps** (Add-ons in older versions) → the store → **⋮** → **Repositories**.
   Add `https://github.com/dgg32/jp-reader-addon`.
2. Open **読む Japanese Reader** in the store and press **Install**.
3. In its **Configuration** tab, paste your OpenCode API key and press **Save**.
4. On the **Info** tab, turn on **Show in sidebar** (and **Auto update** if you like), then press **Start**.

The image is built for `aarch64` only (Raspberry Pi 4/5 and other 64-bit ARM boards).

This repository only holds the add-on's description; it is updated automatically on every release.

## Credits

The image ships a dictionary database built from:
- [Jitendex](https://jitendex.org) (CC BY-SA 4.0)
- [JMnedict](https://www.edrdg.org/enamdict/enamdict_doc.html), © the Electronic Dictionary Research and
  Development Group, under its [licence](https://www.edrdg.org/edrdg/licence.html) (CC BY-SA 4.0)

Both are redistributed in modified form (converted to SQLite) under the same licence.
