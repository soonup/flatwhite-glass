# Flatwhite Glass

Warm, frosted glass for your existing Home Assistant dashboard. The light mode uses ivory and sage, and the dark mode uses espresso and amber. Both use soft shadows and rounded, translucent cards.

Illustrative previews rendered from the theme with sample data.

![Light theme preview with sample dashboard data](docs/light.png)
![Dark theme preview with sample dashboard data](docs/dark.png)

The palette and card surfaces use Home Assistant theme variables. [card-mod](https://github.com/thomasloven/lovelace-card-mod) adds the card blur. The theme also includes styling variables for [Mushroom](https://github.com/piitaya/lovelace-mushroom) and [Bubble Card](https://github.com/Clooos/Bubble-Card) when installed.

<!-- ha-marketplace:exclude-start -->

## Install

[![Open Flatwhite Glass in the Home Assistant Marketplace](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=soonup&repository=flatwhite-glass&category=theme)

Add this repository under **Settings → Marketplace → Add from link** and select **Theme** if prompted. Download **Flatwhite Glass**, then select it under **Profile → Theme**. Use the system appearance setting to follow your device’s light or dark mode.

If the theme does not appear, ensure `configuration.yaml` includes the themes folder under `frontend`.

```yaml
frontend:
  themes: !include_dir_merge_named themes
```

For a manual installation, place the [theme YAML](themes/flatwhite_glass.yaml) in the `themes/` directory and run `frontend.reload_themes`. If you later switch to a Marketplace-managed install, keep a single copy to avoid duplicate theme names.

<!-- ha-marketplace:exclude-end -->

## Source and inspiration

- [Flatwhite Glass theme source](themes/flatwhite_glass.yaml)
- [Flatwhite by Flatwhite Flow](https://github.com/flatwhiteflow/flatwhite-ha) inspired the translucent surfaces and warm dark palette. Flatwhite Glass is an independently authored Home Assistant theme.

Released under the [MIT License](LICENSE).
