# GOG Archive Radar

GOG Archive Radar displays selected GOG deals directly on your TRMNL device.

It analyses current prices, discounts, review quality, historical pricing, edition type, and popularity to highlight games worth buying or keeping as part of a DRM-free collection. It can also monitor a public GOG wishlist and display games when they reach your chosen discount threshold.

> GOG Archive Radar is an independent community plugin and is not affiliated with GOG, IsThereAnyDeal, or TRMNL.

![GOG Archive Radar preview](https://raw.githubusercontent.com/Annana90/AnnanaTRMNLPluginSupport/main/assets/previews/gog-archive-radar.png)

## What the plugin displays

Depending on the selected TRMNL layout and the deals currently available, the plugin may display:

- MUST ARCHIVE recommendations
- RIDICULOUS PRICE recommendations
- GREAT BUY recommendations
- WISHLIST HIT deals from your public GOG wishlist
- Current GOG price
- Current discount percentage
- GOG historical low status
- Near GOG historical low status

Compact layouts may display a reduced selection of this information.

### MUST ARCHIVE

MUST ARCHIVE highlights games that are especially worth owning as part of a DRM-free collection.

The selection considers:

- Review quality
- Current price
- Current discount
- GOG historical pricing
- Complete, GOTY, Ultimate, Definitive, and similar editions
- Popularity and relevance

Games do not need to be old to qualify. Recent games can also be selected when they meet the required quality and relevance criteria.

### RIDICULOUS PRICE

RIDICULOUS PRICE highlights good games currently available at an unusually low final price.

This category gives additional importance to:

- Very low final prices
- Large discounts
- Overall game quality
- Historical pricing

The maximum qualifying price can be configured separately.

### GREAT BUY

GREAT BUY highlights strong games currently available at a particularly good price.

A GREAT BUY must meet the required quality and recommendation score and have at least a **40% discount**, or your configured Minimum discount if that value is higher.

### WISHLIST HIT

WISHLIST HIT displays games from your public GOG wishlist when their current discount reaches your configured Wishlist minimum discount.

Wishlist hits use their own discount threshold and are not restricted by the Maximum price setting used by the automatic recommendations.

If several wishlist games qualify at the same time, different games may be displayed between refreshes.

If a game is already displayed as MUST ARCHIVE, RIDICULOUS PRICE, or GREAT BUY, it is not duplicated as a separate wishlist card.

## How the data is updated

GOG Archive Radar does not require you to provide an IsThereAnyDeal API key.

Deal information follows this process:

1. The plugin backend retrieves current GOG deal information through the IsThereAnyDeal API.
2. Game metadata, reviews, historical pricing, and popularity signals are analysed.
3. Automatic recommendations are selected according to your configured filters.
4. If a GOG username is configured, the plugin retrieves the user's public GOG wishlist.
5. Wishlist games that meet the configured discount threshold are added as WISHLIST HIT candidates.
6. TRMNL displays the resulting snapshot during its next refresh.

Automatic recommendations are intentionally more stable than wishlist results.

A selected MUST ARCHIVE, RIDICULOUS PRICE, or GREAT BUY normally remains stable during the same day. Recently displayed automatic recommendations also enter a cooldown before being selected again.

A significant improvement in the deal, such as a substantial price drop, larger discount, or reaching a new historical low, may allow a game to return sooner.

Wishlist hits may rotate between refreshes when several games qualify.

## Requirements

To use the plugin you will need:

- A TRMNL account and compatible device
- A configured country and time zone
- A public GOG wishlist if you want to use wishlist integration

You do **not** need:

- A GOG password
- A GOG API key
- An IsThereAnyDeal API key

The GOG username field is optional. The automatic radar works without wishlist integration.

## Installation

1. Open the [GOG Archive Radar plugin page on TRMNL](https://trmnl.com/recipes/RECIPE_ID).
2. Click **Add to TRMNL**.
3. Select your country and time zone.
4. Configure the automatic radar filters.
5. Optionally, enter your GOG username.
6. If using wishlist integration, make sure your GOG wishlist is public.
7. Configure the Wishlist minimum discount.
8. Save the plugin.
9. Run **Force Refresh** from TRMNL.

## Configuration fields

### Maximum price

Sets the maximum final price for automatic recommendations.

This applies to:

- MUST ARCHIVE
- RIDICULOUS PRICE
- GREAT BUY

Wishlist hits ignore this limit.

For example:

```text
10