# Flynt for Yazi

Warm tones. Zero visual noise. - [Flynt](https://flynt-theme.github.io/flynt) for [Yazi](https://yazi-rs.github.io).


![Flynt dark and light](assets/screenshot.png)
## Install

### Using `ya pkg`

Install both flavors with Yazi's package manager:

```sh
ya pkg add flynt-theme/flynt-yazi:flynt-dark
ya pkg add flynt-theme/flynt-yazi:flynt-light
```

### Manual install

Copy the flavor directories into your Yazi config folder:

```sh
mkdir -p ~/.config/yazi/flavors
cp -r flynt-dark.yazi ~/.config/yazi/flavors/
cp -r flynt-light.yazi ~/.config/yazi/flavors/
```

### Configure `theme.toml`

Add a `[flavor]` section to `~/.config/yazi/theme.toml` (or `%AppData%\yazi\config\theme.toml` on Windows):

```toml
[flavor]
dark  = "flynt-dark"
light = "flynt-light"
```

Yazi switches automatically based on your terminal's light or dark background. To pin a single variant, set both keys to the same flavor name.

## Building from source

Flavors are generated from [`flavor.toml.tmpl`](flavor.toml.tmpl) using [strike](https://github.com/flynt-theme/strike).

```sh
brew tap flynt-theme/tap && brew install strike
strike build flavor.toml.tmpl --out themes
cp themes/flynt-dark.toml flynt-dark.yazi/flavor.toml
cp themes/flynt-light.toml flynt-light.yazi/flavor.toml
```

## License

MIT - [Flynt Theme](https://github.com/flynt-theme)
