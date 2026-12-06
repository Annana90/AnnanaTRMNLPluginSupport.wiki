# GOG Archive Radar

GOG Archive Radar displays selected GOG deals directly on your TRMNL device.

It analyses current prices, discounts, review quality, historical pricing, edition type, and popularity to highlight games worth buying or keeping as part of a DRM-free collection. It can also monitor a public GOG wishlist, display games when they reach your chosen discount threshold, and optionally exclude games you already own on GOG from automatic recommendations.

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
- A publicly visible GOG Games list if you want to exclude games you already own from automatic recommendations

You do **not** need:

- A GOG password
- A GOG API key
- An IsThereAnyDeal API key

The GOG username field is optional. The automatic radar works without wishlist integration.

## Installation

1. Open the [GOG Archive Radar plugin page on TRMNL](https://trmnl.com/recipes/gog-archive-radar-461854).
2. Click **Add to TRMNL**.
3. Select your country and time zone.
4. Configure the automatic radar filters.
5. Optionally, enter your GOG username.
6. If using wishlist integration, make sure your GOG wishlist is public.
7. If using **Hide owned games**, make sure your Games list is visible on your GOG profile.
8. Configure the Wishlist minimum discount.
9. Save the plugin.
10. Run **Force Refresh** from TRMNL.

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
```

allows automatic recommendations costing up to 10 in your selected regional currency.

**Default:** `10`

### Minimum discount

Sets the minimum discount required for automatic recommendations.

Some categories have their own higher minimum requirements:

- GREAT BUY requires at least **40%**
- RIDICULOUS PRICE requires at least **50%**

If your configured Minimum discount is higher than one of these values, your setting takes priority.

For example:

```text
50
```

would require at least a 50% discount for all automatic categories.

Wishlist hits use a separate threshold.

**Default:** `35`

### Minimum recommendation score

Controls how selective the automatic recommendation system is.

The internal recommendation score considers factors including:

- Review quality
- Current discount
- Final price
- Proximity to the GOG historical low
- Complete or special editions
- Game popularity and relevance

Higher values make the radar more selective.

If the value is set too high, one or more automatic categories may remain empty when no suitable deal is available.

**Default:** `70`

### Ridiculous Price threshold

Sets the maximum final price a game can have to qualify for RIDICULOUS PRICE.

Games must also meet the required discount and quality criteria.

For example:

```text
5
```

means RIDICULOUS PRICE will only consider games costing 5 or less.

**Default:** `5`

### GOG Username

Enter your GOG username to enable account-related features.

The username can be used for:

- Public wishlist integration
- Excluding games you already own from automatic recommendations

For example:

```text
annana
```

Do not enter:

- Your email address
- Your GOG profile URL
- Your password
- An `@` symbol

Your wishlist must be publicly visible to use WISHLIST HIT.

Your Games list must be visible to use Hide owned games.

Leave this field blank if you do not want either integration.

### Hide owned games

When enabled, games you already own on GOG are excluded from automatic recommendations.

This applies to:

- MUST ARCHIVE
- RIDICULOUS PRICE
- GREAT BUY

It does not affect WISHLIST HIT results.

The plugin uses the Games list associated with your public GOG profile. Your Games list must therefore be visible for this feature to work.

If the Games list cannot be accessed, GOG Archive Radar continues working normally without applying the owned-games filter.

**Default:** enabled

### Wishlist minimum discount

Sets the minimum discount required before a game from your public GOG wishlist becomes a WISHLIST HIT.

For example:

```text
70
```

means wishlist games will only appear when they are discounted by at least 70%.

This setting is independent from:

- Maximum price
- Minimum discount
- Minimum recommendation score
- Ridiculous Price threshold

**Default:** `70`

## Price history

When enough screen space is available, the plugin may display information about the current price compared with previous GOG prices.

### GOG historical low

```text
GOG historical low
```

means the current GOG price matches the historical minimum recorded for that game.

### Near GOG historical low

```text
Near GOG historical low
```

means the current price is within approximately **10% of the historical GOG minimum**.

If neither label is displayed, the current price is further away from its historical minimum.

Price history labels may be hidden in compact layouts.

## GOG wishlist setup

Wishlist integration uses your public GOG wishlist.

To enable it:

1. Sign in to GOG.
2. Open your profile.
3. Open your wishlist.
4. Change the wishlist visibility to public.
5. Enter your GOG username in the TRMNL plugin settings.
6. Configure your Wishlist minimum discount.
7. Save the plugin.
8. Run **Force Refresh**.

The plugin only needs your public username.

It does not require your GOG password or account credentials.

## Owned games filtering

GOG Archive Radar can use your visible GOG Games list to avoid recommending games you already own.

To enable it:

1. Sign in to GOG.
2. Open your profile.
3. Make sure your Games list is visible.
4. Enter your GOG username in the TRMNL plugin settings.
5. Enable **Hide owned games**.
6. Save the plugin.
7. Run **Force Refresh**.

When enabled, owned games are removed from the automatic recommendation pool before MUST ARCHIVE, RIDICULOUS PRICE, and GREAT BUY are selected.

Wishlist hits are not affected.

If the Games list cannot be retrieved, the radar continues working without the owned-games filter instead of failing completely.

The owned-games list is cached temporarily, so newly purchased games may take some time to disappear from automatic recommendations.

## Data sources

### GOG

GOG provides the public profile information used for account-related features.

Depending on your configuration, the plugin may use:

- Your public wishlist for WISHLIST HIT integration
- Your visible Games list to exclude games you already own from automatic recommendations

The plugin only needs your public GOG username and does not require your password or account credentials.

### IsThereAnyDeal

The IsThereAnyDeal API provides deal and game information used by the recommendation system, including data such as:

- Current GOG prices
- Current discounts
- Historical pricing
- Review information
- Game metadata
- Popularity and ranking signals

The plugin combines these signals to select automatic recommendations.

## Layout differences

### Full

The Full layout provides the most complete GOG Archive Radar view.

It may display up to **8 games**.

Automatic recommendations are displayed first, followed by qualifying wishlist hits.

When fewer games are displayed, additional price history information may also be shown.

### Half Horizontal

The Half Horizontal layout displays up to **4 games** in a single row.

It uses the same card design as the Full layout in a more compact format.

### Half Vertical

The Half Vertical layout displays up to **4 games** in a **2×2 grid**.

It keeps the same portrait artwork and card structure used by the Full layout.

### Quadrant

The Quadrant layout focuses on two priority results:

- MUST ARCHIVE
- WISHLIST HIT

If no qualifying result exists for one of these categories, fewer cards may be displayed.

The exact image and text sizes automatically adapt to the TRMNL device and screen size, including TRMNL X.

## Data refreshes

The displayed information depends on both the external data sources and the TRMNL refresh cycle.

The backend caches some information to reduce unnecessary requests to external services.

Deal information may therefore take a short time to reflect changes on GOG.

Wishlist information may also remain cached briefly before newly added games or visibility changes appear.

The owned-games list is cached separately, so newly purchased games may also take some time to be removed from automatic recommendations.

A **Force Refresh** in TRMNL requests the latest available plugin data, but it may not bypass data that is still temporarily cached by the backend or external services.

Automatic recommendations are also intentionally persistent and are not expected to change on every refresh.

Wishlist hits may change more frequently because qualifying wishlist games can rotate between refreshes.

## Troubleshooting

### No automatic recommendations are displayed

Check the following:

1. Increase the Maximum price.
2. Lower the Minimum discount.
3. Lower the Minimum recommendation score.
4. Increase the Ridiculous Price threshold if RIDICULOUS PRICE is missing.
5. Save the plugin configuration again.
6. Run **Force Refresh**.

A category may remain empty when no current GOG deal meets all of its requirements.

The plugin does not artificially fill missing categories with weaker recommendations.

### My GOG wishlist is not working

Check that:

1. Your GOG username is entered correctly.
2. You entered only the username and not the complete profile URL.
3. Your GOG wishlist is publicly visible.
4. The wishlist contains games.
5. At least one game meets your Wishlist minimum discount.
6. You saved the TRMNL configuration after changing the username.
7. You ran **Force Refresh**.

Wishlist changes may take a short time to appear because the backend temporarily caches public wishlist information.

### My wishlist works but some games are not displayed

The Full layout displays a maximum of 8 cards.

Automatic radar recommendations use some of those slots before wishlist hits are added.

If more wishlist games qualify than can currently be displayed, the plugin selects a subset of them.

Different wishlist games may appear after later refreshes.

### A wishlist game appears as MUST ARCHIVE instead

This is expected.

If a game qualifies for both an automatic category and WISHLIST HIT, the plugin displays it only once.

The automatic recommendation takes priority and may include a wishlist indicator.

### Games I already own still appear in automatic recommendations

Check that:

1. Hide owned games is enabled.
2. Your GOG username is entered correctly.
3. Your Games list is visible on your GOG profile.
4. You saved the plugin configuration.
5. You ran **Force Refresh**.

The owned-games list is cached temporarily, so newly purchased games may take some time to be excluded.

If the Games list cannot be accessed, the radar continues working without the owned-games filter rather than failing completely.

### The same automatic recommendations keep appearing

This is intentional.

MUST ARCHIVE, RIDICULOUS PRICE, and GREAT BUY use persistent selections to avoid completely changing the radar on every TRMNL refresh.

Recently displayed automatic recommendations also enter a cooldown period.

They may change when:

- A new day begins
- A different eligible game is selected
- A deal improves significantly
- A previously displayed game leaves the cooldown period
- Current deals change
- A previously selected game is removed because you now own it

Wishlist hits are allowed to rotate more frequently.

### A game does not show GOG historical low

The historical low label is only displayed when the current price matches the historical GOG minimum.

If the price is close but not identical, the plugin may display:

```text
Near GOG historical low
```

If neither label appears, the current price is further away from the recorded minimum.

Compact layouts may hide historical price information even when the game qualifies.

### A wishlist item is marked as DLC

Wishlist results can contain both full games and downloadable content.

When IsThereAnyDeal identifies an item as downloadable content, GOG Archive Radar prefixes its title with:

```text
DLC ·
```

For example:

```text
DLC · Frostpunk: The Last Autumn
```

This makes it easier to distinguish expansions and other downloadable content from the base game.

Automatic MUST ARCHIVE, RIDICULOUS PRICE, and GREAT BUY recommendations only consider full games.

### A game appears in the wrong category

The automatic categories are determined using several independent signals rather than only the discount percentage.

If a result looks incorrect, please report it and include:

- The game title
- The displayed category
- The current price
- The current discount
- Your radar filter settings
- A screenshot if possible

This helps determine whether the result is caused by current external data or the recommendation logic.

## Privacy and security

GOG Archive Radar does not require private GOG credentials.

Do not enter or publish:

- Your GOG password
- Authentication cookies
- API keys
- TRMNL webhook URLs
- Private account information

Wishlist integration only uses information exposed through your public GOG wishlist.

Owned-game filtering only reads information exposed through your visible GOG Games list.

No GOG password, authentication cookie, OAuth token, or private account token is required.

Because these features use publicly visible profile information, anyone with access to your public GOG profile may also be able to view the information you have chosen to expose there.

## Data sources and attribution

Public wishlist and visible Games information is retrieved from [GOG](https://www.gog.com/).

Deal, pricing, historical price, review, and related game data is powered by the [IsThereAnyDeal API](https://isthereanydeal.com/).

The availability and accuracy of displayed information depend on these external services.

GOG Archive Radar is an independent community project and is not affiliated with GOG, IsThereAnyDeal, or TRMNL.

## Support

Before reporting a problem:

1. Confirm that your plugin configuration is saved correctly.
2. If using wishlist integration, confirm that your GOG wishlist is public.
3. If using Hide owned games, confirm that your Games list is visible.
4. Check whether the affected game currently has the expected deal on GOG.
5. Run **Force Refresh**.
6. Wait briefly and try again if you recently changed your wishlist, Games visibility, or purchased a new game.

[Report a GOG Archive Radar issue](https://github.com/Annana90/AnnanaTRMNLPluginSupport/issues/new?template=bug_report.yml)

When reporting an issue, include:

- Your TRMNL device
- The selected layout
- The affected game or category
- Your Maximum price setting
- Your Minimum discount setting
- Your Minimum recommendation score
- Your Ridiculous Price threshold when relevant
- Whether Hide owned games is enabled when relevant
- Your Wishlist minimum discount when relevant
- A screenshot if possible
- Whether the issue continues after using Force Refresh

Do not include passwords, authentication tokens, API keys, or other private credentials.