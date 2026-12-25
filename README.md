# Remote Copy

**[Download for macOS and Windows](https://github.com/qualipsolutions/remote-copy-releases/releases/latest)** · [All releases](https://github.com/qualipsolutions/remote-copy-releases/releases)

> **Test builds** may trigger system warnings. Check each release's signing status before installing.

Copy a query on your Windows PC, pick it on your Mac, then paste it into your editor. Remote Copy lets you browse clipboard history across paired computers. Your clipboard changes only when you choose an item.

![Neon Mint clipboard picker showing a SQL query, link and note from two demo computers](screenshots/history.png)

## Features

- **One searchable history.** Browse all connected machines, filter by device or select your own computer to see what you're sharing.
- **Text and screenshots.** Copy plain text, code and links. Preview a screenshot before sharing it, then paste the full-resolution PNG on another machine.
- **Per-device sharing.** Keep a colleague on **External** access and share individual cards. Give your own computers **Full access** to receive the current history and new clips automatically while sharing is on.
- **Direct connections.** Discover nearby computers on Wi-Fi or connect by IP address or Tailscale name. Clipboard traffic travels over an encrypted connection between paired machines. No Remote Copy account is required.
- **Keyboard shortcuts.** Open the picker with **Option + Shift + V** on Mac or **Alt + Shift + V** on Windows. Use the arrow keys and Enter, or press **Cmd/Ctrl + 1–9** to copy a numbered result.
- **In-app updates.** Check for releases in Settings. Choose **Update and restart** to download and verify the package before installation.

## Make it yours

Choose Neon Mint, Glass, Signal or Lunar. Mix the palette, clipboard cards, controls and machine list independently. Drag the sidebar divider to fit longer names. Remote Copy remembers your layout.

![Theme builder with the Glass preset selected and independent controls for cards, colors and the sidebar](screenshots/theme-builder.png)

_Both screenshots show demo data on macOS._

## Get started

1. Download the **macos-arm64.dmg** for Apple silicon or **windows-x64.exe** for Windows x64. Quit any earlier version. On Mac, drag Remote Copy into a writable Applications folder. On Windows, run Setup.
2. Open **Add machine** on both computers. Choose a nearby computer on one of them. Compare the full pairing code and confirm on both devices only if the codes match.
3. Enable sharing on the sender. New pairings start as **External**. To send one item, select your computer under **This machine**, choose **Share** on the card and select the recipient.
4. On the receiving computer, select the card and paste as usual.

**Sharing and privacy.** Pause sharing before copying sensitive text. Pausing, locking or quitting clears local history. Revoking access cannot erase copies already saved by someone else.

**About these downloads.** The updater uses the two `.signed` files. GitHub's source archives contain only this public documentation and screenshots. The application source is private.
