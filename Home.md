# Elite: Dangerous Market Connector (EDMC)

## What is EDMC?

Elite Dangerous Market Connector ("EDMC") is a third-party application
for use with [Frontier Developments](https://www.frontier.co.uk)'
("Frontier") game
"[Elite Dangerous](https://www.elitedangerous.com/)" ("the game").
Its purpose is to facilitate supplying certain game data to, and in some
cases retrieving it from, a number of websites and other tools.

To do this it utilises the Journal Files written by the game when played
on a PC.  It also makes use of Frontier's Companion API ("Frontier's CAPI"),
accessible once you've authorised this application.

## Functionality

EDMC is incredibly customizable and can serve a number of different functions.

* Save station commodity market prices to files on your computer that you can load into trading tools such as Trade Dangerous.

* Save a record of your ship loadout to files on your computer that you can load into outfitting tools such as EDSY or Coriolis.

* Send station commodity market prices, other station data, system and faction information and body scan data to: EDDN, EDSM, Inara.

* Send your Cmdr's details, ship details, cargo, materials and flight log to EDSM.

* Send your Cmdr's details, ship details, cargo, materials, missions, community goal progress, and flight log to Inara.

* Command-line tool `EDMC.exe` which can be used to save various data
 to files or send it over EDDN.  See `EDMC.exe -h` for options.

* Export your current ship's build to either EDSY or Coriolis.

* View the EDDB, EDSM, Spansh, or Inara page for a game star system.

* View the EDDB, EDSM, Spansh or Inara page for a game station.

There is also support for third-party [plugins](Installing-Plugins.md) which offer
extra functionality.

## Supported Websites and Tools

* [Elite Dangerous Data Network](https://github.com/EDCD/EDDN/wiki)
 (“EDDN”) - relays any data sent to it out to its listeners (EDDB,
 Inara, EDSM and others).
* [Elite Dangerous Star Map](https://www.edsm.net/) ("EDSM") - one of
 the sites that keeps data about all player-known systems in the game to
 facilitate such activities as exploration and trading.
* [Inara.cz](https://inara.cz) ("Inara") - another of the general data sites.
* [Spansh](https://spansh.co.uk) ("Spansh") - another system and station provider.
* [Elite &amp; Dangerous Roguey](https://roguey.co.uk/elite-dangerous/)
 ("Roguey's") - a collection of tools to assist players with things like
 trading.
* [E:D Shipyard](http://edsy.org) ("EDSY") - a website for examining
 ship builds and seeing the effects of changes to them.
* [Coriolis.io](http://coriolis.io) ("Coriolis") - another ship builds
 tool.
* [Trade Dangerous](https://github.com/eyeonus/Trade-Dangerous/wiki) -
 a set of powerful trading tools for Elite Dangerous.

These are just a few of the third-party tools that have built up around
the game.
The [Elite Dangerous Community Developers](https://edcd.github.io/)
("EDCD") website lists some more, and we're sure there are others.

s## Supported Game Versions

In the game's [Odyssey Update 14 the game galaxy was split in two](https://www.elitedangerous.com/news/elite-dangerous-update-14-and-beyond-live-and-legacy-modes):

* 'Legacy' for consoles and anyone playing using the 3.8 Horizons client.
* 'Live' for anyone playing using the 4.0 client (Horizons or Odyssey).

Elite Dangerous Market Connector *does* support both, but starting with version 5.6.0, focus is on supporting the 'LIVE' galaxy environment.

A lack of testing against the 'Legacy' galaxy might lead to bugs only triggered by such play.  Bug reports for such are still welcome, but will have a lower priority than anything that (also) affects 'Live'.

This application sends the `gameversion` as stated by the game client in all EDDN messages, and also in each batch of messages to EDSM's API.  The sites
the other end choose to accept or drop any such data.

In addition to this the major third-party websites and tools are mostly
choosing to only support the 'Live' galaxy.  In particular:

* Those listening to the EDDN data stream will tend to only pay attention to
  'Live' galaxy data.  So don't be surprised if, e.g. a station's market,
  does not update if you are playing 'Legacy'.  Also, the data on such
  third-party sites may will not match that seen in 'Legacy'.
* Inara [has chosen](https://inara.cz/elite/board-thread/7049/463292/#463292)
  to only support 'Live' data on its API.  Thus you can no longer track any
  'Legacy' commander using it.  The Inara plugin code in Elite Dangerous
  Market Connector will not even attempt to track 'Legacy' data, never mind
  send it to Inara.

  If you are only playing in the 'Legacy' galaxy you should just disable the
  'Inara' plugin's sending of data, else you'll get a warning every time an
  attempt is made to send such to Inara.

## Supported Platforms

The primary platform this tool is developed for is Microsoft Windows, with compatibility with any supported version of Windows (10 and 11, at time of writing). The applicaiton will probably function on Windows 8 and 8.1, but no testing is done on these platforms. As 7, 8, and 8.1 are no longer supported by Microsoft, [we do not support them either](Unsupported-Operating-Systems.md).

In general **we only support this application on OS installs, and
configurations, that are *still* supported by their vendor**.

Versions from 5.0.0 onwards do **not support Windows 7**.  See
[Release 5.0.0 notes](https://github.com/EDCD/EDMarketConnector/releases/tag/Release%2F5.0.0).
There have been some code changes that require at least Python 3.10.
macOS, Linux, and possibly other platforms able to run a Python 3 program, are supported by
[running from source](Running-from-source.md).
You can also run from source on Windows, but it will generally be easier to
use our [provided installers](https://github.com/EDCD/EDMarketConnector/releases/latest)
instead.
Once you have the application installed follow instructions on
[Installation & Setup](Installation-&-Setup.md) for your platform.

For Linux users, a community supported [Flatpak](https://flathub.org/apps/io.edcd.EDMarketConnector) package is maintained. While this is not officially ran by the project developers, we do collaborate with them on fixing bugs and providing updates.

We will generally track the latest stable release of
[CPython](https://www.python.org/) ('Core Python'), but will only start
using a new Major or Minor version in our next Major or Minor release.  We
will probably also avoid ".0" releases of a new Major or Minor version.  
This is also contingent on [py2exe](https://github.com/py2exe/py2exe/)
supporting any new version, as we rely on that for creating the Windows
packages.

Whilst the program might work when run from source with a previous version
of CPython, or any alternative Python runtime, we make no guarantee of this
and do not support it.

You can run the application on the same PC on which you're running
Elite Dangerous or on another PC connected via a network share of the
Game Journal files.

Consoles (i.e. PS4 and Xbox) are not supported.

## Contributing

If you think you have a good idea for extending or improving EDMC then please read [Contributing.md](https://github.com/EDCD/EDMarketConnector/blob/main/Contributing.md).

## Usage

Start the application before entering the game to ensure that you don't miss any
data.

### Caveat on starting EDMC first

However, *if your most recent game session didn't include you logging
all the way into the game* then:

* No 'Cmdr' name will be displayed - the application doesn't yet
 know this.  EDMC has multi-account/commander support, and doesn't
 assume it should use the last Commander.
* No 'Ship' name will be displayed.
* 'Suit' may be shown as `<Unknown>`.
* No 'System' name will be displayed.
* No 'Station' name will displayed.
* You might not be able to click the 'Update' button.

This can also be caused by a corrupt or incomplete most recent Journal
file.
See
[Troubleshooting - Credentials settings are greyed out](Troubleshooting#credentials-settings-are-greyed-out)

If the 'Update' button is clickable then using it will fetch the latest
data from the Frontier CAPI and the fields mentioned above should be
filled in.

---

The user-interface is deliberately minimal - your choice of data is
automatically downloaded, transmitted and/or saved when you start Elite
Dangerous, land at a station, jump to a system or scan a body.

![labelled UI image](https://github.com/EDCD/EDMarketConnector/raw/main/img/UI-annotated.png)

  1. [Menus](#menus)
  2. [Commander Name](#commander-name)
  3. [Ship Name](#ship-name)
  4. [Suit type name](#suit-name-odyssey), if applicable.
  5. [Suit loadout name](#suit-name-odyssey), if applicable.
  6. [Current system's name](#system-name), if applicable.
  7. [Current station's name](#station-name), if applicable.
  8. [Update button](#update-button), or cooldown timer.
  9. [Status text](#bottom-status-line) line.

We'll refer to the labels on this image below.

### Menus

The application has three menus, labelled `1` in the image above.

  1. `File`
     1. `Status` - displays some information about your Cmdr and owned ships.
     1. `Save Raw Data` - Saves the last retrieved CAPI (Frontier API) data
         to a file in the folder configured in the `Output` tab of `Settings`.
     1. `Settings` - opens the Settings/Preferences/configuration dialogue.
  1. `Edit`
     1. `Copy` - copies the current system name, and station name if
        applicable, to the clipboard, separated by a comma, e.g. `LFT 1748,
        Chomsky Enterprise`.
  1. `Help`
     1. `Documentation` - opens this page in a browser.
     1. `Privacy Policy` - opens our privacy policy statement in a browser.
     1. `Release Notes` - opens our [GitHub Releases](https://github.com/EDCD/EDMarketConnector/releases) page.
     1. `Check for Updates...` - performs a manual check for application
        updates on Windows.  Only stable, full releases will be considered.
     1. `About E:D Market Connector` - Display application name, version,
        version-specific release notes link, and copyright information.

### Commander Name

This is the part of the UI with the label "Cmdr:".  The text is the element
labelled `2` in the image above.

If you aren't in a Private Group, nor taking part in Multi-Crew, then
the text to the right of the label will simply show your current Commander's
name.

If you are in a Private Group then then it will be of the form:
`<Command Name> / <Group Name>`.  Keeping in mind that `<Group Name>`
will simply be the name of the Commander whose Private Group you are
currently using.

If you are taking part in Multi-Crew activities on another Commander's
ship then this will be of the form: `<Commander Name> / <Name of Commander whose ship you're in>`.

You can differentiate this from the Private Group case by checking if you
have a 'Ship:' or 'Role:' label, see below.

### Ship Name

The text next to the label 'Ship:', labelled 3` in the image above, will
contain either the model of your ship, or if you have set a ship name in the
game 'Livery' interface it will show that instead.

Unless this text is greyed out (indicating we don't yet have loadout
information for the ship) you can click on the ship name to view its
loadout on your chosen 'Shipyard' provider in your web browser.

* Change which provider you use on 'File' &gt; 'Settings' &gt;
 'Configuration' (tab) &gt; 'Preferred websites' &gt; 'Shipyard'.

If you are in Multi-Crew on another Commander's ship then
the label will change to 'Role:' and the text will be the role you're
currently fulfilling on the ship.  You **cannot** click the text to
access the build of the ship you're Multi-Crewing in.

### Suit Name (Odyssey)

If you are playing Elite Dangerous Odyssey and the application has read
data about your current suit and loadout then an additional line (`4` and
`5` in the image above) will appear on the UI.

If you're not playing Odyssey then this line will not appear in the UI.

The text labelled `4` is the name of the type of suit you're wearing.  The
text labelled `5`, in parantheses, is the name of the currently equipped
suit loadout.

### System name

The name of the star system you're currently in appears as per label `6` on
the image above.

Click on the system name to view its entry on your chosen 'System'
provider in your web browser.

* Change which provider you use on 'File' &gt; 'Settings' &gt;
 'Configuration' (tab) &gt; 'Preferred websites' &gt; 'System'.
* If your selected provider doesn't yet have data for the system in
 question then mouse-over will show a 'stop sign' icon.
* Whether you use EDSM as the provider or not you might see an extra
 image at the end of the System name:
  1. &lt;Green Circle&gt; - This system is known to EDSM,
    including co-ordinates.
  1. &lt;Red Circle&gt; - This system is *not* known to EDSM.
  1. &lt;Yellow Star&gt; - You were the first to report this
    system to EDSM.
  1. &lt;?&gt; - An error occurred checking the status of the
    system on EDSM.

### Station name

The text labelled `7` on the image above will be one of:

  1. the name of the station you're docked in if you are docked.
  1. A 'multiply' symbol `×` if you are in a system that is known to have
     at least one station/landable port, but aren't docked at any.
  1. Blank/empty if in a system not known to have any stations or landable
     ports.

Click on the station name to view its entry on your chosen 'Station'
provider in your web browser.

* Change which provider you use on 'File' &gt; 'Settings' &gt;
 'Configuration' (tab) &gt; 'Preferred websites' &gt; 'Station'.
* This works whilst docked, or after requesting docking permission.
  You might see an `×` character as the name sometimes when not docked.
  This means the application has determined that you are in a populated
  system and clicking this `×` will open the *system* page so you can
  see a listing of stations in the current system.
* Similarly to the 'System' name, this might not be clickable if your
 chosen 'Station' provider doesn't have data for the station in question.
 You'll see the 'stop sign' icon on mouseover if this is the case.

### Update button

This button, labelled `8` on the image above, will not be available until
[Frontier Authentication](Troubleshooting#problems-with-frontier-authentication)
is completed for the currently active Commander.

**Remember, the application will automatically respond to game data so as
to update and/or send it as needed**.  *Under normal circumstances you
won't ever need to press this button.*

But if, for instance, you've been docked in a station for 15 minutes and
want to ensure that EDDB etc have the latest commodities information
then you can press the 'Update' button to trigger this.

There is an enforced cooldown on how often you can do this so as to not
over-tax the Frontier CAPI service. The text 'Update' will change to
'cooldown XXs' during this cooldown.

Plugins might have their own internal cooldowns or queues which
cause pressing this button to not necessarily send/update data,
immediately or at all.

### Bottom status line

The bottom-most line of EDMC, labelled `9` on the image above, is used
for short messages conveying status information and/or errors.  In the
image it is showing the local time of the last data update used to send
information to EDDN etc.

### If you encounter problems

Please see [Troubleshooting](https://github.com/EDCD/EDMarketConnector/wiki/Troubleshooting), including the location of
the [Log Files](https://github.com/EDCD/EDMarketConnector/wiki/Troubleshooting#debug-log-files).

---
Windows UI, running ED Odyssey, Dark Theme

![Windows Odyssey Dark Theme](https://github.com/EDCD/EDMarketConnector/raw/main/img/UI-Athanasius-101-odyssey-docked-onfoot-cooled-down-l.png)

UI examples pre-Odyssey

![Windows screenshot](https://github.com/EDCD/EDMarketConnector/raw/main/img/win.png) &nbsp; ![Mac screenshot](https://github.com/EDCD/EDMarketConnector/raw/main/img/mac.png)

![Windows screenshot](https://github.com/EDCD/EDMarketConnector/raw/main/img/win_dark.png) &nbsp; ![Mac screenshot](https://github.com/EDCD/EDMarketConnector/raw/main/img/mac_dark.png)

![Windows screenshot](https://github.com/EDCD/EDMarketConnector/raw/main/img/win_transparent.png)

# Miscellaneous

To get started with the application see
[Installation & Setup](Installation-&-Setup)
and [New user guide](New-user-guide).

Support is available in the #edmc channel of the
[![Discord chat](https://img.shields.io/discord/164411426939600896.svg?style=social&label=Discord%20chat)](https://discord.gg/DdqJ8nWVGc)
for [EDCD (Elite Dangerous Community Developers)](https://edcd.github.io/).
