# Customizing

Everything you'd normally want to tweak lives in the `:root { ... }` block near the top of `MedievalFantasy.theme.css`.

```css
:root {
  --mf-gold: #c9a34d;          /* main accent color */
  --mf-gold-bright: #e8c877;
  --mf-wine: #6e1f2a;          /* used for notification badges */
  --mf-forest: #3a4a35;        /* the faint glow near the top of the background */
  --mf-stone-dark: #17140f;    /* darkest background color */
  --mf-stone-mid: #221d16;
  --mf-wood-panel: #2a2118;
  --mf-accent: #c9a34d;        /* used for buttons, badges, links */

  --mf-ember-opacity: 0.18;    /* how visible the drifting embers are, 0–1 */
  --mf-ember-speed: 22s;       /* lower = faster rise */
}
```

## Common tweaks

### Turn the embers off entirely
Delete (or comment out) the `body::after` block under "Drifting embers", along with its `@keyframes mf-embers-rise`. You'll keep the stone background and vignette, just without any movement.

### Make the embers dimmer or slower
```css
--mf-ember-opacity: 0.08;
--mf-ember-speed: 40s;
```

### Swap gold for silver
```css
--mf-gold: #b8bfc9;
--mf-gold-bright: #e2e7ec;
--mf-accent: #b8bfc9;
```
These three variables are used almost everywhere (buttons, avatar rings, scrollbar, badges), so changing them re-colors most of the theme at once.

### Change the notification color
Notification badges currently use `--mf-wine` (deep red) with a gold rim. To use forest green instead:
```css
[class*="numberBadge_"] {
  background-color: var(--mf-forest) !important;
  border: 1px solid var(--mf-gold) !important;
  color: var(--mf-gold-bright) !important;
}
```

### Change the fonts
```css
--mf-font-body: 'EB Garamond', 'gg sans', Georgia, serif;
--mf-font-display: 'Cinzel', 'gg sans', Georgia, serif;
```
If you swap in a font that isn't a Discord default, update (or add to) the `@import` line at the top of the file so it actually loads.
