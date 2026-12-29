# Changelog

## Unreleased

- New `time_weight` option: the thickness of the clock digits (100–900).
- New `weather_scale` option: the size of the temperatures and weather icons at the top, without changing the rest of the card.
- New `theme_colors` option: the accent, secondary, clock and text colors follow the Home Assistant theme.
- New `colon_blink` option: turn off the blinking colon.
- Fix: the clock digits were clipped at the bottom and right edge. The gradient now covers the whole glyph.
- Fix: keep the greeting and weather side by side on narrow cards, and wrap long greetings within the available width.

## 1.0.2

- The forecast comes back by itself after Home Assistant restarts: the subscription retries when the weather integration is not ready yet and subscribes again after a reconnection.

## 1.0.1

- README: how to avoid the browser cache when updating a manual installation.

## 1.0.0

First release.

- Big clock that fills the free space, with date, greeting and seconds bar (24 or 12 hours).
- Animated weather icons, current conditions, today's high and low, humidity and wind.
- Weather from a Home Assistant weather entity or from Met.no for a place picked on a map.
- Optional completion of missing forecast days with Met.no.
- Outdoor temperature and humidity sensors, indoor temperature next to the outdoor one.
- Up to 7 forecast days, showing only the days that fit.
- Calendar chips for today and tomorrow with types (label, icon, color) and waste collection examples.
- Dark, light and automatic style, custom colors, glow, corner radius, fonts and text size.
- Standard tap, hold and double tap actions.
- Visual editor for every option. Translations: English, Italian, German, French, Spanish, Dutch.
