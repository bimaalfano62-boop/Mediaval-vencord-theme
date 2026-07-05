# Installing

## Desktop app

1. Make sure Vencord is installed ([vencord.dev](https://vencord.dev) if not).
2. Download [`themes/MedievalFantasy.theme.css`](../themes/MedievalFantasy.theme.css).
3. Discord → **User Settings** → **Vencord** → **Themes**.
4. Click **"Open Themes Folder"**. That opens:
   - Windows: `%appdata%\Vencord\themes`
   - macOS: `~/Library/Application Support/Vencord/themes`
   - Linux: `~/.config/Vencord/themes`
5. Drop the downloaded file in there.
6. Back in the Themes tab, click refresh, then enable the theme.
7. If nothing changes, reload Discord with `Ctrl+R` (`Cmd+R` on Mac).

## Browser extension (Discord web)

The browser version can't read local files the way the desktop app can, so there are two options.

### Option 1 — QuickCSS (fastest)

1. Discord (browser) → **Settings → Vencord → Themes**.
2. Open the **QuickCSS** editor.
3. Copy the whole contents of `MedievalFantasy.theme.css`, paste it in.
4. Save. It applies right away, no reload needed.

### Option 2 — Online Theme Link (toggleable like a normal theme)

The browser version reads themes from a URL. Once this is on GitHub, you'll have one:

1. Open `MedievalFantasy.theme.css` on GitHub, click **"Raw"**.
2. Copy that URL — something like:
   `https://raw.githubusercontent.com/tekorota/medieval-vencord-theme/main/themes/MedievalFantasy.theme.css`
3. Discord → **Settings → Vencord → Themes → Online Themes**.
4. Paste the URL into **Theme Links**, click outside the box (or press Enter).
5. Toggle the theme on in the list below.

If you edit the CSS on GitHub later, Discord picks up the new version automatically next time it refreshes.

## Troubleshooting

| Symptom | Cause / fix |
|---|---|
| Theme doesn't show up in the list | Check the file ends in `.css`, not `.txt`. Restart Discord. |
| Fonts don't change | The Google Fonts `@import` may be blocked by the browser's CSP. Delete the `@import` line at the top of the file — the rest of the theme still works, fonts just fall back to default. |
| Some styles disappeared after a Discord update | Discord occasionally renames its internal class names. Check the [Issues](../../issues) page or open one describing what broke. |
| Embers feel distracting | Lower `--mf-ember-opacity` or remove the `body::after` block entirely — see `CUSTOMIZATION.md`. |
