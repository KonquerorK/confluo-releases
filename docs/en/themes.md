# Themes and appearance

**Settings → Appearance** groups theme, palettes, density, fonts and animations.

## Theme: light, dark or automatic

Three exclusive choices, shown as a segmented control with the current state:

- **Light**: forces the light theme.
- **Dark**: forces the dark theme.
- **Automatic**: follows the Windows light/dark theme live (`prefers-color-scheme`) without restart.

Clicking a manual choice always disables hour scheduling and applies for real. Legacy settings (`autoTheme = "system"`) are migrated on load (`AppSettings::normalize`).

## Hour scheduling (optional)

Under the theme, a **Hour scheduling** toggle enables a range where dark mode applies automatically:

- start and end in full hours (0–23), handling midnight wrap (e.g. 19 → 7);
- one schedule at a time; a real toggle with visible state, no dropdown;
- when active, a manual theme click disables it;
- the UI re-evaluates the theme every minute.

## Palettes

- **12 Confluo palettes** and **14 classic palettes** (Catppuccin Mocha/Macchiato/Frappe/Latte, Nord, Dracula, Tokyo Night, Gruvbox dark/light, Solarized, One Dark, Rosé Pine, Ayu Dark), shown as cards with preview.
- **32 accent swatches** + custom color picker (hex `#rrggbb`).
- **Create my palette**: 1 to 3 base colors generate a full derived palette (`custom-<slug>`), up to 24 custom palettes.
- AA contrasts checked by appearance tests; UI colors only use theme tokens.

## Typography, density and animations

- UI and mono fonts (built-in or imported `.woff2/.woff/.ttf/.otf` fonts), size 10–24 px.
- Compact or comfortable density.
- **Animations** switch: disables transitions via `data-motion="off"`; `prefers-reduced-motion` is always respected.

## Dropdown menus

Menus (history actions, reasoning effort, attachments…) share the same styled Radix component: animated open/close, unified hover and keyboard focus, explicit selected state for choice menus, consistent separators and group labels.
