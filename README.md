<p align="center">
  <img src="assets/banner.svg" alt="Medieval Fantasy Vencord Theme banner" width="100%">
</p>

# Medieval Fantasy Vencord Theme

A dark stone-and-wood [Vencord](https://vencord.dev) theme with gold trim, engraved-looking borders, and torchlight accents. Think old stone hall lit by candles, not a cartoonish "knights and dragons" skin — gold is used sparingly as trim, and the background effect is kept faint on purpose.

## What's in it

- **Background** — a dark stone gradient with a soft green torch-glow near the top and a gentle vignette toward the edges, all static.
- **Real transparency** — chat, sidebar, and member list panels stay semi-transparent with a light blur, so the stone/wood background is visible through them without ever covering the screen or getting in the way of reading text.
- **A very faint ember effect** — a handful of small glowing specks slowly rise in the background, like sparks off a torch somewhere out of frame. Low opacity, slow, easy to turn off if you'd rather not have it.
- **Gothic-leaning fonts** — [Cinzel](https://fonts.google.com/specimen/Cinzel) for headers and titles, [EB Garamond](https://fonts.google.com/specimen/EB+Garamond) for regular text (an old-book serif that's still comfortable to read at length). Code blocks are untouched and stay monospace.
- **Gold accent throughout** — buttons, links, avatar rings, and the message box focus glow all use a muted gold instead of Discord's default blurple.
- **Wax-seal style notifications** — unread badges are a deep wine red with a thin gold rim instead of the default flat red, and mentioned messages get a gold left border instead of the default highlight.
- **A few small interaction touches** — messages fade in gently, hovering a message adds a faint gold tint, avatars get a thin gold ring that brightens on hover, reactions lift slightly. Nothing flashy.

## Installing

Full instructions for both the desktop app and the browser extension are in [`docs/INSTALL.md`](docs/INSTALL.md). Short version for desktop:

1. Download [`themes/MedievalFantasy.theme.css`](themes/MedievalFantasy.theme.css)
2. Discord → **User Settings → Vencord → Themes → Open Themes Folder**
3. Drop the file in there
4. Back in the Themes tab, refresh, then enable it

For the browser extension, local files don't work — use QuickCSS or an Online Theme Link instead. See `docs/INSTALL.md`.

## Customizing

Colors, and how visible/fast the embers are, are collected at the top of the file under `:root`. See [`docs/CUSTOMIZATION.md`](docs/CUSTOMIZATION.md) for common tweaks — swapping gold for silver, turning the embers off, changing the wine-red accent to forest green, etc.

## Notes

- This is a client mod theme for Vencord. Client mods technically fall outside Discord's official Terms of Service, though in practice there are no known cases of anyone getting banned just for using one.
- Purely CSS-based theming like this can restyle almost everything you see — colors, fonts, borders, spacing, small animations — but it can't replace the actual Discord app icon, taskbar icon, or splash screen, since those live in the application's own files rather than something rendered through CSS. That kind of change needs direct patching of the installed app, which is a different (and riskier) project than a drop-in theme.
- Discord occasionally renames internal CSS classes when it updates, which can break parts of any theme. If something looks off, open an issue.
- The Google Fonts `@import` at the top may get blocked by CSP on the browser extension — see the troubleshooting table in `docs/INSTALL.md`.

## License

MIT — see [`LICENSE`](LICENSE).
