Our plugin have multiple configurations that you can use, in this page you will be found all the configurations that you can change (free and premium) and what they do.

# Free Configurations
### Language Configuration
The first free configuration that you will find is named "lang", here you can change the language of the plugin remember that the language files can be changed very easily!
_Example:_ `lang: "en-GB"`

### PvP worlds Configuration
In this configuration you will be able to add, edit and remove the world wich the plugin should control the pvp.
_Example:_ `pvp-worlds:`
  `- "PlotsWorld"`

### Block PvP Night or Day
With this configuration you will be able to change when is suppose the plugin to block the PvP, if its on day or night!
_Example:_ `block-pvp-night: false`


# Premium Configurations
_Remember that all the FREE configurations exist in the premium version of the plugin too._
### Block Commands Night/Day Configuration
Here you will be able to change the commands that you want to be blocked at day/night (depends of where you are changing).
_Example:_ `block-commands-day:`
  `- "kill"`

### Commands Night/Day Configuration
In this part of the config file you will be able to add commands that should be executed when the world goes night/day.
_Example:_ `commands-night:`
  `- "tm abc &cThe PvP is now on"`

### Block teleport in day/night
In this part of the config file you will be able to block the teleport of people in night/day
_Example:_ `allow-teleport-night: true`