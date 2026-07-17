# ITranvias - Bus A Coruña

ITranvias - Bus A Coruña displays estimated real-time bus arrivals for selected stops in A Coruña directly on your TRMNL device.

The plugin retrieves public transport information from iTranvías. No account, API key, or additional service is required.

> ITranvias - Bus A Coruña is an independent community plugin and is not affiliated with Compañía de Tranvías de La Coruña, iTranvías, or TRMNL.

[![ITranvias - Bus A Coruña preview](https://raw.githubusercontent.com/Annana90/AnnanaTRMNLPluginSupport/main/assets/previews/itranvias-bus-coruna.png)](https://trmnl.com/recipes/312018)

## What the plugin displays

Depending on the selected TRMNL layout and the information currently available, the plugin may display:

- Stop number
- Stop name
- Bus line
- Bus vehicle number
- Estimated arrival time in minutes
- An **En parada** indicator when the bus is currently at the stop
- The time when the information was last retrieved

Arrivals are ordered from the nearest bus to the latest one.

The plugin can retrieve up to 10 upcoming arrivals for each configured stop, although compact layouts may display fewer entries because of the available screen space.

## Requirements

Before installing the plugin, you will need:

- A TRMNL account and compatible device
- The numeric ID of each bus stop you want to follow
- Optionally, the bus lines you want to display

No iTranvías account or API key is required.

## Installation

1. Open the [ITranvias - Bus A Coruña plugin page](https://trmnl.com/recipes/312018).
2. Click **Add to TRMNL**.
3. Enter one, two, or three bus stop IDs.
4. Optionally, enter the bus lines you want to display.
5. Save the plugin.
6. Run **Force Refresh** from TRMNL.

## Configuration fields

### Paradas

Enter the numeric IDs of the bus stops you want to display.

You can configure a maximum of three stops. Separate multiple IDs with commas.

For example:

```text
242,231
```

You may also include spaces after the commas:

```text
242, 231
```

Do not enter:

- Stop names
- Street names
- Complete URLs
- More than three stop IDs
- Bus line numbers in this field

### Finding a stop ID

The stop ID is the numeric code assigned to each bus stop.

You can find it:

- On the physical information displayed at the bus stop
- By searching for the stop in [iTranvías](https://itranvias.com/)
- In the **Código** or stop information section of iTranvías

Enter only the number.

For example:

```text
242
```

### Filtrar líneas (opcional)

Use this field to display only selected bus lines.

To show every available line serving the configured stops, enter:

```text
all
```

You can also leave the default value as `all`.

To display specific lines, separate them with commas.

For example:

```text
6,6A
```

Enter the commercial line name exactly as it appears in iTranvías.

Do not include:

- The word `Línea`
- Stop IDs
- Complete route names
- Complete URLs

The same filter is applied to all configured stops.

## Example configurations

### One stop and all lines

```text
Paradas: 242
Filtrar líneas: all
```

### Two stops and all lines

```text
Paradas: 242,231
Filtrar líneas: all
```

### Three stops with selected lines

```text
Paradas: 242,231,174
Filtrar líneas: 6,6A
```

Only arrivals belonging to lines `6` and `6A` will be displayed at those stops.

## Layout differences

### Full

The Full layout provides the most complete overview and can display multiple stops with a larger number of upcoming arrivals.

### Half Horizontal

The Half Horizontal layout displays a condensed version of the configured stops and arrivals.

### Half Vertical

The Half Vertical layout is optimized for a narrower vertical space and may show fewer arrivals per stop.

### Quadrant

The Quadrant layout provides a compact summary intended for smaller playlist areas.

Because space is limited, it may display fewer stops or arrivals at the same time.

The configured stops and line filters remain the same regardless of the selected layout.

## Arrival information

The plugin may display the following information for each bus:

### Line

The public bus line reported by iTranVías.

Examples:

```text
6
6A
24
```

### Bus number

The individual vehicle number reported by iTranvías.

This can help distinguish between two buses operating on the same line.

### Estimated arrival

The estimated number of minutes before the bus reaches the stop.

For example:

```text
5 min
```

When the reported waiting time is zero, the plugin displays:

```text
En parada
```

Arrival times are estimates and may change because of traffic, route conditions, service adjustments, or changes in the data supplied by iTranvías.

## Data updates

ITranvias - Bus A Coruña requests the latest available information from iTranvías whenever TRMNL refreshes the plugin.

The update process is:

1. TRMNL runs the plugin.
2. The plugin requests information for each configured stop.
3. The optional line filter is applied.
4. Arrivals are ordered by estimated waiting time.
5. TRMNL displays the resulting information.

The update time shown on the dashboard indicates when the plugin last retrieved the information.

A **Force Refresh** requests the data again, but the result still depends on the information currently available from iTranvías.

## Troubleshooting

### No data could be retrieved

Check the following:

1. Confirm that every stop ID contains only numbers.
2. Confirm that the stop IDs are separated by commas.
3. Make sure no more than three stops are configured.
4. Remove any stop names or complete URLs.
5. Save the plugin configuration again.
6. Run **Force Refresh**.
7. Check whether iTranvías is temporarily unavailable.

### The stop does not appear

Confirm that:

1. The stop ID is correct.
2. The stop ID still exists in iTranvías.
3. You did not enter a bus line number instead of a stop ID.
4. The field does not contain unsupported characters.

Try searching for the stop directly on iTranvías and copy its numeric code again.

### The wrong stop name appears

The stop name is retrieved from the iTranvías stop catalogue.

Check that the numeric ID is correct. If the ID is correct but the name is still wrong, iTranvías may be returning outdated or incorrect catalogue information.

### No buses are displayed for a valid stop

This may happen when:

- There is currently no service at the stop
- No upcoming buses are being reported
- The selected lines do not serve that stop
- The line filter removes all available arrivals
- iTranvías is temporarily missing information

Try changing **Filtrar líneas** to:

```text
all
```

Then save the configuration and run **Force Refresh** again.

### A line is missing

Check that:

1. The line is currently serving the selected stop.
2. The line name is entered exactly as shown in iTranvías.
3. Multiple lines are separated by commas.
4. The line is currently operating.
5. The latest service information is available from iTranvías.

To temporarily disable filtering, enter:

```text
all
```

### The arrival time looks outdated

First, check the update time displayed by the plugin.

Then:

1. Run **Force Refresh** from TRMNL.
2. Compare the result with iTranvías.
3. Wait briefly and refresh again.

Arrival estimates can change quickly and may differ slightly between refreshes.

### The plugin displays `Sin servicio en este momento`

This means that the stop was retrieved successfully, but no matching arrivals are currently available.

Possible reasons include:

- The service has ended for the day
- No bus is currently approaching
- The selected line filter excludes all arrivals
- Temporary service changes are in effect

### The plugin displays a connection error

The plugin could not retrieve information from iTranvías for that stop.

This may be a temporary external service problem. Wait briefly and run **Force Refresh** again.

### One stop works but another does not

Each stop is requested separately, so one stop may continue working even when another stop ID is invalid or temporarily unavailable.

Check the affected stop ID directly in iTranvías.

### Fewer arrivals are visible than expected

Compact TRMNL layouts have less available space and may display fewer arrivals than the Full layout.

Try using the Full layout to see a larger selection.

## Privacy and security

ITranvias - Bus A Coruña does not require:

- A username
- A password
- An API key
- An authentication token
- Location permission

Bus stop IDs and public bus line numbers are not private credentials.

However, never publish unrelated private information in a GitHub Issue, such as:

- TRMNL webhook URLs
- Authentication tokens
- Email addresses
- Screenshots containing private account information

## Data source and attribution

Stop names, bus lines, vehicle numbers, and estimated arrival times are provided by [iTranvías](https://itranvias.com/).

The availability, accuracy, and update frequency of the displayed information depend on the iTranvías service.

## Support

Before reporting a problem:

1. Confirm that the stop IDs are correct.
2. Temporarily set the line filter to `all`.
3. Check whether the stop works directly in iTranvías.
4. Save the TRMNL plugin configuration again.
5. Run **Force Refresh**.
6. Remove all private information from screenshots.

[Report an ITranvias - Bus A Coruña issue](https://github.com/Annana90/AnnanaTRMNLPluginSupport/issues/new?template=bug_report.yml)

When reporting an issue, include:

- Your TRMNL device
- The selected layout
- The affected stop ID
- The configured line filter
- Which information is missing or incorrect
- Whether the stop works correctly in iTranvías
- A screenshot with all private information removed
- Whether the problem continues after using Force Refresh