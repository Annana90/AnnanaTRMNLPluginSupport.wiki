# GOG Archive Radar

GOG Archive Radar finds GOG deals that are genuinely worth your attention and displays them directly on your TRMNL device.

Instead of simply listing the biggest discounts, the plugin analyses price, discount, reviews, historical pricing, edition type and popularity to highlight different kinds of interesting deals.

It can also monitor a public GOG wishlist and surface games when they reach your chosen discount threshold.

---

## What it shows

GOG Archive Radar can display up to three automatic recommendations:

### MUST ARCHIVE

Games that are especially worth owning and keeping as part of a DRM-free collection.

The selection prioritizes strong reviews and established or relevant games, while also considering the current price, discount, edition and historical pricing.

A game does **not** need to be old to qualify. Modern games can also appear as MUST ARCHIVE recommendations.

### RIDICULOUS PRICE

Good games currently available at an unusually low final price.

This category strongly prioritizes price and discount while still requiring a reasonable quality level.

The maximum price can be configured independently.

### GREAT BUY

Strong games currently available at a particularly good discount.

GREAT BUY requires at least a **40% discount**, or your configured Minimum discount if that value is higher.

---

## Wishlist Hits

You can optionally connect a **public GOG wishlist** by entering your GOG username.

Games from your wishlist are displayed as:

`WISHLIST HIT`

when their current GOG discount reaches your configured Wishlist minimum discount.

Wishlist hits:

- use their own discount threshold
- ignore the Maximum price setting used by automatic recommendations
- can rotate between refreshes when several games qualify
- are never duplicated if the same game is already shown as an automatic recommendation

For wishlist integration to work, your GOG wishlist must be visible publicly.

---

## Price history

When enough space is available, the plugin may show additional information below the current price.

### GOG historical low

The current price matches the historical minimum recorded for GOG.

### Near GOG historical low

The current price is within approximately **10% of the historical GOG minimum**.

If neither label appears, the current deal is further away from its historical low.

---

## Settings

### Maximum price

Maximum final price for automatic MUST ARCHIVE, RIDICULOUS PRICE and GREAT BUY recommendations.

Wishlist hits ignore this limit.

**Default:** `10`

---

### Minimum discount

Minimum discount required for automatic radar recommendations.

Some categories have their own higher minimum:

- GREAT BUY: at least **40%**
- RIDICULOUS PRICE: at least **50%**

If your Minimum discount setting is higher, your configured value takes priority.

Wishlist hits use a separate threshold.

**Default:** `35%`

---

### Minimum recommendation score

Controls how selective the automatic recommendations are.

The internal score considers factors such as:

- review quality
- current discount
- final price
- proximity to the GOG historical low
- special or complete editions
- popularity and relevance

Higher values make the radar more selective and may cause some automatic categories to remain empty when no suitable deal is available.

**Default:** `70`

---

### Ridiculous Price threshold

Maximum final price a game can have to qualify for RIDICULOUS PRICE.

Games must also meet the required discount and quality criteria.

**Default:** `5`

---

### GOG username

Your GOG username, used to load your public wishlist.

Leave this field empty if you do not want wishlist integration.

---

### Wishlist minimum discount

Minimum discount required before a game from your public GOG wishlist becomes a WISHLIST HIT.

This setting is independent from the automatic radar filters.

---

## Recommendation rotation

Automatic radar recommendations are designed to remain relatively stable instead of changing every refresh.

A recommendation normally stays selected during the same day and recently shown games enter a cooldown before being selected again.

A significant improvement in the deal — such as a substantial price drop, a larger discount or reaching a new historical low — can allow a game to return sooner.

Wishlist hits behave differently and may rotate between refreshes so that, when several wishlist games qualify, different games can be shown over time.

---

## TRMNL layouts

GOG Archive Radar supports the standard TRMNL layouts as well as TRMNL X.

- **Full:** up to 8 games
- **Half Horizontal:** up to 4 games in one row
- **Half Vertical:** up to 4 games in a 2×2 grid
- **Quadrant:** MUST ARCHIVE + one WISHLIST HIT

Layouts automatically adapt their image and text sizes for TRMNL X.

---

## Data sources

Current prices and GOG deal information are combined with data provided by the [IsThereAnyDeal API](https://isthereanydeal.com/).

IsThereAnyDeal data is used for information such as:

- current discounts
- historical prices
- review scores
- game metadata and popularity signals

GOG Archive Radar is an independent community plugin and is not affiliated with GOG or IsThereAnyDeal.

---

## Support

Found a bug, a game that looks incorrectly categorized, or a wishlist title that is not being detected?

[Report an issue](https://github.com/Annana90/AnnanaTRMNLPluginSupport/issues/new?template=bug_report.yml)

When reporting a problem, please include as much information as possible, such as the affected game, your relevant plugin settings and a screenshot if applicable.

---

## Install

GOG Archive Radar is available as a public TRMNL Recipe.

[Install on TRMNL](https://trmnl.com/recipes/RECIPE_ID)