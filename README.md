# Xusix Theme for Mastodon

A red, dark-chrome theme for Mastodon **5.0** (vanilla upstream only).
It overrides Mastodon 5.0's design tokens with the Xusix red brand ramp
(see `app/javascript/styles/xusix/variables.scss`), keeps the raised
dark chrome for buttons and the page background, and keeps the old
horizontal, image-faded link cards.

It is not a glitch-soc flavour/skin — that is a separate, later piece of
work. It also does not try to restyle the 5.0 navigation panel or column
header: those are CSS Modules in 5.0, so they follow the theme's base
tokens (`--color-bg-desktop` / `--color-bg-primary`) instead of having
their own gradient chrome. See the notes in
`app/javascript/styles/xusix.scss` and `app/javascript/styles/xusix/diff.scss`.

## Install (non-Docker)

Copy the files from `app/javascript/styles/` into the same path in your
Mastodon 5.0 installation, copy `app/javascript/images/` the same way,
and merge `config/themes.yml` from this repo into your installation's
`config/themes.yml` (it adds the `xusix` entry; the `default` entry is
upstream Mastodon 5.0's). Then rebuild assets as usual and select
“xusix” in Preferences → Appearance → Theme.

The theme declares no accent colours in `themes.yml`, so Mastodon does
not offer an accent picker for it — red is baked in.

## Install (Docker)

Use the `Dockerfile` in this repo to build a new image from a published
official Mastodon image:

```sh
./build.sh
```

The Dockerfile fetches the latest Mastodon release dynamically (the
GitHub API `releases/latest` lookup, overridable with
`--build-arg MASTODON_VERSION=vX.Y.Z`). That is a deliberate choice,
not an oversight: the next major release is a long way off, but a
rebuild can jump majors again — the accidental jump to 5.0 happened
exactly this way — and a major-version bump needs a theme audit first,
as 5.0's token system and CSS-Module navigation/column headers are
what this theme targets. Pin it with `--build-arg` if you want to
hold a version.

## Logos

The logo files live in `app/javascript/images/`. The inline logos
(`logo-symbol-icon.svg`, `logo-symbol-wordmark.svg`,
`logo_transparent.svg`) are already dynamic: they use `currentColor`,
so they follow Mastodon's `color: var(--color-text-primary)` and
change with the colour scheme. The standalone `logo.svg` (used as an
`<img>` by Mastodon's `render_logo` helper and as the admin-uploaded
custom app icon in the navigation header) cannot do that — an `<img>`
SVG is an isolated document — so it carries its own
`prefers-color-scheme` media query inside the file: dark strokes by
default, near-white in dark mode. That tracks the OS/browser
preference, not Mastodon's in-app Appearance setting, which is the
only mechanism available to a plain SCSS theme. Changing the file
does not update the already-uploaded app icon on a live instance:
re-upload it in the admin Branding settings after redeploying.
`app-icon.svg` stays a dark tile on purpose (it is the app/PWA
icon). `logo_full.svg` is unused in Mastodon 5.0 (upstream no longer
ships it) and was left alone.

## Files

- `app/javascript/styles/xusix.scss` — token overrides (dark, light,
  high-contrast), via Mastodon 5.0's `--base-color-*` system.
- `app/javascript/styles/xusix/variables.scss` — the Xusix / Cubik
  colour ramp (oklch).
- `app/javascript/styles/xusix/diff.scss` — scheme-invariant dark chrome
  (buttons, page background, tab bar).
- `app/javascript/styles/xusix/redesign.scss` — horizontal link cards,
  faded card images, no red-on-hover.
- `config/themes.yml` — theme entries for Mastodon 5.0's themes system.
