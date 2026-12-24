# Xplora Watch

[Deutsche Anleitung](README.de.md)

Shows location, address, safe zone, battery and charging state of one Xplora watch – as instance tile for the tile visualization, optionally with status tile and location history.

### Table of contents

1. [Features](#1-features)
2. [Requirements](#2-requirements)
3. [Compatibility](#3-compatibility)
4. [Installation](#4-installation)
5. [Configuration](#5-configuration)
6. [Status variables and profiles](#6-status-variables-and-profiles)
7. [PHP command reference](#7-php-command-reference)

### 1. Features

* Reads the last location of the watch at a configurable interval
* Battery level and charging state
* Address, accuracy, location type (GPS/WIFI/…) and time of the location
* Safe zone of the Xplora app the watch is in
* Optional: distance to a home location and "At home" (home radius plus accuracy of the location, max. 200 m)
* Optional: second place (e.g. school, work, second home) with its own name, location and radius – variables
  "At `<name>`" and "Distance to `<name>`"; status tile and location history show the place as well
* School mode: times set in the Xplora app and "School mode active" (e.g. for presence detection)
* Optional: asks the watch for a new location if the last one is too old (costs some battery of the watch)
* Instance tile (HTML-SDK): the instance itself as tile – interactive map (Esri, Leaflet from cdnjs), information,
  day route with date and replay, button "Request location"
* Optional: status tile for the tile visualization (at home / on the way, distance, battery, time of the location),
  with a light map of the location as background (Esri "Light Gray Canvas" map tiles – Esri, HERE, Garmin, © OpenStreetMap contributors – loaded by the browser of the viewer)
* Optional: map as HTML box (Leaflet from cdnjs) with switch map (OpenStreetMap embed) / satellite (Esri World Imagery, no key needed) and "Center"
* Optional: location history (1–60 days) – map per day with date selection, replay, colored track, distance,
  time away from home and stays; stored in the instance, page delivered by a WebHook `/hook/XploraWatch<InstanceID>`
  protected by a random token (Leaflet from cdnjs, OpenStreetMap / Esri World Imagery)

### 2. Requirements

- Symcon 7.1 or newer
- An active "Xplora Cloud" instance

### 3. Compatibility

Watches that can be used with the Xplora parent app (tested with Xplora X6).

### 4. Installation

Best via the Xplora Configurator. Manually: "Add instance" → "Xplora Watch" and enter the watch ID.

### 5. Configuration

| Name                          | Description                                                                   |
| ----------------------------- | ----------------------------------------------------------------------------- |
| Watch ID                      | ID of the watch in the Xplora cloud (set by the configurator)                 |
| Update interval               | Seconds between two requests (minimum 60, default 300)                         |
| Request a new location after  | Minutes after which the watch is asked for a new location; 0 = never (default) |
| Use the location of Symcon    | Uses the location of the Location Control as home (default on)                |
| Own home location             | Used if the location of Symcon is not used                                     |
| Address + "Find"              | Looks up the address (OpenStreetMap Nominatim) and fills in the coordinates (7 decimals) of the location field above; then apply the changes. Also available for the second place |
| Home radius                   | Meters around the home location that count as home (default 150)             |
| Second place: name            | e.g. School, Work, Second home (empty = "Second place")                        |
| Second place: location        | Location of the second place; empty = no second place                          |
| Second place: radius          | Meters around the second place (default 150, plus accuracy, max. 200 m)        |
| Satellite picture in the status card | Satellite picture (Esri) of the current place as background of the status card, also at home (default on). Mind screenshots: it then shows your home |
| Third place: name, location, radius | Like the second place, e.g. work or school (status turquoise)            |
| View of the instance tile     | Cards (bento grid, default), map as background (only status, battery, school mode, address over the map) or compact (without map). Also switchable with the gear in the tile, together with the design like visualization / light / dark; stored in the instance (same on all devices) |
| Buttons "Restart" / "Switch off" | Power button at the top right of the instance tile: choose restart or switch off, then confirm (default off). The form always has both commands, also with confirmation |
| Read school mode times        | Reads the school mode times of the Xplora app: variables "School mode active" and "School mode times" (default on) |
| Create status tile            | HTML box "Status tile" for the tile visualization (default on)                 |
| Instance as tile              | The instance itself can be placed in the tile visualization (HTML-SDK): own tile with map over the whole area, battery ring, status, distance to home and to the second place, location time and age, location type, accuracy, safe zone, address, interactive map (map/satellite, center, track of today), "away since", route and time away today, location history (on big tiles as large panel next to the information with date and replay, otherwise as picture-in-picture; click opens it in the tile) and button "Request location" (requests a location, reads it again after 60 s) (default on) |
| Show the day route …          | Shows the day route in the instance tile (panel or picture-in-picture); off = only a button "Signal tracking" that opens the history in the whole tile (default on; needs "Record location history") |
| Show the town/village …       | Shows the town/village of the location instead of "On the way" in status and mini tile: delivered by Xplora, otherwise looked up via OpenStreetMap Nominatim (cached, new lookup only after moving more than 300 m) (default on) |
| Create mini tile              | Small HTML box "Mini tile" for a small tile: status or place (colored, up to two lines, font adapts to long names), battery as a ring with percentage, distance from home and age of the location (refreshed in the browser) (default off) |
| Map as background             | Shows a map of the location behind the status tile (default on)                |
| Design of the status tile     | Automatic (design of the tile visualization, history: device), dark or light               |
| Marker color in the overview tile | Color of this watch in the overview tile of the cloud instance (transparent = automatic) |
| Create map variable           | HTML box with a map of the last location (map / satellite, "Center")            |
| Record location history       | Stores the locations and creates the HTML box "Location history" (default off) |
| Keep history for              | Days the locations are kept (1–60, default 15)                                 |
| Update now                    | Reads the last location immediately                                           |
| Request location from watch   | Asks the watch to determine its location now                                   |

Xplora limits the number of requests. Short intervals and frequent location requests for several watches can lead to throttling (see Xplora Cloud).

**Instance tile:** drag the instance "Xplora `<name>`" itself into the tile visualization – map over the whole tile (zoom,
map/satellite, center, track of today), information, button "Request location" and, with "Record location history", the
**day route** (on big tiles a panel next to the information with date and replay, otherwise a picture-in-picture; ⤢ opens
the history in the whole tile, "← Back to live view" goes back). Updates without reloading.

On sufficiently large tiles additionally (from 1.35):

* **Day bar** in the status card: today at home (green) or on the way (orange), one run per state
* **Battery analysis** next to the battery ring: curve of the last 24 h (charging times with green background), consumption or charging in %
  per hour and remaining time or time until full – appears as soon as there are enough values
* **Week plan** in the school mode card: times Monday to Sunday, today is highlighted

![Instance tile (example data)](../docs/instanzkachel-demo.jpg)

![Status tile (pixelated)](../docs/statuskachel.png)

![History of one day (map and places pixelated)](../docs/verlauf.png)

### 6. Status variables and profiles

| Ident      | Name             | Type    | Profile        |
| ---------- | ---------------- | ------- | -------------- |
| Tile       | Status tile      | string  | ~HTMLBox       |
| MiniTile | Mini tile       | string  | ~HTMLBox       |
| Battery    | Battery          | integer | ~Battery.100   |
| Charging   | Charging         | boolean |                |
| AtHome     | At home          | boolean | ~Presence      |
| Distance   | Distance to home | float   | XPL.Kilometer  |
| AtPlace2   | At `<name>`        | boolean | ~Presence      |
| DistancePlace2 | Distance to `<name>` | float | XPL.Kilometer |
| AtPlace3   | At `<name>`        | boolean | ~Presence      |
| DistancePlace3 | Distance to `<name>` | float | XPL.Kilometer |
| InSafeZone | In safe zone     | boolean |                |
| SafeZone   | Safe zone        | string  |                |
| Address    | Address          | string  |                |
| Latitude   | Latitude         | float   | XPL.Degree     |
| Longitude  | Longitude        | float   | XPL.Degree     |
| Accuracy   | Accuracy         | integer | XPL.Meter      |
| LocateType | Location type    | string  |                |
| LocateTime | Location time    | integer | ~UnixTimestamp |
| Map        | Map              | string  | ~HTMLBox       |
| History    | Location history | string  | ~HTMLBox       |
| SchoolMode | School mode active | boolean |              |
| SchoolModeTimes | School mode times | string |             |

"At home" and "Distance to home" exist only with a home location, the two variables of the second place only with its
location (they are renamed when the name changes), "Map", "Location history" and the school mode variables only if enabled.

School mode (from 1.35): the school mode times set in the Xplora app are read with the regular update, at most hourly.
"School mode times" shows them readable (e.g. "Mon–Thu 07:30–13:00, Fri 07:30–11:15"), "School mode active" switches
exactly at start and end (own timer). Many watches are not connected to the WLAN during that time.

With the location history enabled the module registers the WebHook `/hook/XploraWatch<InstanceID>` at the WebHook Control
(removed again when the instance is deleted). The page only answers with the random token contained in the HTML box.

Profiles created by the module: `XPL.Kilometer`, `XPL.Degree`, `XPL.Meter`.

### 7. PHP command reference

`bool XPLW_Update(int $InstanceID);`
Reads the last location and updates the variables.

`bool XPLW_RequestLocation(int $InstanceID);`
Asks the watch to determine its location. The new location is available with one of the next updates.

Example: `XPLW_RequestLocation(12345);`

`int XPLW_ImportHistory(int $InstanceID, string $Points);`
Imports location history points, e.g. from an earlier script. `$Points` is a JSON list of `[timestamp, latitude, longitude, accuracy, type]` (accuracy and type optional). Points are merged with the stored history, duplicates (same timestamp) are kept once, points older than the configured history days are dropped. Returns the number of stored points, -1 for invalid JSON.

Example: `XPLW_ImportHistory(12345, '[[1763370000, 48.1, 13.5, 20, "GPS"]]');`

`string XPLW_GetAnnouncement(int $InstanceID, string $Context);` (from 1.31)
Announcement interface v1 for announcement modules (e.g. "Info Announcements"). Returns JSON
`{"version":1,"source":"Emil","items":[{"topic":"location","text":"Emil is at home.","severity":0,"reason":""}]}`:
location (info; with its age if older than 1 h) and battery below 20 % while not charging (1 = notice, below 10 % 2 = alert).
`$Context` (morning, noon, evening, now) is not evaluated. Whether the location is announced is decided by the announcement module.

`bool XPLW_IsSchoolMode(int $InstanceID, int $Timestamp);` (from 1.35)
Returns whether the school mode of the watch is active at the given time (0 = now), e.g. to not count a missing WLAN
connection of the watch as "away" in a presence logic.

`string XPLW_GetSchoolModeTimes(int $InstanceID);` (from 1.35)
School mode times as JSON, e.g. `[{"start":"07:30","end":"13:00","days":[1,2,3,4],"enabled":true}]` (1 = Monday … 7 = Sunday).

`bool XPLW_Reboot(int $InstanceID);` / `bool XPLW_Shutdown(int $InstanceID);` (from 1.35)
Restarts or switches off the watch (without confirmation – the confirmation is part of the tile and the form only).
`true` if the watch accepted the command. Switching on is only possible at the watch itself.

`bool XPLW_UpdateSchoolMode(int $InstanceID);` (from 1.35)
Sets "School mode active" again from the stored times (runs automatically at every start/end).
