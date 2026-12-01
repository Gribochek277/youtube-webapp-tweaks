> Sanitized mirror of Forgejo `serhii/youtube-webapp-tweaks`. Source code is not published here.
>
> Commit texts: `commits/`. Need the code? Email: sergeyalpatov1@gmail.com
> Source: Forgejo `serhii/youtube-webapp-tweaks` | Synced: 2026-12-01T18:42:37Z

---

# YouTube Webapp Tweaks

A Brave extension for the YouTube web app. The extension does three tasks:

- It hides Shorts and the news shelf.
- It adds a fill-width mode to the player.
- It gives a message about a YouTube layout change.

![Results page without Shorts](docs/screenshot-search.png)

## Install

Do not assemble the extension. Brave installs the folder directly.

1. Open Brave.
2. Type `brave://extensions` in the address bar.
3. Set `Developer mode` to on.
4. Push `Load unpacked`.
5. Select this folder.

The extension operates in a usual Brave window and in the `youtube` app window.
This window uses the same Brave data.

Keep the folder in its current location. Brave reads the extension at each start.

## Use

### Shorts

The extension hides these items:

- the Shorts shelf on the home page, in the results of a query, in subscriptions and below a video,
- the Shorts item in the sidebar,
- a Shorts item in a list that is not a shelf.

The extension opens the URL `/shorts/<ID>` as a usual video.

![Popup window](docs/screenshot-popup.png)

Push the extension icon to stop one function. The page changes immediately. A reload is not necessary.

### News shelf

The extension removes the news shelf from the home page and from the results of a query.
The shelf name is different in each interface language.
The extension reads the shelf header and compares it with a list of names.

Set `Hide the news shelf` to off in the popup to keep the shelf.

### Fill-width mode

![The player in fill-width mode](docs/screenshot-fill.png)

1. Open a video.
2. Push the new button in the player. The button is to the left of the fullscreen button.
3. Push `Esc` or push the button again to close the mode.

The player uses the full window width in this mode.
The extension hides the page header, the sidebar and the comments.
The free space below the video becomes black. A push on this space does nothing.

For a vertical video, the player uses the full window height.
The video stays in the middle. The black space stays at the left and the right side.

The mode stays active when you go to the next video.
It stops when you open a different page, for example the home page.

### Layout messages

YouTube changes the page structure. A change can break the extension.

![The message window](docs/screenshot-alert.png)

If the extension breaks, a small window shows in the lower right corner of the page.
The window gives the cause. The extension shows one message for each problem in a browser session.

1. Push `Copy details`.
2. Put the text into a message to an AI agent.

The text contains the page address, the selectors, the ancestor chain and a sample of the markup.
The agent has the data for a repair.

A Shorts shelf that stays on the page causes this window.
A missing player or a missing player button causes this window too.

### Self-check

1. Push the extension icon.
2. Push `Check this page`.

The popup shows the result for each function.
Push `Copy report` to put the result and the last problems on the clipboard.

## Limits

- The extension operates on `www.youtube.com` only.
- The extension operates in the top frame only.
- The extension finds the news shelf only with a known header name. For a new interface language, add the name to the list.
- The fill-width mode operates on a video page only.
- The extension shows a window in the page. It does not use a system message.
- A vertical YouTube page for a phone is not a target.

## Troubleshooting

**The Shorts shelf stays on the page.**\
Push the extension icon and push `Check this page`.
A red line shows the defective function.
Push `Copy report` and send the text to the agent.

**The message window does not show.**\
Set `Layout breakage toasts` to on in the popup.

**The fill-width button is missing.**\
Set `Fill-width player button` to on in the popup. Reload the page.

**The mode has incorrect dimensions after a window resize.**\
Close the mode and open it again. Give the data from `Copy report`.

## Files

| Path | Content |
| --- | --- |
| `manifest.json` | Extension manifest, Manifest V3. |
| `src/content/main.js` | Start sequence, page observer, navigation handler. |
| `src/content/styles.css` | All page styles, scoped to html classes. |
| `src/content/features/shorts.js` | Shorts detection, Shorts removal, report. |
| `src/content/features/news.js` | News shelf detection and removal. |
| `src/content/features/fill.js` | Player button, geometry, black overlay. |
| `src/content/features/redirect.js` | `/shorts/<ID>` to `/watch?v=<ID>`. |
| `src/content/lib/alerts.js` | Message window, report text, clipboard. |
| `src/content/lib/diagnostics.js` | Self-check for the popup and for the automatic check. |
| `src/content/lib/settings.js` | Values in `chrome.storage.local`. |
| `src/content/lib/util.js` | Small helpers. |
| `src/popup/` | Popup window: buttons, self-check, report. |
| `icons/` | Icon source and PNG icons. |

## Repair after a YouTube change

1. Read the copied text.
2. Compare the ancestor chain with the selectors in `src/content/features/shorts.js` or `src/content/features/fill.js`.
3. Add the new selector to the list. Keep the previous selector.
4. Increase the version in `manifest.json`.
5. Push the reload icon for the extension on `brave://extensions`.
6. Push `Check this page` in the popup.

The browser does not update the extension automatically.

## Test

A manual test sequence:

1. Open the results of a query. No Shorts shelf shows.
2. Open a video. The new button shows in the player.
3. Push the button. The player uses the full width. A push below the video does nothing.
4. Push `Esc`. The page comes back.
5. Open a `/shorts/<ID>` URL. The page shows `/watch?v=<ID>`.

## License

MIT. See `LICENSE`.
