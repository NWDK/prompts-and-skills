# Screenshot Feedback

A Mac menu bar app for showing an AI agent what you mean. Drag an area, mark it up, give each mark a note, and paste one path into the chat.

![The marking window: a GitHub page with a red box, a green arrow and a blue pin, each with its note in the side panel](screenshot-feedback-marking-window.png)

## Known limits

- macOS 13 or later. Built and used on Apple silicon, macOS 26.
- The hotkeys and the apps Done can switch to are fixed in the source (`registerHotKeys()`, `agentApps`).

## Install

**With your agent.** If you use an agent that can run commands on your Mac (Claude Code, Codex, Cursor), paste this into it:

```text
Install Screenshot Feedback on my Mac from
https://github.com/NWDK/prompts-and-skills/tree/main/tools/screenshot-feedback
using the Install steps in its README. If Apple's command line tools are
missing, start their installer and wait for me to finish it. When the app is
running, tell me how to allow Screen Recording for it.
```

**Or in Terminal.** Open Terminal (⌘Space, type Terminal, press Return).

1. Run this. If a window opens, click Install and wait for it to finish. If it says the tools are already installed, go to step 2.

   ```bash
   xcode-select --install
   ```

2. Run these:

   ```bash
   git clone https://github.com/NWDK/prompts-and-skills
   cd prompts-and-skills
   bash tools/screenshot-feedback/build.sh --open
   ```

   A pencil icon appears in the menu bar.

**Then allow Screen Recording.** Press ⌥⇧4 and drag an area. macOS asks for Screen Recording: turn it on in System Settings › Privacy & Security › Screen & System Audio Recording. Quit Screenshot Feedback from its menu bar icon, then open it again (⌘Space, type Screenshot Feedback). The first shot of a Chrome or Safari page asks to read the page address, so the note can say which page you were on.

**To update,** run `git pull` in the `prompts-and-skills` folder, then the `build.sh` line again. macOS asks for both permissions again, because each build is signed on your Mac and counts as a new app.

**To remove it,** quit from the menu and delete the app from `~/Applications`. Your shots stay where they are.

## Use

| Keys | |
|---|---|
| ⌥⇧4 | Quick shot. Drag an area (Space for a window); a click without a drag, or either shortcut again, cancels. Saves the PNG and copies its path. |
| ⌥⇧5 | Mark-up shot. Same capture, then the marking window. **Done** saves the marked PNG and a `.md` note, copies the note's path and switches to Claude (or ChatGPT, or stays put: set in the menu). |

In the marking window: Pin `P`, Arrow `A`, Line `L`, Box `B`, Draw `D`, Text `T`, grid `G`. Colours `1` to `5`: red, green, blue, black, white. Drag a mark with Arrow, Line or Box to move it, or a label with Text. To recolour a mark, click it, then pick a colour. ⌘Z undoes, ⌘↩ is Done. The menu can also mark up the last quick shot.

Give the agent the `.md`. It names the image and lists each mark with its colour, note and position, the text in the shot, and the app, window and page address that were in front when you pressed the keys.

## In the background

- Starts at login. Toggle it in the menu.
- Shots live in `~/Pictures/Screenshot-Feedback/`. At launch and every six hours the app moves its own expired shots to the Trash: 14 days old in the folder itself, 30 in a project subfolder. It never touches `keep/` or any file without its date-stamped name.
- No network calls. Text in the shot is read on the Mac (Vision).

## How it works

- Capture is macOS's own `screencapture -i`, so the drag works exactly like ⌘⇧4.
- Hotkeys use Carbon `RegisterEventHotKey`: they work in any app and need no Accessibility permission.
- Marks are drawn on a transparent layer and composited onto the original in Swift, at full resolution.
- The `.md` carries its own instructions for the agent, so any agent that reads files can use it.

## Files and test

`ScreenshotFeedback.swift` is the app, `editor/` the marking window, `make-icon.swift` draws the icon, `build.sh` builds and installs.

```bash
bash tools/screenshot-feedback/test.sh
```

Builds into a scratch folder and checks the cleanup rule against planted files and which capture sizes count as a stray click. Leaves your installed copy alone.
