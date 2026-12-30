<p align="center">
  <a href="https://sp-night.github.io">
    <img src="https://raw.githubusercontent.com/sp-night/sp-night.github.io/main/public/logo-noite.svg" width="120" alt="SP Night — the Pico do Jaraguá at dusk, aviation beacon lit, the city's lights at the foot of the range">
  </a>
</p>

<h1 align="center">SP Night for <a href="https://github.com/junegunn/fzf">Fzf</a></h1>

<p align="center">
  <strong>The sodium lamp turns the whole city this colour.</strong><br>
  A dark colour scheme with São Paulo as its reference — the sodium street lamp,<br>
  exposed concrete, the free span of the MASP, the drizzle before the rain.
</p>

<p align="center">
  <a href="https://sp-night.github.io"><strong>sp-night.github.io</strong></a>
  &nbsp;·&nbsp;
  <a href="https://sp-night.github.io/palette">palette</a>
  &nbsp;·&nbsp;
  <a href="https://sp-night.github.io/spec">spec</a>
  &nbsp;·&nbsp;
  <a href="https://sp-night.github.io/ports">ports</a>
</p>

---

## The flavours

All three are dark, by decision. The previews below are synthetic — drawn from the
palette itself, so they can never drift from what you install.

### Noite Paulista — `sp_night_noite.conf`

The city at 3am. Blue-violet dark, the sodium lamp burning warm on top.

![Fzf themed with SP Night Noite Paulista](assets/preview-noite.svg)

### Garoa — `sp_night_garoa.conf`

The same window, seen through the drizzle. Flat grey — the garoa does not cool
the city down, it washes it out.

![Fzf themed with SP Night Garoa](assets/preview-garoa.svg)

### Pico do Jaraguá — `sp_night_jaragua.conf`

The same night, seen from the city's highest point. Near-black surfaces, with
the forest left to the accents — and the red-and-white tower lit at the summit.

![Fzf themed with SP Night Pico do Jaraguá](assets/preview-jaragua.svg)

## Install

fzf reads default options from the file named by `FZF_DEFAULT_OPTS_FILE`, so
the colours stay out of your shell rc.

Grab the flavour you want (or all three):

```sh
mkdir -p ~/.config/fzf
curl -Lo ~/.config/fzf/sp_night_noite.conf \
  https://raw.githubusercontent.com/sp-night/fzf/main/themes/sp_night_noite.conf
```

Then point fzf at it. In bash or zsh:

```sh
export FZF_DEFAULT_OPTS_FILE="$HOME/.config/fzf/sp_night_noite.conf"
```

In fish:

```fish
set -gx FZF_DEFAULT_OPTS_FILE ~/.config/fzf/sp_night_noite.conf
```

> [!NOTE]
> The variable names one file. If you already keep options in one, paste the
> `--color` lines into it instead. An older fzf that does not know a colour
> name refuses to start; upgrade it, or delete the line it complains about.

## What gets themed

| `--color` name | Role | Meaning |
|---|---|---|
| `fg` / `bg` / `gutter` | `ui.fg` / `ui.bg` | the list sits on *laje*, with no stripe down its side |
| `fg+` / `bg+` | `ui.fg_bright` / `ui.selection` | the current line is *vidro*, glass reflecting the street |
| `hl` / `hl+` | `ui.match` / `ui.accent` | matches in *táxi*, and in *sódio* on the line you are on |
| `prompt` / `pointer` | `ui.accent` | where you are typing and where you are pointing |
| `marker` / `spinner` | `ui.accent_alt` | picked rows, and work in progress |
| `info` / `header` / `label` | `ui.fg_dim` | counters and titles, legible and out of the way |
| `border` / `separator` / `scrollbar` | `ui.border` | *fiação*, the overhead wiring |
| `ghost` / `disabled` | `ui.fg_muted` | text that is not an answer yet |

No hex in this repo was picked by hand. Every value comes from the
[SP Night palette](https://sp-night.github.io/palette) through its role layer,
both published as data:
[`palette.json`](https://sp-night.github.io/palette.json) and
[`roles.json`](https://sp-night.github.io/roles.json). The contrast floors those
colours have to clear are [written down in the spec](https://sp-night.github.io/spec)
and enforced in CI.

## The mapping

[`fzf.conf.tmpl`](fzf.conf.tmpl) is the full record of which `--color` name means which
role — the table above in complete form. The files in
[`themes/`](themes) are what it resolves to, one per flavour.

You never need it to use the theme: the shipped files are plain text and final.
It is here so the mapping survives, and so a retuned palette can be rolled
through this port without anyone re-deciding how a match stands out from the line it is in.

## License

[MIT](LICENSE)
