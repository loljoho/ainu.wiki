Welcome to the ainu wiki!

<!-- div class="toc-container" -->

## <a id="_toc"></a>Table of Contents

- <a href="#_core-section">Core Features</a>
  - <a href="#_help">Help</a>
  - <a href="#_weather">Weather</a>
  - <a href="#_likes">Likes</a>
- <a href="#_additional-section">Additional Features</a>
  - <a href="#_substitute">Substitute</a>
  - <a href="#_users">Users</a>
  - <a href="#_reminders">Reminders</a>
  - <a href="#_quotes">Quotes</a>
  - <a href="#_google">Google</a>
- <a href="#_potential-section">Potential Features</a>

<!-- /div class="toc-container" -->

<!-- div class="doc-container" -->

<!-- div class="section" -->

## <a id="_core-section"></a>Core Features

This section contains the core features to be implemented in the first release.

### <a id="_help"></a>Help

General bot help, and specific command help

**Commands**

- `help`, `h` - displays help message (optionally supplied `command`)

**Notes**

### <a id="_weather"></a>Weather

**Commands**

- `weather`, `we` - displays current weather for a `location` 
- `forecast`, `fc` - displays weather forecast for a `location` 

**Notes**

- Requires 3rd party API implementation(s)

### <a id="_likes"></a>Likes

**Commands**

- `++` - increments likes score for a `thing`
- `--` - decrements likes score for a `thing`
- `likes` - displays likes score for a `thing`

**Notes**

- Requires database implementation

<!-- /div class="section" -->

* * *

<!-- div class="section" -->

## <a id="_additional-section"></a>Additional Features

This section contains features to be implemented in future releases.

### <a id="_substitute"></a>Substitute

**Commands**

- `s/` - performs text substitution, i.e. `s/regexp/replacement`

**Notes**

### <a id="_users"></a>Users

**Commands**

- `seen` - displays last message and datetime of `user` in channel

**Notes**

- Requires database implementation

### <a id="_reminders"></a>Reminders

**Commands**

- `remind` - sets a reminder for `user` with `message` in `timeto`

**Notes**

- Requires database implementation

### <a id="_quotes"></a>Quotes

**Commands**

- `addquote` - adds new `quote`
- `quote` - retrieves `quote` via `quoteid`
- `quotes` - retrieves `quotes` via `query`
- `rmquote` - removes existing `quote` via `quoteid`

**Notes**

- Allow users to exclude themselves from being quoted
- Requires database implementation

### <a id="_google"></a>Google

**Commands**

- `google`, `g` - retrieves and links first result for `query` from Google

**Notes**

- Require 3rd party API implementations

<!-- /div class="section" -->

* * *

<!-- div class="section" -->

## <a id="_potential-section"></a>Potential Features

This section contains features that may or may not be considered for future releases.

### Modules
 - Channel Moderation - typical IRC chan ops functionalities
 - Duck Hunt - duck à la Snoonet
 - GoalQuest - RPG game system to promote goals and productivity 
 - Metadata Reader - automatically display metadata in response to URLs

### 3rd Party APIs

**Social**
 - Last.fm
 - Letterboxd
 - TV Time

**Information**
 - GasBuddy
 - IMDb
 - LMGTFY
 - Wikipedia

**Multimedia**
 - GIF Search - use GIPHY, Tenor, Gfycat, etc.
 - Music - https://github.com/anirbanmu/muc
 - YouTube

<!-- /div class="section" -->

<!-- /div class="doc-container" -->