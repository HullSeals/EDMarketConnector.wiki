Plugins allow you to customise and extend the behavior of EDMC.

Installing a Plugin
---

To install a downloaded plugin:

* Navigate to the Plugins tab on 'File' > 'Settings', then press the “Open” button. This shows the `plugins` folder where this app looks for plugins.
* Open the `.zip` archive that you downloaded and move the folder contained inside into the `plugins` folder.

You will need to re-start EDMC for it to notice the new plugin.

Reporting problems with Plugins
---
In the first instance all issues with EDMC plugins (other than the core
plugins 'EDDN', 'EDSM' and 'Inara') should be reported to the author of
that plugin, **not as an issue on the main EDMC project**.


Available plugins - Confirmed working under Python 3.7+
--------
**NB: This list is only 'Confirmed' from when EDMarketConnector 4.0.0 moved
  to python3, rather than python2.7.  Do not take it as a list of plugins that
  'definitely still work' on the latest version of EDMarketConnector.**  Report
  any issues with them *to the developer of the plugin in question*.
* [ATEL-EDMC](https://github.com/Intergalactic-Astronomical-Union/ATEL-EDMC/releases) - A simple EDMC plugin to automatically collect discovery data for publication by the Intergalactic Astronomical Union and EDAstro.com
* [BGS Tally (aussig)](https://github.com/aussig/BGS-Tally) - An updated version of tezw21's plugin for helping track your BGS activity.
* [EDMC-Cannon](https://github.com/canonn-science/EDMC-Canonn/wiki) - keeps you up to date with Canonn News, directs you to things of interest in the game and captures data that will enable us to catalogue the mysteries of the Galaxy.
* [edmc-chatviewer](https://github.com/WaferMouse/edmc-chatviewer/wiki) - A plugin for viewing the in-game chat.  **NB: The developer prefers you use [L3-37 for EDMC](https://github.com/WaferMouse/L3-37) instead.**
* [EDMC Cargo Manifest](https://github.com/RemainNA/cargo-manifest) - displays current cargo carried by type and quantity along with total cargo capacity.
* [EDMC CLog](https://github.com/seldonlabs/edmc_clog) - Show if a commander was reported as a combat logger.  *NB: Latest code works **only with EDMC versions greater than 3.46**, i.e. only Python 3.7 supported.* You could check out the [prior commit](https://github.com/seldonlabs/edmc_clog/commits/v0.2.0) if you want to try it under EDMC 3.46.
* [EDMC Discord Presence](https://github.com/SayakMukhopadhyay/EDMC-Discord-Presence) - Show your current location to your friends on [Discord](https://discordapp.com/) from your user profile.
* [DistanceCalc](https://github.com/Thurion/DistanceCalc) - Displays the distance to up to 3 systems.
* [Exploration Progress](https://github.com/DlljsCodes/exploration-progress) - Allows explorer players to see their progress from one star system to another.
* [FCMS](https://cdn.discordapp.com/attachments/715664963779297311/842402972687532062/FCMS_v0.2.1.zip) -
  A plugin to sync your Fleet Carrier data to
  [FCMS](https://fleetcarrier.space/).  NB: **Do not use the GitHub version at
  https://github.com/anthonylangsworth/FCMS!**.  It's a fork, not the
  official version.
* [EDMC-FuelStatus](https://github.com/alterNERDtive/EDMC-FuelStatus) - Displays fuel levels (main tank + active reservoir).
* [Hostile Interaction Tracking System](https://github.com/inorton/EDMCHits) - Gives risk assessments for ship safety upon jumping into a star system.
* [Hourly Income](https://github.com/Exynom/EDMC-HourlyIncome) - Displays your hourly income.
* [Hutton Helper](https://hot.forthemug.com) - For commanders and truckers that use the Hutton Helper website.
* [EDMCJumpSpeed](https://github.com/inorton/EDMCJumpSpeed) - Shows trip distance and speed.
* [LandingPad](https://github.com/bgol/LandingPad) - Helps people to find their assigned landingpad position in starports.
* [EDMCMagpie](https://gitlab.com/flat-galaxy/mineralmagpie/edmcmagpie) - Feeds the [Mineral Magpie](http://magpie.edhits.space/) data.
* [EDMC-Massacres](https://github.com/CMDR-WDX/EDMC-Massacres) - Helps you keep track of accepted Massacre-type missions.
* [EDMCOverlay for Windows](https://github.com/inorton/EDMCOverlay) - The original EDMC Overlay, only for Windows.
* [edmcoverlay2](https://github.com/pan-mroku/edmcoverlay2) - EDMC Overlay for Linux.
* [ED Recon](https://github.com/lekeno/edr) - Warn about dangerous commanders and help bounty or powerplay hunters to chase them.
* [Red Star Eliminator](https://github.com/Thurion/EDSM-RSE-for-EDMC) (RSE) - Displays names and distances to nearby systems of interest for projects of EDSM. Originally designed to seek out unknown coordinate stars, it has branched out to include several other projects.
* [EDMC-Screenshot](https://github.com/NoFoolLikeOne/EDMC-Screenshot) - Automatically renames screenshots with System and Body name, and converts them to PNG format.
* [EDMC_SpanshRouter](https://github.com/CMDR-Kiel42/EDMC_SpanshRouter) - Automatically copies to your clipboard the next waypoint on a route you planned using [Spansh](https://www.spansh.co.uk/plotter) Neutron Plotter.
* [EDMC-StreamSource](https://github.com/Athanasius/EDMC-StreamSource) - Outputs status info to files for use as text sources in live streaming software such as Open Broadcaster Software (OBS), GameShow, XSplit, etc.
* [EDMC-Telemetry](https://github.com/fasteddy516/EDMC-Telemetry) - Provides in-game status and feedback to a custom cockpit and controls that respond to in-game events.
* [EDMC-Triumvirate](https://github.com/VAKazakov/EDMC-Triumvirate) - plugin of the Gehirn Project, developed by Close Encounters Corps for pilots of the Elite: Dangerous community. A tool with a wide range of features designed to optimize and systematize the pilots' work.

May No Longer Work
---

* [L3-37 for EDMC](https://github.com/WaferMouse/L3-37) - Multi tool plugin for Elite: Dangerous Market Connector (EDMC).
  [Reported not working](https://github.com/EDCD/EDMarketConnector/issues/1750).

Deprecated Plugins
---
Plugins that seem to have no active maintenance and might have issues under 
the latest EDMC release:

* [Habitable Zone](https://github.com/Marginal/HabZone) - Helps explorers find high-value planets.  **NB: Latest 'Release' is still for Python 2.7, but the latest code commited in github does support Python 3.7.**  [Download a zip of the github master](https://github.com/Marginal/HabZone/archive/master.zip) and install as usual, it will appear as "HabZone-master".  You'll want to remove the old `HabZone-1.20` if you already had it installed, or rename the folder to `HabZone-1.20.disabled`

Available plugins - Confirmed NOT working under Python 3.7 (2020-06-29)
--------
* [CGThresholds](https://github.com/pprovart/CGThresholds) - Transmits anonymous data to [CGThresholdCalculator](https://sites.google.com/site/cgtthreshcalc) to calculate the Boundary for Reward Tiers. [Issue](https://github.com/pprovart/CGThresholds/issues/1)
* [edstats](https://github.com/strideynet/edstats-edmc-plugin/wiki) - A plugin that transmits data to [EDStats](https://edstats.isadankme.me/). [Issue](https://github.com/strideynet/edstats-edmc-plugin/issues/3)


Available plugins - Unknown Python 3.7+ status
--------
<none> ?

More info
--------
The `plugins` folder is located at:

* Windows: `%LOCALAPPDATA%\EDMarketConnector\plugins` (usually `C:\Users\you\AppData\Local\EDMarketConnector\plugins`).
* Mac: `~/Library/Application Support/EDMarketConnector/plugins` (in Finder hold ⌥ and choose Go &rarr; Library to open your `~/Library` folder).
* Linux: `$XDG_DATA_HOME/EDMarketConnector/plugins`, or `~/.local/share/EDMarketConnector/plugins` if `$XDG_DATA_HOME` is unset.

If you would like to write a plugin
---
EDMC has migrated from Python 2.7 to Python 3.7 and onwards to 3.9.  Currently 
the updated documentation for writing a plugin under Python 3.9 is at [PLUGINS.md](https://github.com/EDCD/EDMarketConnector/blob/main/PLUGINS.md). 

**We strongly advise against** making any plugin code compatible with 
Python 2.7, so as to encourage users to actually update their EDMC install 
to the latest release.

EDMC 3.46 is the final version using Python 2.7.  The older documentation is still available at [PLUGINS.md](https://github.com/EDCD/EDMarketConnector/blob/rel-346/PLUGINS.md) .
