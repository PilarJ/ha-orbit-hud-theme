# Orbit HUD

A futuristic heads-up-display theme for [Home Assistant](https://www.home-assistant.io/): deep dark background, cold cyan glow, thin lines and ring-shaped gauges. One theme, two modes (dark and light), switched automatically by your profile setting.

![Orbit HUD dark, desktop](images/dark-desktop.png)

| Dark | Light |
|---|---|
| ![Dark mobile](images/dark-mobile.png) | ![Light mobile](images/light-mobile.png) |

![Orbit HUD light, desktop](images/light-desktop.png)

## Design notes

- Cold cyan palette with **one** warm accent used for alarms (and heating in climate cards).
- Static background (soft radial glow + 24 px dot grid). No animated scan lines, so it is easy on tablets mounted on a wall and respects `prefers-reduced-motion`.
- 4 px card radius, 1 px cyan border, very faint outer glow. No `backdrop-filter`, so older tablets stay smooth.
- Text contrast of 4.5 : 1 or better and state icons of 3 : 1 or better in both modes, with one documented exception (see [Accessibility](#accessibility)).
- State is never shown by colour alone: Home Assistant also writes the text state next to the icon.

## Install

### HACS (recommended)

Orbit HUD is not (yet) in the HACS default list, so add it as a custom repository:

1. HACS → three-dot menu → **Custom repositories**.
2. Repository: `https://github.com/PilarJ/ha-orbit-hud-theme`, type **Theme** → **Add**.
3. Find **Orbit HUD** in HACS and **Download** it.
4. Make sure themes are loaded in `configuration.yaml`:

   ```yaml
   frontend:
     themes: !include_dir_merge_named themes
   ```

5. Restart Home Assistant, or call **Developer tools → Actions → `frontend.reload_themes`**.
6. Open your **Profile** (bottom of the sidebar) → **Theme** → **Orbit HUD**. Leave *Dark theme* on **Auto** to follow your device, or force one mode.

### Manual

1. Download [`themes/orbit-hud.yaml`](themes/orbit-hud.yaml) and put it into `/config/themes/`.
2. Add the `frontend: themes:` block from step 4 above if you do not have it yet.
3. Reload themes (or restart) and select **Orbit HUD** in your profile.

## Optional: Chakra Petch heading font

Headings and big numbers look best in [Chakra Petch](https://fonts.google.com/specimen/Chakra+Petch) (SIL Open Font License). The font files are bundled here so nothing is loaded from Google (no external requests, GDPR friendly). Without it the theme falls back to `Rajdhani`, then the system font, and still works.

1. Copy the contents of the [`fonts/`](fonts/) folder to `/config/www/orbit-hud/` (so you get `/config/www/orbit-hud/fonts.css` and the two `.ttf` files).
2. **Settings → Dashboards → ⋮ → Resources → Add resource**: URL `/local/orbit-hud/fonts.css`, type **Stylesheet**. (Enable *Advanced mode* in your profile if the Resources menu is missing.)
3. Hard-refresh the browser.

The body text keeps the default Home Assistant font on purpose: forms and settings stay readable.

## Optional: corner marks, icon glow, alarm pulse

The core theme uses plain Home Assistant variables only. An extra styling layer adds:

- L-shaped corner marks on cards,
- uppercase, letter-spaced card titles,
- a soft glow on active tile icons,
- a pulsing border on a **triggered** alarm panel / alarm tile (disabled when the OS asks for reduced motion),
- tabular numbers for sensor values.

It is shipped inside the same theme file and ignored when no styling add-on is installed. Install **one** of:

| Add-on | Home Assistant | Theme keys used |
|---|---|---|
| [UIX](https://github.com/Lint-Free-Technology/uix) (successor of card-mod) | 2026.8 and newer | `uix-theme`, `uix-card` |
| [card-mod](https://github.com/thomasloven/lovelace-card-mod) | up to 2026.7 | `card-mod-theme`, `card-mod-card` |

> card-mod 4.2.1 does not apply theme styles on Home Assistant 2026.8+ (tracked upstream in thomasloven/lovelace-card-mod#606). Use UIX there. The layer was verified with UIX 9.2.0 on Home Assistant 2026.12.0.

Install the add-on through HACS as described in its own README, then reload the page. Do not install both at once.

## Customising

All values live in [`themes/orbit-hud.yaml`](themes/orbit-hud.yaml). Colours are defined separately under `modes: dark` and `modes: light`. To tweak something without editing the file, create your own theme that copies the block you want to change.

## Accessibility

Contrast was measured in a real Home Assistant 2026.12 (demo integration) at 390, 820 and 1440 px, in both modes, on the dashboard, settings, entity dialog and dashboard editor. Primary text is 15.7 : 1 (dark) and 16.9 : 1 (light); the cyan accent is 10 : 1 (dark) and 5.7 : 1 (light).

Known exception: the filled "Disarmed" chip of the alarm panel card has text contrast around 3.4–3.7 : 1, because Home Assistant draws it from the *disarmed* state colour. It is large, bold UI text, but see the [issues](https://github.com/PilarJ/ha-orbit-hud-theme/issues) if you need stricter values.

## Compatibility

Tested on Home Assistant 2026.12.0. Theme `modes` (dark/light in one theme) need Home Assistant 2021.12 or newer; some variables used here (`ha-font-family-heading`, `ha-dialog-surface-background`) only affect recent versions and are ignored by older ones.

## Releasing

HACS offers only regular GitHub releases as versions (pre-releases are hidden), so every version is published by a tag:

1. Make sure `main` contains everything you want to ship.
2. Tag and push: `git tag v0.1.1 && git push origin v0.1.1`.
3. The `Release` workflow creates a regular (not pre-release) GitHub release with generated notes and marks it as latest.

## Contributing

Issues and pull requests are welcome. CI runs the HACS validation and `yamllint` on every push.

## License

[MIT](LICENSE) © Jakub Pilař. The bundled font Chakra Petch is © The Chakra Petch Project Authors, licensed under the [SIL Open Font License 1.1](fonts/OFL.txt).
