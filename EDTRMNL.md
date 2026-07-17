# EDTRMNL Dashboard

EDTRMNL Dashboard displays information about your Elite Dangerous commander directly on your TRMNL device.

It combines commander data from Inara and EDSM to show your current location, active ship, ranks, credits, Powerplay allegiance, and distances to important galactic landmarks.

> EDTRMNL Dashboard is an independent community plugin and is not affiliated with Frontier Developments, Elite Dangerous, Inara, EDSM, or TRMNL.

![EDTRMNL Dashboard preview](https://raw.githubusercontent.com/Annana90/AnnanaTRMNLPluginSupport/main/assets/previews/edtrmnl-dashboard.png)

## What the plugin displays

Depending on the selected TRMNL layout, the plugin may display:

- Commander name
- Current star system
- Galactic coordinates
- Current or last reported station
- Active ship
- Custom ship name and identifier, when available
- Credit balance
- Distance to Sol
- Distance to Colonia
- Distance to Sagittarius A*
- Distance to a custom reference system
- Combat rank and progression
- Exploration rank and progression
- Trade rank and progression
- Mercenary rank and progression
- Exobiologist rank and progression
- CQC rank and progression
- Federation navy rank
- Empire navy rank
- Powerplay allegiance

Compact layouts may display a reduced selection of this information.

## How the data is updated

EDTRMNL Dashboard does not connect directly to Elite Dangerous.

Your journal data follows this process:

1. Elite Dangerous writes information to your local journal files.
2. EDMC or EDDiscovery reads those journal files.
3. EDMC or EDDiscovery synchronizes the information with EDSM and Inara.
4. EDTRMNL Dashboard retrieves the latest available information from EDSM and Inara.
5. TRMNL displays the resulting snapshot during its next refresh.

Because of this process, EDTRMNL Dashboard is not a live telemetry display. Changes may take some time to appear.

## Requirements

Before configuring the plugin, you will need:

- An Elite Dangerous commander
- A TRMNL account and compatible device
- An EDSM account
- An EDSM API key
- An Inara account
- An Inara API key
- EDMC or EDDiscovery installed and configured
- Journal synchronization enabled while you play

## Installation

1. Open the EDTRMNL Dashboard plugin page on TRMNL.
2. Click **Add to TRMNL**.
3. Enter your exact commander name.
4. Enter your Inara API key.
5. Enter your EDSM API key.
6. Optionally, enter a custom reference system.
7. Save the plugin.
8. Run **Force Refresh** from TRMNL.

The public installation link will be added here once the plugin is published.

## Configuration fields

### Commander Name

Enter your in-game commander name exactly as it appears in Elite Dangerous.

The field is case-sensitive. Do not include:

- `CMDR`
- A profile URL
- Additional spaces before or after the name

For example:

```text
Annana