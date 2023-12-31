# Plugin Developer Documentation

Plugins allow you to customise and extend the behavior of EDMarketConnector.

## Installing a Plugin

See [Installing Plugins](Installing-Plugins) on the wiki for instructions.

## Writing a Plugin

:warning: Make sure you're developing with the current supported Python version!

You can view the current Python version [here](https://github.com/EDCD/EDMarketConnector/blob/releases/.python-version)

Plugins are loaded when EDMarketConnector starts up.

Each plugin has it's own folder in the `plugins` directory:

- Windows: `%LOCALAPPDATA%\EDMarketConnector\plugins`
- Mac: `~/Library/Application Support/EDMarketConnector/plugins`
- Linux: `$XDG_DATA_HOME/EDMarketConnector/plugins`, or
    `~/.local/share/EDMarketConnector/plugins` if `$XDG_DATA_HOME` is unset.

Plugins are python files. The plugin folder must have a file named `load.py`
that must provide one module level function and optionally provide a few
others.

If you're running from source (which allows for debugging with e.g.
[PyCharm](https://www.jetbrains.com/pycharm/features/))
then you'll need to be using an appropriate version of Python.

If you're developing your plugin simply against an install of EDMarketConnector
then you'll be relying on the bundled version of Python (it's baked
into the .exe via the py2exe build process).

Please be sure to read the [Avoiding potential pitfalls](#avoiding-potential-pitfalls)
section, else you might inadvertently cause issues for the core
EDMarketConnector code including whole application crashes.

## Being aware of core application changes

It is highly advisable to ensure you are aware of all EDMarketConnector
releases, including the pre-releases.  The -beta and -rc changelogs will
contain valuable information about any forthcoming changes that affect plugins.
The easiest way is:

 1. Login to [GitHub](https://github.com).
 2. Navigate to [EDMarketConnector](https://github.com/EDCD/EDMarketConnector).
 3. Click the 'Watch' (or 'Unwatch' if you previously set up any watches on
 us). The button should be available near the top right of the page.
 4. Click 'Custom'.
 5. Ensure 'Releases' is selected.
 6. Click 'Apply'.

 And, of course, either ensure you check your GitHub messages regularly, or
have it set up to email you such notifications.

You should also keep an eye on [our GitHub Discussions](https://github.com/EDCD/EDMarketConnector/discussions)
in case there are any proposed changes to EDMC plugin functionality.  You can
do this by ensuring 'Discussions' is also ticked when following the steps
above to set up a 'Custom' watch on this repository.

## Examples

:error: TBD

## Available Imports

:error: TBD

### Standard Library

While a number of Standard Library imports are included in EDMC, we cannot guarantee that the whole standard library is included. If you need a part of the Standard Library that is not included in EDMC for your plugin, please [open a ticket](https://github.com/EDCD/EDMarketConnector/issues/new?assignees=&labels=enhancement&projects=&template=enhancement.md&title=) and we can discuss the matter.

For an example discussion, see [#1327 - ModuleNotFound when creating a new plugin](https://github.com/EDCD/EDMarketConnector/issues/1327).

## Logging

As a plugin developer, it is your responsibility to adhere to established coding standards. We use the standard Python `logging` module, which you should tap into. You should under no circumstances rely on `print(...)` statements to log your code!

## Accessing EDMC Core Version

If you have code that needs to act differently under different versions of 
this application then you can check utilise `config.appversion`. We strongly encourage updating all code to work with the latest versions of EDMC.

Prior to version 5.0.0 this was a simple string.  From 5.0.0 onwards it is,
instead, a function which returns an instance of `semantic_version.Version`.

```python
import semantic_version
from config import appversion

...
    # Up until 5.0.0-beta1 config.appversion is a string
    if isinstance(appversion, str):
        core_version = semantic_version.Version(appversion)

    elif callable(appversion):
        # From 5.0.0-beta1 it's a function, returning semantic_version.Version
        core_version = appversion()

    # Yes, just blow up if config.appverison is neither str or callable

    logger.info(f'Core EDMarketConnector version: {core_version}')
    # And then compare like this
    if core_version < semantic_version.Version('5.0.0-beta1'):
        logger.info('EDMarketConnector core version is before 5.0.0-beta1')

    else:
        logger.info('EDMarketConnector core version is at least 5.0.0-beta1')
```

## Plugin Startup

## Avoiding Potential Pitfalls

## Plugin Hooks

## Error Messages

## Localization

## Distribution

## Packaging Extra Modules

## Debugging HTTP POST Requests

## Disabling Plugins

## Migrating from Python 2.7

EDMC has used Python 3 since EDMC 3.5, with a full handover completing in EDMC 4.0. Currently, we build with Python 3.11, and strongly encourage all plugin authors to migrate to modern Python versions. To that end, here's a few hints on how to migrate your code:

- Rename the function `plugin_start` to `plugin_start3(plugin_dir)`.
    Plugins without a `plugin_start3` function are listed as disabled on
    EDMarketConnector's "Plugins" tab and a message like "plugin
    SuperSpaceHelper needs migrating" appears in the log. Such plugins are
    also listed in a section "Plugins Without Python 3.x Support:" on the
    `Settings` > `Plugins` tab.

- Check that callback functions `plugin_prefs`, `prefs_changed`,
    `journal_entry`, `dashboard_entry`, `cmdr_data` and `capi_fleetcarrier`, if used, are declared
    with the correct number of arguments.  Older versions of this app were
    tolerant of missing arguments in these function declarations.

- Port the code to Python 3.11+. The
 [2to3](https://docs.python.org/3/library/2to3.html)
 tool can automate much of this work.

We advise *against* making any attempt to have a plugin's code work under
both Python 2.7 and 3.x.  We no longer maintain the Python 2.7-based
versions of this application, and you shouldn't support use of them with
your plugin. Python 2.x is well out of support, and should not be used anywhere anymore.
