# Gallery

![The gallery open in Chrome at localhost:7477: a pinned dashboard and collection above a line, then collections, a video, a CSV table, JSON, Markdown and Python cards](assets/gallery-demo.png)

**Gallery is File Explorer or Finder, but for AI-generated artifacts.** Review and manage everything your AI makes in one place.

Every web page, chart, document, data file, image and video your AI generates is an **artifact**. Your AI saves them in one folder on your computer. You open, review, edit and delete them in Gallery.

## Features

**Add artifacts**
- **Automatic:** anything your AI saves to the artifacts folder appears within a second. See [Connect your AI](#connect-your-ai).
- **Paste** text, code, a web page or a file with **Ctrl+V** (**Cmd+V** on a Mac), then choose **Save to gallery**.
- **Drag and drop** files onto the page.
- **Link a large video or image** by pasting its path, for example `D:\Renders\cut-03.mp4`. The file stays where it is.

**Find and organise**
- **Search** by name, filter by kind with the tags, or **group by** file type or date.
- **Collections** keep related artifacts together under one card.
- **Pins** keep what you choose at the top.

**Review and edit**
- **Edit** with a live preview. You can undo the last 10 saves.
- **Export** Markdown to HTML, Word or PDF, web pages to PDF or PNG, and diagrams to SVG or PNG.

**The gear menu**
- **Import files** from your computer.
- **Recycle Bin** keeps deleted artifacts until you restore them or empty it.
- **Bulk action** pins, deletes or adds several artifacts to a collection at once.

## Supported file types

| Kind | File types |
|---|---|
| Web pages | `.html` `.htm` |
| Documents and text | `.md` `.txt` `.srt` |
| Data | `.csv` `.json` |
| Code and config | `.py` `.js` `.ts` `.css` `.xml` `.yaml` `.yml` |
| Diagrams | `.svg` `.mermaid` `.mmd` |
| Images | `.png` `.jpg` `.jpeg` `.gif` `.webp` |
| Video | `.mp4` `.m4v` `.webm` `.mov` `.mkv` |
| Audio | `.mp3` `.wav` `.m4a` `.aac` `.ogg` `.flac` |

You can edit everything except images, video, audio and `.srt`. Any other file gets a card showing its type.

## Install

Gallery does not support OneDrive folders. If your Documents folder is in OneDrive, the installer tells you.

### Windows
1. Download `ClaudeGallery-Setup.exe` from [Releases](https://github.com/HyperBioGhost/claude-gallery/releases/latest) and open it.
2. If Windows shows "Windows protected your PC", click **More info**, then **Run anyway**. The installer is not signed.
3. Follow the installer.

### Mac
1. Download `ClaudeGallery.pkg` from [Releases](https://github.com/HyperBioGhost/claude-gallery/releases/latest) and open it. macOS blocks it, because it is not signed by Apple.
2. Go to **System Settings → Privacy & Security**, find "ClaudeGallery was blocked" and click **Open Anyway**.
3. Follow the installer.

If **Open Anyway** is missing, type `sudo xattr -r -d com.apple.quarantine ` in Terminal (keep the space at the end), drag the `.pkg` into the window and press Enter. Then open the `.pkg` again.

### Open it
Double-click **Gallery Server Starter** on your Desktop, or go to **http://localhost:7477**. Gallery starts with your computer. If another program uses that address, the shortcut still opens the right one.

## Connect your AI

| Your AI | What to do |
|---|---|
| **Claude Code** | Nothing. The installer sets it up. |
| **Codex, Kiro, Cursor and other agents** | Copy [the gallery instructions](https://github.com/HyperBioGhost/claude-gallery/blob/main/src/claude-instructions.md) into your agent's standing instructions: `AGENTS.md` in your project for Codex, a new `.md` file in `.kiro/steering` for Kiro, **Settings → Rules → User Rules** for Cursor. |
| **A chatbot in your browser** | Copy its output and paste it into Gallery. |

To test it, ask your AI to make a small web page. To file something straight away, name the collection when you ask: "make the deck and put it in the Holiday launch collection".

## Update

When a new version is out, a **"vX.Y.Z available"** button appears at the top of the page. Click it, then download and run the installer as you did the first time. Your artifacts, collections and pins stay as they are.

If you copied the gallery instructions into another agent, replace them with [the latest](https://github.com/HyperBioGhost/claude-gallery/blob/main/src/claude-instructions.md).

## Uninstall

Your artifacts stay on your computer until you delete their folder.

**Windows:** Settings → Apps → Claude Gallery → Uninstall.

**Mac:** run these in Terminal:

```bash
launchctl bootout gui/$(id -u)/com.claude-gallery.server
sudo rm /Library/LaunchAgents/com.claude-gallery.server.plist /usr/local/bin/claude-gallery-server /usr/local/bin/open-claude-gallery
sudo rm -r /Library/ClaudeGallery
sudo pkgutil --forget com.claude-gallery.server
```

Then run `open -e ~/.claude/CLAUDE.md` and delete everything from `<!-- claude-gallery-start -->` to `<!-- claude-gallery-end -->`.

If you copied the gallery instructions into another agent, delete them there too.

## Files and privacy

| | Windows | Mac |
|---|---|---|
| Artifacts | `Documents\ClaudeGallery\artifacts` | `~/ClaudeGallery/artifacts` |
| Log | `Documents\ClaudeGallery\gallery.log` | `~/ClaudeGallery/gallery.log` |
| Claude Code instructions | `%USERPROFILE%\.claude\CLAUDE.md` | `~/.claude/CLAUDE.md` |

**Privacy:** only your computer can open Gallery, and it never uploads your artifacts. It goes online to load the libraries its page uses and to check for a new version. To turn the check off on Windows, run `setx CLAUDE_GALLERY_NO_UPDATE_CHECK 1` in PowerShell and restart your computer. On a Mac, run `launchctl setenv CLAUDE_GALLERY_NO_UPDATE_CHECK 1`, then `launchctl kickstart -k gui/$(id -u)/com.claude-gallery.server` in Terminal; repeat after restarting the Mac.

**Report a problem** on the [Issues page](https://github.com/HyperBioGhost/claude-gallery/issues) and attach the log.

[//]: # (そうしろと囁くのよ、私のゴーストが)
