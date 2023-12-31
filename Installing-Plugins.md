# Installing Plugins

Plugins allow you to customise and extend the behavior of EDMarketConnector.

## Installing a Plugin

To install a downloaded plugin:

- Navigate to the Plugins tab on 'File' > 'Settings', then press the “Open” button. This shows the plugins folder where this app looks for plugins.
- Extract the downloaded plugin archive and move the plugin to the `plugins` folder.
- Restart EDMC. The new plugin should be enabled and ready to go!

:warning: For a plugin to be installed properly, the first level of the folder should have a `load.py` file inside! If you have to go down two file levels, you installed it wrong!

A proper plugin install should look something like this:
![image](https://github.com/HullSeals/EDMarketConnector/assets/26337384/45f285b7-4f41-4f56-b6be-f3a817c5f3b1)

### Default Plugin Locations

The `plugins` folder has a few default locations. In 95+% of cases, the following defaults will be used:

- Windows: `%LOCALAPPDATA%\EDMarketConnector\plugins` (usually `C:\Users\you\AppData\Local\EDMarketConnector\plugins`).
- Mac: `~/Library/Application Support/EDMarketConnector/plugins` (in Finder hold ⌥ and choose Go &rarr; Library to open your `~/Library` folder).
- Linux: `$XDG_DATA_HOME/EDMarketConnector/plugins`, or `~/.local/share/EDMarketConnector/plugins` if `$XDG_DATA_HOME` is unset.

## Developing Plugins

Want to develop your own plugins? Check out [Plugin Development](Plugin-Development)

## Troubleshooting and Reporting Plugin Issues

If you encounter issues with any EDMC Plugins (except for the core plugins 'EDDN', 'EDSM', 'Inara', or 'Spansh_Core'), please report these issues to the author of the plugin, **NOT** as a bug to EDMC.

If you believe the issue lies with EDMC's intended behavior, please file a bug report with us.
