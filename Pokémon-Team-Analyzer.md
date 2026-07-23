# Pokémon Team Analyzer

Pokémon Team Analyzer displays and analyses a team of up to six Pokémon directly on your TRMNL device.

Select a game generation, enter your Pokémon and optionally add their current levels and moves. The plugin uses generation-specific data to identify types, move categories, STAB, evolution conditions, shared weaknesses, defensive checks, offensive coverage, and potential matchup problems.

> Pokémon Team Analyzer is an independent community plugin and is not affiliated with Nintendo, Game Freak, The Pokémon Company, PokéAPI, or TRMNL.

![Pokémon Team Analyzer preview](https://raw.githubusercontent.com/Annana90/AnnanaTRMNLPluginSupport/main/assets/previews/pokemon-team-analyzer.png)

## What the plugin displays

Depending on the selected layout and the information entered, the plugin may display:

- Up to six Pokémon
- Current level
- Pokémon types
- Generation-appropriate sprites, when available
- Up to four moves per Pokémon
- Move type
- Physical, Special, or Status category
- STAB moves
- Moves unavailable in the selected generation
- Moves the Pokémon cannot learn in the selected generation
- Next available evolution
- Evolution conditions
- Shared team weaknesses
- Severe `×4` weaknesses
- Shared resistances and immunities
- Offensive type coverage
- Types not currently covered
- Team alerts and matchup warnings

Compact layouts display a reduced selection of this information.

## Requirements

Before installing the plugin, you will need:

- A TRMNL account and compatible device
- The English names of the Pokémon in your team
- Optionally, the current level of each Pokémon
- Up to four English move names for each Pokémon, recommended for complete move and coverage analysis

No Pokémon account, API key, game connection, or save-file access is required.

## Installation

1. Open the [Pokémon Team Analyzer plugin page on TRMNL](https://trmnl.com/recipes/380711).
2. Click **Add to TRMNL**.
3. Select the game generation whose rules should be used.
4. Enter at least one Pokémon.
5. Optionally, enter its current level.
6. Optionally, enter up to four moves.
7. Repeat this process for the remaining team slots.
8. Save the plugin.
9. Run **Force Refresh** from TRMNL.

The public installation link will be added here once the plugin is published.

## Configuration fields

### Game Generation

Select the generation whose Pokémon, types, moves, learnsets, sprites, evolution methods, and battle mechanics should be used.

Supported generations:

- Generation I
- Generation II
- Generation III
- Generation IV
- Generation V
- Generation VI
- Generation VII
- Generation VIII
- Generation IX

The selected generation applies to the entire team.

For example, selecting **Generation IV** means that:

- Only Pokémon introduced by Generation IV are accepted
- Generation IV Pokémon typings are used
- The Generation IV type chart is used
- Generation IV move availability and learnsets are checked
- Physical and Special move categories follow Generation IV rules
- Evolutions available by that generation are considered

The plugin works at generation level rather than targeting one particular game.

A move is considered learnable when PokéAPI records it for the Pokémon in at least one supported official game within the selected generation.

### Pokémon

Enter the English Pokédex name used by PokéAPI.

Examples:

```text
infernape
gyarados
mr-mime
mime-jr
type-null
```

Names containing multiple words should preferably use hyphens.

Do not enter:

- A nickname
- A translated Pokémon name
- A Pokédex number by itself
- A complete Pokédex URL
- The Pokémon's level
- Additional notes

At least one Pokémon is required. The remaining five slots are optional.

### Current Level

The current level is optional.

Enter a number from `1` to `100`.

For example:

```text
42
```

The level is used to add context to level-based evolutions.

For example, the plugin may distinguish between:

```text
Lv. 36
```

and:

```text
Level up · ready at Lv. 42
```

Leaving the level blank does not prevent the Pokémon from being analysed.

### Moves

Moves are optional, but they are strongly recommended for a complete offensive coverage analysis.

Enter up to four English move names, with one move in each field.

For example:

```text
Move 1: close-combat
Move 2: flame-wheel
Move 3: rock-smash
Move 4: scratch
```

Use hyphens for move names containing multiple words.

Examples:

```text
close-combat
flame-wheel
ice-fang
magical-leaf
```

Do not include:

- Translated move names
- Move types
- Move descriptions
- More than one move in the same field
- Multiple moves separated by commas
- Complete PokéAPI URLs

For each entered move, the plugin checks:

- Whether the move exists
- Whether it existed in the selected generation
- Whether the Pokémon could learn it in that generation
- Its type in that generation
- Whether it is Physical, Special, or Status
- Whether it receives STAB
- Whether it contributes to offensive coverage

## Example configuration

```text
Game Generation: Generation IV

Pokémon 1: infernape
Current Level: 42
Move 1: close-combat
Move 2: flame-wheel
Move 3: rock-smash
Move 4: scratch

Pokémon 2: roselia
Current Level: 31
Move 1: giga-drain
Move 2: cut
Move 3: stun-spore
Move 4: grass-whistle
```

## Understanding the Pokémon cards

### Slot number

Each Pokémon retains the position in which it was entered.

For example:

```text
#1
#2
#3
```

Empty slots are ignored.

### Level

When a level has been entered, it is displayed as:

```text
Lv. 42
```

Otherwise, the plugin may display:

```text
Level not set
```

### Types

The plugin uses the Pokémon's typing in the selected generation.

This is important for Pokémon whose typing changed between generations.

### Sprites

The plugin attempts to use a sprite associated with the selected generation.

If a generation-specific sprite is not available, a default PokéAPI sprite or artwork image may be used instead.

### Move status

Moves may be classified as:

- **STAB** — valid damaging move matching one of the Pokémon's types
- **COVER** — valid damaging move that does not receive STAB
- **STATUS** — non-damaging Status move
- **UNAVAILABLE** — the Pokémon cannot learn the move in the selected generation
- **LATER GEN** — the move did not exist in the selected generation
- **NOT FOUND** — the move name could not be found

Invalid or unavailable moves do not contribute to move coverage.

### Physical and Special categories

In Generations I–III, the Physical or Special category is determined by the move's type.

From Generation IV onward, each move uses its own Physical, Special, or Status category.

## Evolution information

When available, the plugin displays the Pokémon's next possible evolution and its requirements.

Evolution conditions may include:

- Reaching a particular level
- Using an evolution item
- Trading
- High friendship
- High affection
- Time of day
- Holding an item
- Knowing a particular move
- Knowing a move of a particular type
- Being at a particular location
- Having another Pokémon in the team
- Having a Pokémon of a particular type in the team
- Gender
- Relative Attack and Defense values
- Weather
- Number of steps
- Other special evolution conditions

When the Pokémon has no further evolution available in the selected generation, the plugin displays:

```text
Final stage
```

and:

```text
No further evolution in this generation
```

Some Pokémon have more than one possible evolution. When available, the plugin may show multiple evolution options.

## Team analysis

### Shared weaknesses

A weakness is considered shared when two or more Pokémon are weak to the same attacking type.

For example:

```text
ICE · 3 weak
```

A severe weakness may also show the number of team members with a `×4` weakness:

```text
ICE · 3 weak · 1×4
```

The plugin prioritises the most significant shared weaknesses.

### Team checks

Team checks identify attacking types against which two or more team members have a resistance or immunity.

For example:

```text
GROUND · 1 resist · 1 immune
```

These Pokémon may provide defensive alternatives when another member is threatened by that type.

A team check does not necessarily mean that every Pokémon listed is a safe switch in every battle situation.

### Move coverage

Move coverage shows how many defending types can be hit super effectively by at least one valid damaging move entered for the team.

For example:

```text
14 / 18
```

means that the entered moves can hit 14 of the 18 types super effectively.

Move coverage only includes:

- Moves that exist in the selected generation
- Moves the corresponding Pokémon can learn
- Physical or Special damaging moves

It does not include:

- Status moves
- Moves marked as unavailable
- Moves introduced in a later generation
- Moves that could not be found
- Moves that were not entered in the settings

If moves are left blank, the coverage score will naturally be low or empty.

### Missing coverage

When the team cannot hit some types super effectively, the plugin lists the missing defending types.

For example:

```text
Missing · 4
NOR · ELE · PSY · FAI
```

The total number of available types depends on the selected generation.

For example, Fairy is only included from Generation VI onward.

### Team alerts

The plugin combines defensive weaknesses and offensive coverage to produce team alerts.

Possible alert levels include:

- **HIGH**
- **WATCH**
- **LOW**
- **GOOD**

An alert may consider:

- How many team members share the weakness
- Whether any member has a `×4` weakness
- Whether the team has a resistance or immunity to that type
- Whether the entered moves provide super-effective coverage against that type

For example:

```text
HIGH — Ice pressure
3 weak · 1×4 · no resist · no move coverage
```

If no major shared weakness is found but some types are not covered offensively, the plugin may show:

```text
WATCH — Coverage gaps
```

If no major shared weakness or offensive gap is detected, it may show:

```text
GOOD — Balanced team
```

The alerts are intended as a quick team overview, not as a complete competitive-battle evaluation.

They do not account for:

- Individual stats
- Natures
- Abilities
- Held items
- EVs or IVs
- Move power or accuracy
- Speed tiers
- Weather or terrain strategies
- Opponent-specific sets
- Competitive formats or clauses

## Layout differences

### Full

The Full layout provides the most detailed team overview.

Depending on the available space, it may include:

- Pokémon sprites
- Levels and types
- Entered moves
- Move categories
- STAB indicators
- Evolution information
- Shared weaknesses
- Team checks
- Move coverage
- Team alerts

### Half Horizontal

The Half Horizontal layout provides a condensed overview suitable for a wide, shorter area.

Larger TRMNL devices may display additional details or sprites.

### Half Vertical

The Half Vertical layout is optimised for a narrower vertical area.

It focuses on the Pokémon team and the most important analysis results.

### Quadrant

The Quadrant layout provides the most compact overview.

It displays fewer details and prioritises shared weaknesses, move coverage, and team alerts.

The exact amount of visible information may vary depending on the TRMNL device and screen size.

## Updating your team

Pokémon Team Analyzer does not connect to a game or save file.

When your in-game team changes:

1. Open the plugin settings in TRMNL.
2. Update the Pokémon, levels, or moves.
3. Save the configuration.
4. Run **Force Refresh**.

## Official games and ROM hacks

Pokémon Team Analyzer uses official generation data supplied by PokéAPI.

It does not contain specific data for ROM hacks or fan games.

ROM hacks may change:

- Available Pokémon
- Pokémon types
- Moves
- Learnsets
- Evolution methods
- Type effectiveness
- The generation in which a move is available

Because of this, the analysis may not match games such as Pokémon Gaia or other modified games.

You may still use the plugin as a general guide by selecting the generation that most closely matches the ROM hack, but warnings and evolution information may differ from the game.

## Troubleshooting

### Team data unavailable

Check that:

1. At least one Pokémon has been entered.
2. The Pokémon name is written in English.
3. Multiword names use the PokéAPI format.
4. The Pokémon existed in the selected generation.
5. The field does not contain a nickname or additional information.
6. The plugin configuration has been saved.
7. You have run **Force Refresh**.
8. PokéAPI is not temporarily unavailable.

### Pokémon not found

The entered name could not be found in PokéAPI.

Use the English PokéAPI identifier.

For example:

```text
mr-mime
```

rather than:

```text
Mr. Mime
```

Special forms may require their specific PokéAPI identifier.

### Pokémon unavailable in the selected generation

The Pokémon was introduced after the selected generation.

Either:

- Select a later generation
- Remove the Pokémon
- Replace it with a Pokémon available in the selected generation

The same generation applies to every member of the team.

### Move not found

Check that:

1. The move is written in English.
2. Multiword names use hyphens.
3. The spelling is correct.
4. Each move is entered in a separate field.
5. Only one move has been entered in each field.
6. No more than four moves were entered.

### Move marked as `LATER GEN`

The move was introduced after the selected generation.

Select a later generation or replace the move with one available during the selected generation.

### Move marked as `UNAVAILABLE`

The move exists, but PokéAPI does not record the selected Pokémon as being able to learn it in any supported official game within that generation.

Possible explanations include:

- The Pokémon could not officially learn the move
- The move was only available in another generation
- The game being played uses a modified learnset
- The Pokémon form requires a different PokéAPI identifier
- PokéAPI does not contain the expected learnset record

Unavailable moves are excluded from offensive coverage.

### Evolution information is missing

Evolution information may be missing when:

- PokéAPI could not retrieve the species or evolution chain
- The Pokémon has no further evolution
- The evolution was not available in the selected generation
- The Pokémon form uses a separate identifier
- The evolution method differs in the game being played

### Evolution information does not match my game

The plugin works at generation level and uses the evolution data available from PokéAPI.

Individual games within the same generation, remakes, special forms, and ROM hacks may behave differently.

### Move coverage is very low

Check that:

- Moves have been entered
- They are damaging moves rather than Status moves
- They are written correctly
- They existed in the selected generation
- The corresponding Pokémon can learn them
- The team has moves capable of hitting different defending types super effectively

### The plugin shows warnings but still displays the team

Pokémon Team Analyzer can continue loading valid team members when some entries are incorrect.

Warnings may be generated for:

- Pokémon that could not be found
- Pokémon introduced after the selected generation
- Moves that could not be found
- Moves introduced in a later generation
- Moves unavailable to that Pokémon
- Evolution data that could not be loaded

Correct the affected fields, save the configuration, and run **Force Refresh**.

### Some information is missing in a compact layout

Half and Quadrant layouts have less space and therefore display fewer details.

Use the Full layout for the most complete analysis.

### Sprites are missing

Sprites are loaded from PokéAPI.

Some generations, forms, or newer Pokémon may not have a matching generation-specific sprite. A fallback image may be used when available.

Temporary image-loading problems may resolve during a later refresh.

### The plugin stopped working after previously working

PokéAPI may be temporarily unavailable or may have taken too long to respond.

Wait briefly and run **Force Refresh** again.

## Privacy and security

Pokémon Team Analyzer does not require:

- A Pokémon account
- A username
- A password
- An API key
- An authentication token
- Access to a game
- Access to a save file

The configured Pokémon, levels, and moves are not private credentials.

However, never publish unrelated private information in a GitHub Issue, such as:

- TRMNL webhook URLs
- Authentication tokens
- Email addresses
- Screenshots containing private account information

## Data source and attribution

Pokémon, types, moves, learnsets, sprites, species, and evolution information are provided by [PokéAPI](https://pokeapi.co/).

The availability and accuracy of this information depend on PokéAPI.

Generation-level analysis may not represent every difference between individual official games in the same generation.

## Support

Before reporting a problem:

1. Confirm that the correct generation is selected.
2. Check the English spelling of every Pokémon and move.
3. Confirm that the Pokémon and moves existed in that generation.
4. Save the plugin configuration again.
5. Run **Force Refresh**.
6. Remove all private information from screenshots.

[Report a Pokémon Team Analyzer issue](https://github.com/Annana90/AnnanaTRMNLPluginSupport/issues/new?template=bug_report.yml)

When reporting an issue, include:

- Your TRMNL device
- The selected layout
- The selected generation
- The affected Pokémon
- The entered moves
- Which information is missing or incorrect
- Whether you are using an official game or a ROM hack
- A screenshot with all private information removed
- Whether the issue continues after using Force Refresh