# Steam Backlog

Steam Backlog recommends one game from your Steam library each day directly on your TRMNL device.

It is designed to help you work through an ever-growing Steam backlog by selecting a game according to your preferred playtime and genre filters, while keeping a recommendation history to avoid repeatedly suggesting the same games.

The plugin connects to your Steam account through Steam's own authentication system. You do not need to enter your Steam username, Steam ID, password, or API key.

> Steam Backlog is an independent community plugin and is not affiliated with or endorsed by Valve Corporation, Steam, or TRMNL.

![Steam Backlog preview](https://raw.githubusercontent.com/Annana90/AnnanaTRMNLPluginSupport/main/assets/previews/steam-backlog.png)

## What the plugin displays

Depending on the selected TRMNL layout and device, Steam Backlog may display:

- One daily Steam backlog recommendation
- Steam game artwork
- Game title
- Last played date
- Total playtime
- Connected Steam profile name
- Recommendation date

Compact layouts may display a reduced selection of this information.

## How recommendations work

Steam Backlog selects one game from your Steam library according to your configured filters.

The basic process is:

1. Your connection token identifies the Steam account connected to that TRMNL plugin instance.
2. The plugin retrieves the games available in your Steam library.
3. Games that exceed your selected maximum playtime are removed.
4. If genre filtering is enabled, games that do not match any selected genre are removed.
5. Games already recommended through that plugin connection are excluded whenever possible.
6. One eligible game is selected as the recommendation for the current day.
7. That recommendation remains stable during the day instead of changing every time TRMNL refreshes.

The recommendation history is stored separately for each plugin connection.

This means that two different Steam Backlog installations can maintain independent recommendation histories even when connected to the same Steam account.

### Daily recommendations

Steam Backlog intentionally does **not** select a new game on every TRMNL refresh.

Once a game has been selected for the current day, it normally remains the recommendation until the next day.

A different game may be selected during the same day if you change the plugin filters and the existing recommendation no longer matches them.

### Recommendation history

Previously recommended games are remembered so that the plugin can work through your backlog without immediately repeating games.

When every eligible game in the current recommendation pool has been used, the recommendation history for that connection is reset and a new cycle begins.

Games can therefore eventually be recommended again after the available backlog has been exhausted.

## Requirements

To use Steam Backlog you will need:

- A TRMNL account and compatible device
- A Steam account
- A Steam library that can be retrieved by the plugin
- A Steam Backlog connection token

You do **not** need:

- Your Steam username
- Your Steam ID
- Your Steam password
- A Steam Web API key
- Any Steam developer credentials

Authentication is handled directly through Steam.

## Installation

1. Open the [Steam Backlog plugin page on TRMNL](https://trmnl.com/recipes/steam-backlog-464913).
2. Click **Add to TRMNL**.
3. Find the **Steam Connection Token** field.
4. Click **Connect with Steam**.
5. You will be redirected to Steam.
6. Sign in through Steam and approve the authentication request.
7. Steam Backlog will generate a connection token beginning with:

```text
sbt_
```

8. Copy the complete token.
9. Return to TRMNL.
10. Paste it into the **Steam Connection Token** field.
11. Configure your Backlog Filter.
12. Choose your preferred date format.
13. Optionally configure genre filtering.
14. Save the plugin.
15. Run **Force Refresh** from TRMNL.

Your Steam password is entered only on Steam's own website and is never provided to Steam Backlog.

## Configuration fields

### Steam Connection Token

The Steam Connection Token links a Steam Backlog plugin installation to your Steam account.

It begins with:

```text
sbt_
```

To generate one:

1. Click **Connect with Steam** from the plugin configuration.
2. Authenticate directly through Steam.
3. Copy the generated token.
4. Paste the token into TRMNL.

The token should be treated as private information.

Do not post it in screenshots, GitHub issues, support requests, or public messages.

### Backlog Filter

Controls how much previous playtime a game may have and still be considered part of your backlog.

Available options are:

#### Never played

```text
0 hours
```

Only games with no recorded playtime are eligible.

#### Up to 2 hours

```text
120 minutes
```

Games with up to two hours of recorded playtime are eligible.

This also includes games that have never been played.

#### Up to 5 hours

```text
300 minutes
```

Games with up to five hours of recorded playtime are eligible.

This also includes games that have never been played.

#### Up to 10 hours

```text
600 minutes
```

Games with up to ten hours of recorded playtime are eligible.

This also includes games that have never been played.

**Default:** Never played

### Date Format

Controls how dates such as **Last played** and the recommendation date are displayed.

Available formats are:

```text
YYYY-MM-DD
```

Example:

```text
2026-09-02
```

```text
MM/DD/YYYY
```

Example:

```text
09/02/2026
```

```text
DD/MM/YYYY
```

Example:

```text
02/09/2026
```

```text
14 Mar 2026
```

Example:

```text
2 Sep 2026
```

**Default:** `14 Mar 2026`

### Genres

Genre filtering is optional.

Available genres are:

- Action
- Adventure
- Casual
- Indie
- Massively Multiplayer
- Racing
- RPG
- Simulation
- Sports
- Strategy
- Free to Play

You can select multiple genres.

When several genres are selected, a game only needs to match **one** of them.

For example, selecting:

```text
Adventure
RPG
```

allows games classified as Adventure **or** RPG.

It does not require a game to belong to both genres.

### All Genres

Selecting **All Genres** disables genre filtering.

The plugin can then recommend any game that meets the selected playtime requirement.

If **All Genres** is selected together with other genres, All Genres takes priority and genre filtering is disabled.

Depending on your browser and operating system, use **Ctrl+click** or **Cmd+click** to select multiple genres.

## Playtime

When enough screen space is available, Steam Backlog can display the total playtime reported by Steam.

Examples:

```text
0h
```

```text
37m
```

```text
2h 14m
```

The Backlog Filter uses this same Steam playtime value when deciding which games are eligible.

## Last played

Steam Backlog uses Steam's last-played information when available.

For a game that has never been played:

```text
Last played: Never
```

For a previously played game, the date is displayed using your selected Date Format.

For example:

```text
Last played: 17 Jul 2013
```

If Steam reports that a game has previous playtime but does not provide a last-played timestamp, the plugin may display:

```text
Previously played
```

## Steam profile information

The title bar identifies the Steam account currently connected to the plugin.

For example:

```text
Steam Backlog                     Annana · 2 Sep 2026
```

The profile name is retrieved from Steam using the Steam account associated with your connection token.

This is particularly useful when multiple Steam Backlog plugin instances or Steam accounts are being used.

## Genre information

Steam's owned-games data does not directly provide all of the genre information required by the plugin.

When genre filtering is enabled, Steam Backlog retrieves additional game metadata from the Steam Store.

Genre metadata is cached by the backend to reduce unnecessary requests.

As a result, the first recommendation using a new genre or previously unseen games may require more external lookups than later requests.

## Layout differences

Steam Backlog provides layouts for all four standard TRMNL view sizes.

### Full

The Full layout gives the game artwork the most visual prominence.

It displays:

- Today's backlog label
- Landscape Steam artwork
- Game title
- Last played information
- Steam profile and recommendation date in the title bar

On larger devices such as TRMNL X, additional information such as total playtime may also be displayed.

### Half Horizontal

The Half Horizontal layout places the Steam artwork on the left and the recommendation information on the right.

It is designed to keep the game artwork large while remaining readable in the shorter horizontal format.

On larger screens, additional playtime information may be shown.

### Half Vertical

The Half Vertical layout places the game artwork above the recommendation information.

It keeps the same overall hierarchy as the Full layout while adapting it to the narrower available width.

Larger devices may display additional playtime information.

### Quadrant

The Quadrant layout uses the game's **portrait library artwork** rather than the landscape header image.

This allows the game artwork to use the limited space more efficiently.

The poster is displayed alongside the game title and last-played information.

Larger devices may also display total playtime.

### TRMNL X

Steam Backlog uses responsive TRMNL layouts to take advantage of the additional space available on TRMNL X.

Depending on the view, the X version may use:

- Larger game artwork
- Larger game titles
- Additional playtime information
- Separate Playtime and Last Played values

The standard TRMNL layouts remain intentionally simpler and more compact.

## Images

Steam Backlog uses Steam-provided artwork for each recommendation.

Depending on the layout, this may include:

- Landscape Steam header artwork
- Portrait Steam library artwork

Images are processed using TRMNL's e-ink dithering system before being displayed on compatible devices.

Artwork availability ultimately depends on the assets available for that game through Steam.

## Data refreshes

Steam Backlog is configured with a maximum refresh rate of approximately **2 hours**.

This does **not** mean that a new game is selected every two hours.

The daily recommendation is persistent.

A normal refresh updates the plugin data but keeps the same game when the recommendation is still valid.

A recommendation may change when:

- A new recommendation day begins
- The Backlog Filter is changed
- The selected genres are changed
- The current recommendation no longer satisfies the configured filters
- The recommendation history reaches the end of the available backlog and begins a new cycle

Using **Force Refresh** does not intentionally reroll a valid recommendation.

## Data sources

### Steam OpenID

Steam authentication is performed using Steam OpenID.

When you choose **Connect with Steam**, authentication occurs through Steam itself.

Steam Backlog never receives your Steam password.

The authentication process is only used to determine which Steam account should be associated with the generated connection token.

### Steam Web API

Steam Backlog uses the Steam Web API to retrieve information required by the plugin, including:

- Owned games
- Game names
- Playtime
- Last-played timestamps
- Steam profile information

The Steam API key used by the plugin backend is managed by the service.

Users do not need to provide their own API key.

### Steam Store metadata

Additional Steam Store metadata is used for genre filtering.

This information allows the plugin to determine whether a game matches categories such as:

- RPG
- Strategy
- Adventure
- Indie
- Simulation

Metadata is cached temporarily to reduce unnecessary requests.

### Steam CDN

Game artwork is loaded from Steam's content delivery infrastructure.

The exact artwork available depends on each Steam game.

## Privacy and security

Steam Backlog is designed so that users do not need to provide private Steam credentials to TRMNL or directly to the plugin.

### Steam password

Your Steam password is never sent to Steam Backlog.

Authentication is performed directly by Steam through Steam OpenID.

### Connection token

After successful Steam authentication, Steam Backlog generates a connection token.

For example:

```text
sbt_...
```

The token identifies your plugin connection.

The plaintext token is shown to you so that it can be copied into TRMNL.

The backend stores a cryptographic hash of the token rather than storing the plaintext token itself.

You should still treat the connection token as private.

Do **not** include it in:

- GitHub issues
- Screenshots
- Public forum posts
- Support messages
- Documentation examples using your real token

### What the plugin accesses

Steam Backlog uses the connected Steam account to retrieve information needed to provide recommendations, including:

- Steam profile name
- Owned game library
- Game playtime
- Last-played information

It does not require access to your Steam password.

## Troubleshooting

### The plugin says my connection token is missing

Make sure the complete token has been pasted into the **Steam Connection Token** field.

A valid token begins with:

```text
sbt_
```

After entering it:

1. Save the plugin configuration.
2. Run **Force Refresh**.

Do not add spaces before or after the token.

### The plugin says my connection token is invalid

Generate a new Steam Backlog connection token:

1. Open the plugin configuration.
2. Click **Connect with Steam**.
3. Authenticate through Steam.
4. Copy the newly generated token.
5. Replace the existing token in TRMNL.
6. Save the configuration.
7. Run **Force Refresh**.

Never include the token itself when reporting the problem.

### No Steam games are found

Steam Backlog must be able to retrieve the owned-game library associated with the connected account.

Check that:

1. You connected the intended Steam account.
2. Your Steam privacy settings allow the required game information to be retrieved.
3. Your Steam account contains games.
4. You saved the new connection token correctly.
5. You ran **Force Refresh** after changing the connection.

### No game matches my filters

Your selected filters may be too restrictive.

For example, selecting:

```text
Never played
```

together with only one specific genre may result in no eligible games.

Try:

1. Changing the Backlog Filter to **Up to 2 hours**, **Up to 5 hours**, or **Up to 10 hours**.
2. Selecting additional genres.
3. Selecting **All Genres**.
4. Saving the plugin.
5. Running **Force Refresh**.

### Force Refresh keeps showing the same game

This is intentional.

Steam Backlog selects a persistent daily recommendation rather than rerolling the game every time TRMNL refreshes.

Force Refresh updates the data but normally preserves the current recommendation.

The game changes when a new daily recommendation is selected or when your current filters make the existing recommendation invalid.

### I changed the Backlog Filter but the same game remains

The current recommendation is kept if it still satisfies the new filter.

For example, a game with:

```text
0h
```

still qualifies when changing from:

```text
Never played
```

to:

```text
Up to 5 hours
```

Because the existing game remains eligible, there is no reason to replace it.

### I changed genres but the same game remains

If the existing recommendation matches at least one of the newly selected genres, it remains valid.

A new game is only selected when the current recommendation no longer satisfies the selected genre filter.

### Selecting several genres does not require all of them

Correct.

Genre filtering uses **OR** logic.

Selecting:

```text
RPG
Adventure
Indie
```

means:

```text
RPG OR Adventure OR Indie
```

A game does not need to belong to all three categories.

### I selected All Genres and another genre

**All Genres** takes priority.

Genre filtering is disabled whenever All Genres is selected.

### Last played says Never

`Never` means Steam reports zero recorded playtime for that game.

### Last played says Previously played

This means Steam reports previous playtime for the game but did not provide a usable last-played timestamp.

### The game artwork is missing or looks different

Steam Backlog uses artwork supplied through Steam.

Some games may not provide every expected image variant.

The appearance of the final image also depends on TRMNL's e-ink processing and dithering.

### My Steam profile name is missing

The profile name displayed in the title bar is retrieved separately from Steam.

If it temporarily fails to appear:

1. Run **Force Refresh**.
2. Confirm that the game recommendation itself is loading.
3. Try again later in case Steam's profile service is temporarily unavailable.

## Recommendation behaviour

### Why only one game?

Steam Backlog is intended as a simple answer to:

> What should I play from my backlog today?

Rather than displaying another large library browser, it deliberately selects one game and gives that game the screen.

### Can I manually reroll the recommendation?

The published plugin does not currently include a reroll button.

A normal TRMNL refresh intentionally keeps the existing daily recommendation.

This avoids recommendations changing every time the device refreshes.

### Can games repeat?

Eventually, yes.

Steam Backlog avoids previously recommended games while unused eligible games remain.

Once every eligible game in the current recommendation pool has been used, that connection begins a new recommendation cycle.

### What happens if I change filters?

Steam Backlog checks whether the existing recommendation still matches the new configuration.

If it does, the recommendation remains.

If it does not, another eligible game can be selected.

## Steam Families and shared libraries

Steam Backlog currently builds recommendations from the owned-game library returned for the connected Steam account.

Games available only through another person's shared Steam library or Steam Families are not guaranteed to appear as part of the recommendation pool.

## Support

Before reporting a problem:

1. Confirm that your Steam Connection Token is saved correctly.
2. Confirm that you connected the intended Steam account.
3. Check your Backlog Filter.
4. Check your selected Genres.
5. Try **All Genres** if your current genre selection returns no games.
6. Run **Force Refresh**.
7. Confirm that Steam itself is available and your game library can be accessed.

[Report a Steam Backlog issue](https://github.com/Annana90/AnnanaTRMNLPluginSupport/issues/new?template=bug_report.yml)

When reporting an issue, include:

- Your TRMNL device
- The selected layout
- The affected game, if relevant
- Your selected Backlog Filter
- Your selected genres
- Your selected Date Format
- A screenshot if possible
- Whether the issue continues after using Force Refresh

Do **not** include:

- Your Steam password
- Your Steam Connection Token
- Steam authentication information
- API keys
- TRMNL webhook URLs
- Other private credentials

## Feature requests

Suggestions for Steam Backlog are welcome.

[Request a feature](https://github.com/Annana90/AnnanaTRMNLPluginSupport/issues/new?template=feature_request.yml)

## Attribution

Steam and the Steam logo are trademarks and/or registered trademarks of Valve Corporation.

Game information, profile information, playtime data, and artwork displayed by Steam Backlog originate from Steam services.

Steam Backlog is an independent community project and is not affiliated with or endorsed by Valve Corporation, Steam, or TRMNL.