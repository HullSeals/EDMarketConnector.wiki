# Contents

<!--
This Table of Contents (TOC) is generated using the `vim-markdown-toc`
plugin for VIM from
<https://rderik.com/blog/generate-table-of-contents-with-anchors-for-markdown-file-vim-plugin/>

You first need to install vim-plug as per
<https://github.com/junegunn/vim-plug> . This can be as simple as:

    mkdir -p ~/.vim/autoload
    curl -fLo ~/.vim/autoload/plug.vim https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim

Minimum ~/.vimrc to get this working:

----------------
call plug#begin('~/.vim/plugged')
" Create Table of Content from Markdown files
Plug 'rderik/vim-markdown-toc', { 'branch': 'add-anchors-to-headings/drc2r' }
" Initialize plugin system
call plug#end()
" Vim markdown Table of Contents
let g:vmt_insert_anchors = 1
let g:vmt_auto_update_on_save = 1
----------------
The above will mean the TOC is updated on each file save.
To manually remove just use :RemoveToc

Then to add it back :GenTocRedCarpet
-->

<!-- vim-markdown-toc Redcarpet -->

- [Reporting a problem](#reporting-a-problem)
  - [Debug Log Files](#debug-log-files)
  - [Plain Log File](#plain-log-file)
- [Location of configuration files](#location-of-configuration-files)
- [I ran the program with "run as Administrator" and ...](#i-ran-the-program-with-quot-run-as-administrator-quot-and)
- [Installation Issues](#installation-issues)
  - [Installer and/or executables flagged as malicious/viruses](#installer-and-or-executables-flagged-as-malicious-viruses)
  - [Update Error!](#update-error)
  - [How do I rollback to a previous version?](#how-do-i-rollback-to-a-previous-version)
  - [Help, EDMC isn't properly installed, and I can't uninstall or upgrade it!](#help-edmc-isn-39-t-properly-installed-and-i-can-39-t-uninstall-or-upgrade-it)
  - [Update of application fails silently or with the installer crashing.](#update-of-application-fails-silently-or-with-the-installer-crashing)
  - [Missing VCRUNTIME140.DLL](#missing-vcruntime140-dll)
  - [EDMarketConnector needs permission to use shortcuts](#edmarketconnector-needs-permission-to-use-shortcuts)
- [Program won't start](#program-won-39-t-start)
  - [Re-running application does nothing](#re-running-application-does-nothing)
  - [Application won't run under Windows 7](#application-won-39-t-run-under-windows-7)
  - [Last logged "Locale LC_ALL: ..."](#last-logged-quot-locale-lc_all-quot)
  - [Logfile permission error](#logfile-permission-error)
- [Problems with Frontier Authentication](#problems-with-frontier-authentication)
  - [It's asking for auth again after 25 days](#it-39-s-asking-for-auth-again-after-25-days)
  - [App is stuck on 'Logging in...'](#app-is-stuck-on-39-logging-in-39)
  - [App repeatedly opens the Frontier authentication website](#app-repeatedly-opens-the-frontier-authentication-website)
  - [App does not open Frontier authentication website](#app-does-not-open-frontier-authentication-website)
  - [Error: Invalid Credentials](#error-invalid-credentials)
  - [Error: customer_id doesn't match!](#error-customer_id-doesn-39-t-match)
  - [Error: An error occured](#error-an-error-occured)
  - [500 internal server error](#500-internal-server-error)
  - [Error: User not found](#error-user-not-found)
  - [Error: Missing credentials](#error-missing-credentials)
  - [Frontier CAPI query failure: /profile (or /market, or /shipyard)](#frontier-capi-query-failure-profile-or-market-or-shipyard)
  - [I sync Journals between two or more computers, and have to re-auth on each switch](#i-sync-journals-between-two-or-more-computers-and-have-to-re-auth-on-each-switch)
  - [Chrome complains after approving on Frontier's site](#chrome-complains-after-approving-on-frontier-39-s-site)
- [Third Party Site Plugins (EDSM, EDDB, Inara)](#third-party-site-plugins-edsm-eddb-inara)
  - [Credentials settings are greyed out](#credentials-settings-are-greyed-out)
  - [Ship name is greyed out and not clickable](#ship-name-is-greyed-out-and-not-clickable)
  - [Help - a plugin is spamming errors in the log](#help-a-plugin-is-spamming-errors-in-the-log)
  - [Inara isn't updating my commander data at all](#inara-isn-39-t-updating-my-commander-data-at-all)
  - [Inara isn't taking note of my Thargoid kills](#inara-isn-39-t-taking-note-of-my-thargoid-kills)
- [Firewall and Network Issues](#firewall-and-network-issues)
  - [Error: Can't connect to EDDN](#error-can-39-t-connect-to-eddn)
  - [Error: Can't connect to EDSM](#error-can-39-t-connect-to-edsm)
  - [Error: Can't connect to Inara](#error-can-39-t-connect-to-inara)
  - [Error: Unable to get token](#error-unable-to-get-token)
  - [I'm using BitDefender and things don't work](#i-39-m-using-bitdefender-and-things-don-39-t-work)
- [Miscellaneous](#miscellaneous)
  - [Scaling does not work on linux](#scaling-does-not-work-on-linux)
  - [Program doesn't send data to EDSM and others at startup](#program-doesn-39-t-send-data-to-edsm-and-others-at-startup)
  - [Doesn't auto-update and/or persistently gives “Server is lagging” error](#doesn-39-t-auto-update-and-or-persistently-gives-%E2%80%9Cserver-is-lagging%E2%80%9D-error)
  - [I forgot to run the app - is there a way to process the missing data?](#i-forgot-to-run-the-app-is-there-a-way-to-process-the-missing-data)
  - [Import failed: No ship loadout found](#import-failed-no-ship-loadout-found)
  - [Very long "cooldown" period](#very-long-quot-cooldown-quot-period)
- [Multi-Accounting](#multi-accounting)
  - [I run two instances of E:D simultaneously, but I can't run two instances of EDMC](#i-run-two-instances-of-e-d-simultaneously-but-i-can-39-t-run-two-instances-of-edmc)
    - [Linux](#linux)
  - [Opening plugins location doesn't work under 'runas'](#opening-plugins-location-doesn-39-t-work-under-39-runas-39)
- [Error: Wrong Cmdr](#error-wrong-cmdr)
- [Kill Switches](#kill-switches)
  - [I see a popup when I start EDMC, or errors in the status line saying something was disabled](#i-see-a-popup-when-i-start-edmc-or-errors-in-the-status-line-saying-something-was-disabled)

<!-- vim-markdown-toc -->

<!-- vim-markdown-toc Redcarpet -->

<a name='reporting-a-problem'></a>

<!-- vim-markdown-toc -->

# Reporting a problem

Please report a problem as a new GitHub [issue](https://github.com/EDCD/EDMarketConnector/issues/new?assignees=&labels=bug%2C+unconfirmed&template=bug_report.md&title=).
**Do not decide you do not need to use the Bug Report template.  All of the
information it asks for is vital in diagnosing any bugs.**

Be sure to attach both:

1. A relevant [debug log file](#debug-log-file) - these are always at DEBUG
   level, or even TRACE if you use the `--trace` command-line option, so might
   contain information not in...
1. The [plain log file](#plain-log-file) **immediately** *after the bug
   occurs*.  In addition to actually logged output this contains any other
   output which won't be in the debug log file.

<!-- vim-markdown-toc Redcarpet -->

<a name='debug-log-files'></a>

<!-- vim-markdown-toc -->

## Debug Log Files

If you are using 4.1.0, or later (including betas of 4.1.0) then there is a new
set of rotated logfiles in the location:

- Windows: `%TEMP%\EDMarketConnector\EDMarketConnector-debug.log`
- Mac: `$TMPDIR/EDMarketConnector/EDMarketConnector-debug.log`
- Linux: `$TMPDIR/EDMarketConnector/EDMarketConnector-debug.log`

These are *not* truncated on a new run, so there will be no need to re-create
the bug.  They are, however, rotated (to `EDMarketConnector-debug.log.1` and
onwards) if they reach 1 MiB in size.  So check timestamps and contents to be
sure you upload the correct file!

These files also *always* contain DEBUG output,
whereas the file detailed below only contains raw `print()` output and anything
logged at the level you have configured.

They do **not contain** plain `print(..)` and other non-logged output, so we
still need you to also supply the [plain log file](#plain-log-file) in bug
reports as well.

<!-- vim-markdown-toc Redcarpet -->

<a name='plain-log-file'></a>

<!-- vim-markdown-toc -->

## Plain Log File

As well as the [Debug log file](#debug-log-files) there is also the actual
console output of the program.  This can contain a little extra output not
found in the Debug log file, such as exceptions and tracebacks.
**It is vital you attach *this* file/output to bug reports as well.**

When running from the provided Windows installer this is redirected to:

```
%TEMP%\EDMarketConnector.log
```

With the old (up to 3.43) macOS installer this is found in:

```
${TMPDIR}/EDMarketConnector.log
```

In all cases of [Running from source](Running-from-source.md) you will need to
capture the output of `EDMarketConnector.py`, e.g. on Linux or macOS:

```
EDMarketConnector.py 2>&1 | tee "${TMPDIR}/EDMarketConnector.log"
```

You can make that `... | tee -a ...` if you're OK with this log file growing
until you delete or truncate it yourself.

<!-- vim-markdown-toc Redcarpet -->

<a name='location-of-configuration-files'></a>

<!-- vim-markdown-toc -->

# Location of configuration files

If your configuration has been corrupted, or badly set, such that you can't run the program to fix it, or you otherwise need to directly access the configuration then these are the locations of the configuration:

- Mac: You can use the 'defaults' command to interact with the stored settings, i.e.

  `defaults read uk.org.marginal.edmarketconnector`

  to show the current settings and appropriate '[write](https://developer.apple.com/legacy/library/documentation/Darwin/Reference/ManPages/man1/defaults.1.html)' commands to change them.

- Windows: Configuration is stored in the registry under `HKEY_CURRENT_USER\Software\Marginal\EDMarketConnector` . There are also some non-configuration files at `%LOCALAPPDATA%\EDMarketConnector\` in your user profile.

- Linux: Configuration is stored in the file `${HOME}/.config/EDMarketConnector/EDMarketConnector.ini`

______________________________________________________________________

<!-- vim-markdown-toc Redcarpet -->

<a name='i-ran-the-program-with-quot-run-as-administrator-quot-and'></a>

<!-- vim-markdown-toc -->

# I ran the program with "run as Administrator" and ...

Don't do that.  There's zero reason to run ED Market Connector as
Administrator and it will then be looking for, and storing, settings in
"Administrator"'s registry section **and** will be looking for the game
Journal files inside the Admin account's files, rather than your user's.

*That* would then require you to run the game as Administrator as well,
and there's also **NO** reason to do that.

Just run things as your normal user.  The installation of this
application will throw up a UAC prompt as and when it needs extra
privileges for the install.  After that all file access in the installation
folder is then read-only (any output is directed within your user's file area,
or other location chosen by you).

<!-- vim-markdown-toc Redcarpet -->

<a name='installation-issues'></a>

<!-- vim-markdown-toc -->

# Installation Issues

<!-- vim-markdown-toc Redcarpet -->

<a name='installer-and-or-executables-flagged-as-malicious-viruses'></a>

<!-- vim-markdown-toc -->

## Installer and/or executables flagged as malicious/viruses

We have had reports that Anti-Virus software such as:

- AVG Anti-Virus
- BitDefender
- MalwareBytes
- (Microsoft) Windows Defender

can sometimes report that either one of our installers (e.g.
EDMarketConnector_win_5.0.0.msi) or an executable therein is malicious in
some manner.  This has invariably always been a false positive.

Since release 5.1.3, the .msi files we distribute are built on GitHub itself,
and a draft of the release created directly there.  This means that the
installer a user downloads has never been on a developer's machine since it
was built, so there is no opportunity for an infected developer's machine
to insert malware into it or the executable files it contains.

If you trust our source then the only way for malware to make it into our
installers or executables would be a supply chain attack affecting GitHub's
version of files, or the WinSparkle (update checker DLL we use)
distribution that we ask GitHub to download for us.

We convert our python source code into executables using
[py2exe](https://github.com/py2exe/py2exe/).

See discussion in [EDMC 5.0.0. Flagged at Malware by AVG Anti Virus #1058](https://github.com/EDCD/EDMarketConnector/issues/1058)
for more details about the 'cause' of this, including links to py2exe
issues about it.

Our working assumption is that some malware authors also use py2exe, or
something similar, to build python scripts into windows executables.
Those then get correctly flagged as malware by various vendors, but
there's then collateral damage from them identifying actually innocent
parts of those malware executables as an issue.  That then subsequently
causes them to misidentify innocent programs built that way as malware.

Every time we've reported the specific file(s) to an AV vendor and
they've looked at them more closely they've then come back to us and
admitted it was a false positive.

It might be worth trying a manual download and install, if what you're
Anti-Virus is objecting to is the EDMarketConnector.exe -> WinSparkle.dll
-> Download -> Run Installer chain:

1. Download the `.msi` file for the [latest release](https://github.com/EDCD/EDMarketConnector/releases/latest)
1. Manually run that `.msi` file to install.

If that fails you might consider reporting the detection as a false
positive.  In the unlikely case of us becoming aware that a virus *has*
somehow made its way into our files we would disable GitHub downloads.

If you're really worried about our executables, but feel you can still
trust our source code then you can always investigate
[Running From Source](./Running-from-source).

<!-- vim-markdown-toc Redcarpet -->

<a name='update-error'></a>

<!-- vim-markdown-toc -->

## Update Error!

If you get an error trying to download an update to EDMC this could be
because the [GitHub server](https://github.com/EDCD/EDMarketConnector/releases/latest)
that hosts this app's updates only supports TLS 1.2 and higher.

Follow [these](https://help.passageways.com/hc/en-us/articles/115005183226-How-to-enable-TLS-1-2-in-Internet-Explorer-11-and-MS-Edge)
instructions to change your Windows settings to disable the
[deprecated](https://tools.ietf.org/html/rfc7568) SSL 2.0 and 3.0
protocols and enable TLS 1.2.

<!-- vim-markdown-toc Redcarpet -->

<a name='how-do-i-rollback-to-a-previous-version'></a>

<!-- vim-markdown-toc -->

## How do I rollback to a previous version?

If you experience sufficient instability and/or bugs with the latest
version of the application then you can rollback to a previous version.

You will need to manually **un**install the version you currently have
installed first:

1. `Windows Key` + i -> opens settings.
1. Open 'Apps'.
1. Wait for this to load the list, then type 'Market' into the search box.
1. Click on the entry for 'Elite Dangerous Market Connector' and then on
   the 'Uninstall' button.  Follow any further prompts.

Then simply run the `.msi` installer for the version you want installed
instead.  See [Releases](https://github.com/EDCD/EDMarketConnector/tags).

NB: Uninstalling does *not* affect any of:

1. Your application settings.
1. Any exported files.
1. Any installed third-party plugins (assuming you put them in the
   [correct location](./Plugins.md#more-info),
   **not** inside the application install folder).
1. Any log files.

<!-- vim-markdown-toc Redcarpet -->

<a name='help-edmc-isn-39-t-properly-installed-and-i-can-39-t-uninstall-or-upgrade-it'></a>

<!-- vim-markdown-toc -->

## Help, EDMC isn't properly installed, and I can't uninstall or upgrade it!

We greatly suspect that Anti-Virus quarantining during false positive
events with this application's installed files are to blame for this.

A few users have run into a situation where:

1. EDMarketConnector.exe won't run.
1. If they try to upgrade/reinstall using the
   [latest release](https://github.com/EDCD/EDMarketConnector/releases/latest),
   it refuses to install.
1. Trying to use Windows Settings > Apps to uninstall the application fails,
   complaining about a missing `.msi` file.

e.g. https://github.com/EDCD/EDMarketConnector/discussions/1099#discussioncomment-784334

If you face this situation then you can try downloading a new copy of the
version that Windows Settings > Apps believes you have installed, and
then attempt to reinstall/repair it using for example:

```sh
msiexec /f <path to>\EDMarketConnector_win_5.0.4.msi
```

If that succeeds then proceed to attempting to upgrade to the latest version.

However, we have had reports of this *not* working.

If you get into this mess then the only fix might be to use the tool from
[Microsoft.Com:Fix problems that block programs from being installed or removed](https://support.microsoft.com/en-us/topic/fix-problems-that-block-programs-from-being-installed-or-removed-cca7d1b6-65a9-3d98-426b-e9f927e1eb4d)
to fully remove 'Elite Dangerous Market Connector', and then reinstall.

**As in [another answer here](#how-do-i-rollback-to-a-previous-version)
uninstalling should not remove any of your settings, saved data, or
third-party plugins.**

<!-- vim-markdown-toc Redcarpet -->

<a name='update-of-application-fails-silently-or-with-the-installer-crashing'></a>

<!-- vim-markdown-toc -->

## Update of application fails silently or with the installer crashing.

We've had several reports of updates from 3.4.3.0 to a later version failing.
The only thing we can think of is that the older version of the WinSparkle DLL
file shipped in that version has issues with Windows versions released since
3.4.3.0 was built.

The easiest thing to do in this situation is to update manually this time.  Follow the same instructions as in
[How do I rollback to a previous version?](#how-do-i-rollback-to-a-previous-version)
above.

<!-- vim-markdown-toc Redcarpet -->

<a name='missing-vcruntime140-dll'></a>

<!-- vim-markdown-toc -->

## Missing VCRUNTIME140.DLL

If you're on any version of Windows 10 then you shouldn't see an error
like this.  If you're on Windows 8.1 or earlier than you should check
Windows Update for "Universal CRT" or "VCRedist".  If that fails then
install the **x86** version of the
"[Microsoft Visual C++ 2015 Redistributable Update 3 RC](https://www.microsoft.com/en-us/download/details.aspx?id=52685)".
Alternate URL: "[The latest supported Visual C++ downloads](https://support.microsoft.com/en-in/help/2977003/the-latest-supported-visual-c-downloads)".

<!-- vim-markdown-toc Redcarpet -->

<a name='edmarketconnector-needs-permission-to-use-shortcuts'></a>

<!-- vim-markdown-toc -->

## EDMarketConnector needs permission to use shortcuts

This appears on the `Configuration` tab of the application Preferences on
macOS because the application doesn't have the necessary OS permissions to
listen to all keyboard input.

The intention of this is to support the 'hotkey' feature of this application,
so that you can trigger an update (as happens when you dock if you have the
'Automatically update on docking' option active) with a key press.

Unfortunately this code has atrophied on macOS and developer documentation
isn't very helpful.  In any case you can no longer run the Game natively on
macOS so it's unlikely you wouldn't simply have the application window visible
on macOS, and thus you can just press the 'Update' button.

If anyone can confirm how a tkinter application is meant to signal to macOS, on
Catalina or later, that it would like to listen to all keyboard input we can
investigate getting this working again.

It would seem to be the 'Input Monitoring' part of 'Privacy & Security', but
with no applications listed there's seemingly no way to add another.  It's also
possible the hotkey detection code will need a wholesale rewrite on macOS.

<!-- vim-markdown-toc Redcarpet -->

<a name='program-won-39-t-start'></a>

<!-- vim-markdown-toc -->

# Program won't start

<!-- vim-markdown-toc Redcarpet -->

<a name='re-running-application-does-nothing'></a>

<!-- vim-markdown-toc -->

## Re-running application does nothing

The GUI application checks if there is another instance of it already/still
running.  If it finds such an old process then by default it will pop-up the
message `An EDMarketConnector.exe process was already running, exiting.`.
Closing that pop-up makes this new process exit.  If you are running with the
`--suppress-dupe-process-popup` argument then this popup is
suppressed and the new process will exit silently.

If you see the pop-up double-check you don't still have an existing
instance of the program running.

If there's no visible window for it then find
the 'EDMarketConnector.exe' process and kill it.  In this case of no
visible window for a running `EDMarketConnector.exe` process you should also
open a
[new bug report](https://github.com/EDCD/EDMarketConnector/issues/new?assignees=&labels=bug%2C+unconfirmed&template=bug_report.md&title=)
about this, assuming you're using the current latest version.  If not, please
update and see if the issue remains (after you've killed any outstanding
processes from the old version).

If you've done that and there's definitely no lingering process then please
try to remove the log file `%TEMP%\EDMarketConnector.log`.  If this fails
because a process (which can't be EDMarketconnector.exe because you already
checked that) has the file open then you'll need to resolve that in order for
EDMarketConnector.exe to run again.

<!-- vim-markdown-toc Redcarpet -->

<a name='application-won-39-t-run-under-windows-7'></a>

<!-- vim-markdown-toc -->

## Application won't run under Windows 7

Please read
[our separate document about Windows 7 support](https://github.com/EDCD/EDMarketConnector/wiki/Unsupported-OSes).

<!-- vim-markdown-toc Redcarpet -->

<a name='last-logged-quot-locale-lc_all-quot'></a>

<!-- vim-markdown-toc -->

## Last logged "Locale LC_ALL: ..."

If you're using EDMC 4.1.0 or later (including betas) you might find the
program fails to start with the last line in the [Debug Log File](#debug-log-files)
being something like:

```
2020-09-20 22:54:03.164 - DEBUG - EDMarketConnector.__main__:1071: Locale LC_ALL: ('Russian_Russia', '1251')
```

As per [Issue 771: 4.1.0-beta5 can't start](https://github.com/EDCD/EDMarketConnector/issues/711)
this is caused by a Windows problem and has [a workaround](https://stackoverflow.com/a/61937729):

1. Go to **Control Panel**, not Windows Settings.  You might need to search
   for 'Control Panel' in the Start Menu.  Alternatively.
   1. Go to `Control Panel\All Control Panel Items` in a File Explorer window.
1. Open `Region`
1. Click `Administrative` tab.
1. Click `Change system locale...` (it's the button in the second section
   "Language for non-Unicode programs").
1. Tick the box "Beta: Use Unicode UTF-8 for worldwide language support".
1. Click "OK".  You'll probably be prompted to reboot for this to take effect.

<!-- vim-markdown-toc Redcarpet -->

<a name='logfile-permission-error'></a>

<!-- vim-markdown-toc -->

## Logfile permission error

Particularly if running under Linux, if you encounter an error:

```python
PermissionError: [Errno 13] Permission denied: '/tmp/EDMarketConnector/EDMarketConnector-debug.log'
```

then please consult
[advice on ensuring log files can be written](Running-from-source.md#ensure-log-files-can-be-written).

<!-- vim-markdown-toc Redcarpet -->

<a name='problems-with-frontier-authentication'></a>

<!-- vim-markdown-toc -->

# Problems with Frontier Authentication

<!-- vim-markdown-toc Redcarpet -->

<a name='it-39-s-asking-for-auth-again-after-25-days'></a>

<!-- vim-markdown-toc -->

## It's asking for auth again after 25 days

25 days after you approved this application the Frontier authorisation
server will force us to get you to authorise us again.  That is Frontier's
choice and there's nothing we can do about it.

If you are being asked to authorise more often than this 25 days, and it's
not due to switching between game accounts, then read on ....

<!-- vim-markdown-toc Redcarpet -->

<a name='app-is-stuck-on-39-logging-in-39'></a>

<!-- vim-markdown-toc -->

## App is stuck on 'Logging in...'

If, despite completing the Authorisation flow on the Frontier
website this application is still showing 'Logging in ...' on the bottom status
line then please [add to this bug report](https://github.com/EDCD/EDMarketConnector/issues/909),
following [Reporting a problem](#reporting-a-problem) with regards to attaching
log files.

**On Windows**: You might be able to work around the problem by running EDMarketConnector.exe
with the `--force-localserver-for-auth` command-line argument.  There is
(from 4.2.3) a .bat file `EDMarketConnector - localserver-auth.bat` to make
this easier.

<!-- vim-markdown-toc Redcarpet -->

<a name='app-repeatedly-opens-the-frontier-authentication-website'></a>

<!-- vim-markdown-toc -->

## App repeatedly opens the Frontier authentication website

The authentication didn't complete correctly for some reason. This can be caused by:

- Using Internet Explorer. IE is [known](https://blogs.msdn.microsoft.com/ieinternals/2011/07/13/understanding-protocols/) to be broken. Please (temporarily) set your default browser to Edge, Chrome or Firefox and retry.
- The Frontier authentication website is confused - see [Error: An error occured](#error-an-error-occured).
- Entering credentials for a different Cmdr - see [Error: Wrong Cmdr](#error-wrong-cmdr).
- Entering Steam credentials instead of Frontier credentials.  If you want
  to use Steam authentication then select that button on the Frontier
  Authentication web page this application opens - see [Error: User not found](#error-user-not-found).

<!-- vim-markdown-toc Redcarpet -->

<a name='app-does-not-open-frontier-authentication-website'></a>

<!-- vim-markdown-toc -->

## App does not open Frontier authentication website

The app needs to see your Journal Files in order to detect your Commander and
initiate the Frontier authentication.

One known cause of this is playing the game via GeForce NOW.  As this is a
cloud gaming service the Journal Files are also in the cloud, not on your
local machine, and thus EDMC can't see them.  This will not work.  It is
assumed that the same will be true of other cloud gaming services.

<!-- vim-markdown-toc Redcarpet -->

<a name='error-invalid-credentials'></a>

<!-- vim-markdown-toc -->

## Error: Invalid Credentials

See [above](#app-repeatedly-opens-the-frontier-authentication-website).

<!-- vim-markdown-toc Redcarpet -->

<a name='error-customer_id-doesn-39-t-match'></a>

<!-- vim-markdown-toc -->

## Error: customer_id doesn't match!

The returned Frontier Authorisation token contains a different customer ID
to what the application expected for the current Commander.  If you have more
than one account/Commander check you used the correct credentials, matching
the Commander as shown in the main UI.

<!-- vim-markdown-toc Redcarpet -->

<a name='error-an-error-occured'></a>

<!-- vim-markdown-toc -->

## Error: An error occured

The Frontier authentication website is confused. Visit the [Frontier authentication website](https://auth.frontierstore.net/), log in and deauthorize "Elite Dangerous Market Connector". Then restart the app.

<!-- vim-markdown-toc Redcarpet -->

<a name='500-internal-server-error'></a>

<!-- vim-markdown-toc -->

## 500 internal server error

Either:

- You pressed the "Approve" button on Frontier's authentication website twice. This is harmless; if the app isn't displaying any error messages and isn't redirecting again to Frontier's authentication website then all is fine.
- Frontier's authentication website sometimes gets overloaded and displays this error. Please try again later.

<!-- vim-markdown-toc Redcarpet -->

<a name='error-user-not-found'></a>

<!-- vim-markdown-toc -->

## Error: User not found

Your Steam account may not be linked to your Frontier account (you can check whether you have any external accounts linked on the [Frontier store](https://www.frontierstore.net/frontier_partnerkeys/)).

<!-- vim-markdown-toc Redcarpet -->

<a name='error-missing-credentials'></a>

<!-- vim-markdown-toc -->

## Error: Missing credentials

This can be caused by the application not yet knowing your Commander
name.  Ensure the [Journal files location is set correctly](Troubleshooting#doesnt-auto-update-andor-persistently-gives-server-is-lagging-error).

<!-- vim-markdown-toc Redcarpet -->

<a name='frontier-capi-query-failure-profile-or-market-or-shipyard'></a>

<!-- vim-markdown-toc -->

## Frontier CAPI query failure: /profile (or /market, or /shipyard)

This refers to an attempt to retrieve data from the Frontier CAPI
service that didn't receive a response within the timeout (currently
10 seconds).

Unless this **always** happens for you (in which case you might
need to adjust some firewall settings) it's likely a problem at
Frontier's end.

<!-- vim-markdown-toc Redcarpet -->

<a name='i-sync-journals-between-two-or-more-computers-and-have-to-re-auth-on-each-switch'></a>

<!-- vim-markdown-toc -->

## I sync Journals between two or more computers, and have to re-auth on each switch

Ref: [#1632: EDMC needs to re-authenticate every time I switch computers](https://github.com/EDCD/EDMarketConnector/issues/1632)

For a single game account combined with a single 'Client Id' only *one*
authorisation can be active at a time.

What this means in practice is that if
you authenticate on Computer A for Account A with respect to Client A (i.e.
EDMC), then EDMC stores the 'Refresh Token' for future use, and refreshes it
to the new value when used.

If you then authenticate, for Account A with respect to the same ClientA, but
on Computer B, then you will get a  *different* Refresh Token, and the one that
Computer A has stored will now be invalid.

Result: Each time you (re-)authenticate on one computer you will be
invalidating tthe other computer's authorization, and the next time it needs
to obtain a new Access Token you will be forced to re-authenticate.

The only workaround for this would be to synchronise the Registry entry:

```
Computer\HKEY_CURRENT_USER\SOFTWARE\Marginal\EDMarketConnector\fdev_apikeys
```

between the two computers.

<!-- vim-markdown-toc Redcarpet -->

<a name='chrome-complains-after-approving-on-frontier-39-s-site'></a>

<!-- vim-markdown-toc -->

## Chrome complains after approving on Frontier's site

Chrome, at least from version 87, will complain "The information you're about
to submit is not secure" after you approve this application on Frontier's
website during the callback to a URL beginning `edmc://` .

You can simply click 'Send anyway', there's nothing nefarious going on.

Furthermore there's no reason to not tick "Always allow auth.frontierstore.net
to open links of this type in the associated app" on the subsequent pop-up.
It will save you the extra click in future.

______________________________________________________________________

<!-- vim-markdown-toc Redcarpet -->

<a name='third-party-site-plugins-edsm-eddb-inara'></a>

<!-- vim-markdown-toc -->

# Third Party Site Plugins (EDSM, EDDB, Inara)

<!-- vim-markdown-toc Redcarpet -->

<a name='credentials-settings-are-greyed-out'></a>

<!-- vim-markdown-toc -->

## Credentials settings are greyed out

You won't be redirected to Frontier's authentication website and can't edit your EDSM or Inara credentials if:

- Elite Dangerous is at the Main Menu. You will be able to edit these values once you've entered the game.
- The last time you ran Elite Dangerous you didn't enter the game. You will be able to edit these values once you've entered the game.
- Your “E:D journal file location” setting is incorrect. See [below](#doesnt-auto-update-andor-persistently-gives-server-is-lagging-error).

<!-- vim-markdown-toc Redcarpet -->

<a name='ship-name-is-greyed-out-and-not-clickable'></a>

<!-- vim-markdown-toc -->

## Ship name is greyed out and not clickable

The application doesn't have data about your ship loadout, including if the
data is empty due to starting a fresh Commander and only having the stock
starter ship.  Attempting to send such an empty loadout to Coriolis or EDSY
would result in an error, so we prevent this.

<!-- vim-markdown-toc Redcarpet -->

<a name='help-a-plugin-is-spamming-errors-in-the-log'></a>

<!-- vim-markdown-toc -->

## Help - a plugin is spamming errors in the log

The EDSM and Inara internal plugins communicate with their respective
sites and might under some circumstances report what look like errors,
but are really just messages for information.

Examples include:

- `EDSM 402 Item unknown ...`
  Anything starting with this is due to EDSM not
  currently doing anything with the event in question.  It might in
  the future, and I believe Anthor has stated that he stores all such
  events in case he adds code to handle them, at which point the
  entire backlog would be processed.  Only open an EDMC issue if you're sure
  that EDSM should be processing the event (check with Anthor first) and it
  appears EDMC is mis-handling it.
- `Inara   400 No reputation value provided.       {"eventName": "setCommanderReputationMajorFaction", "eventTimestamp": "2020-07-15T15:32:42Z", "eventData": []}`
  Inara doesn't like the application trying to send an empty list of
  Major Faction (Empire, Federation, Alliance) reputations.  It's
  harmless, and should be fixed in version 5.0.0 and later.

Please
[report](https://github.com/EDCD/EDMarketConnector/issues/new/choose)
any other such messages you see in your logs so we can document them
here and/or fix the EDMC code.

<!-- vim-markdown-toc Redcarpet -->

<a name='inara-isn-39-t-updating-my-commander-data-at-all'></a>

<!-- vim-markdown-toc -->

## Inara isn't updating my commander data at all

Are you playing in the 'Legacy' galaxy after game Update 14 ?  If so,
[Inara has chosen to only support the 'Live' galaxy](https://inara.cz/elite/board-thread/7049/463292/#463292)
and as such this application will not even attempt to send any data if the
'Live' galaxy is not detected.

<!-- vim-markdown-toc Redcarpet -->

<a name='inara-isn-39-t-taking-note-of-my-thargoid-kills'></a>

<!-- vim-markdown-toc -->

## Inara isn't taking note of my Thargoid kills

That data comes purely from Inara itself leveraging a granted Frontier
Authentication to pull your journals directly from Frontier's CAPI service.
That way it can be sure no-one is spoofing the data, so no cheating. There's
no way for EDMC to provide it.

Got to https://inara.cz/ , select 'Commander' from the top menu, then press the
'Import Frontier Data' buttom top-ish right and follow the instructions.

______________________________________________________________________

<!-- vim-markdown-toc Redcarpet -->

<a name='firewall-and-network-issues'></a>

<!-- vim-markdown-toc -->

# Firewall and Network Issues

<!-- vim-markdown-toc Redcarpet -->

<a name='error-can-39-t-connect-to-eddn'></a>

<!-- vim-markdown-toc -->

## Error: Can't connect to EDDN

EDMC needs to talk to eddn.edcd.io on port 4430. If you consistently receive this error check that your router or VPN configuration allows port 4430 / tcp outbound. If using a proxy add `eddn.edcd.io` to the exemption list, plus `www.edsm.net` and/or `inara.cz` if using EDSM and/or Inara integration.

<!-- vim-markdown-toc Redcarpet -->

<a name='error-can-39-t-connect-to-edsm'></a>

<!-- vim-markdown-toc -->

## Error: Can't connect to EDSM

See [Error: Can't connect to EDDN](#error-cant-connect-to-eddn) above.

<!-- vim-markdown-toc Redcarpet -->

<a name='error-can-39-t-connect-to-inara'></a>

<!-- vim-markdown-toc -->

## Error: Can't connect to Inara

See [Error: Can't connect to EDDN](#error-cant-connect-to-eddn) above.

<!-- vim-markdown-toc Redcarpet -->

<a name='error-unable-to-get-token'></a>

<!-- vim-markdown-toc -->

## Error: Unable to get token

You almost certainly have an Anti-Virus, Software Firewall, or VPN stopping
EDMC from communicating with the Frontier authorization server.  Please
whitelist EDMarketConnector.exe for connections to auth.frontierstore.net.

<!-- vim-markdown-toc Redcarpet -->

<a name='i-39-m-using-bitdefender-and-things-don-39-t-work'></a>

<!-- vim-markdown-toc -->

## I'm using BitDefender and things don't work

If you are trying to run EDMC with BitDefender on your computer you will not receive an error in BitDefender or any notification, however EDMC will be unable to authenticate with Frontier servers or check for updates.

To fix this you need to add it as an exception in BitDefender by going to :

1. The Protection Tab
1. Click 'Manage Exceptions' under Advanced Threat Defense
1. Click 'Add an exception'
1. Click the browse button and browse to the location of the EDMC .exe file. The default location is: C:\\Program Files (x86)\\EDMarketConnector\\EDMarketConnector.exe
1. Click 'Ok'
1. Click 'Add Exception'
1. You may need to reauthenticate with Frontier servers now.

______________________________________________________________________

<!-- vim-markdown-toc Redcarpet -->

<a name='miscellaneous'></a>

<!-- vim-markdown-toc -->

# Miscellaneous

<a name='scaling-broken-linux'></a>

<!-- vim-markdown-toc Redcarpet -->

<a name='scaling-does-not-work-on-linux'></a>

<!-- vim-markdown-toc -->

## Scaling does not work on linux

On some linux distributions, the default font is not a font that can be scaled by our UI.

To fix scaling, edit `~/.config/EDMarketConnector/EDMarketConnector.py` and add the following:

```ini
font = DejaVu Sans
```

You can select any font (Though in testing DejaVu Sans works well), and can change the default
font size with `font_size`.

<!-- vim-markdown-toc Redcarpet -->

<a name='program-doesn-39-t-send-data-to-edsm-and-others-at-startup'></a>

<!-- vim-markdown-toc -->

## Program doesn't send data to EDSM and others at startup

**You need to start EDMC *before* logging into the game.**  When EDMC starts it
does look through the latest journal file, in part to set internal state, and
as a side effect to get to the end of the file, but it does *not* send this
data to any plugins, internal or third-party.

If the program did react to the latest journal fully it would risk re-sending
data just because the user had restarted it whilst playing the game.

We might look into making an exception for basic "current state" events like
"Location", but have no solid plans at this time.

If you encounter an issue with starting EDMC before the game then please
see [Reporting a problem](#reporting-a-problem).

<!-- vim-markdown-toc Redcarpet -->

<a name='doesn-39-t-auto-update-and-or-persistently-gives-“server-is-lagging”-error'></a>

<!-- vim-markdown-toc -->

## Doesn't auto-update and/or persistently gives “Server is lagging” error

This app uses Elite Dangerous' Journal files to track the systems and stations
that you visit. If you're running this app on a different machine from the
Elite Dangerous game, or if you find that this app isn't automatically
tracking the systems that you visit and/or isn't automatically “updating” on
docking (if you have that option selected), then adjust the “E:D journal file
location” setting on the Configuration tab to point to the game's log files.

The default location is typically:

- Windows: `C:\Users\you\Saved Games\Frontier Developments\Elite Dangerous`
- Linux Steam Play: `~/.steam/steam/steamapps/compatdata/359320/pfx/drive_c/users/steamuser/Saved Games/Frontier Developments/Elite Dangerous`
- Linux Wine: `~/.wine/drive_c/users/you/Saved Games/Frontier Developments/Elite Dangerous`

NB: If you feel a need to move 'Saved Games' on Windows then please ensure you
do this using the right-click 'Properties' dialogue, else nothing will be able
to find the new location properly.

Also, ensure that the user account you're running Elite Dangerous as is able to
write to this location, else the game won't be able to write Journal files and
this Application won't be able to read what doesn't exist.

<!-- vim-markdown-toc Redcarpet -->

<a name='i-forgot-to-run-the-app-is-there-a-way-to-process-the-missing-data'></a>

<!-- vim-markdown-toc -->

## I forgot to run the app - is there a way to process the missing data?

EDMC only processes live data from the Game. But you can upload your [journal](#doesnt-auto-update-andor-persistently-gives-server-is-lagging-error) file(s) for the missing period to [EDSM](https://www.edsm.net/en/settings/import/journal) and [Inara](https://inara.cz/settings/).

<!-- vim-markdown-toc Redcarpet -->

<a name='import-failed-no-ship-loadout-found'></a>

<!-- vim-markdown-toc -->

## Import failed: No ship loadout found

If your ship loadout fails to open up in your chosen Shipyard provider
(coriolis.io or edsy.org) then check the length of the URL that opened in
your browser.  If it's 2083 characters long then your setup is hitting a
Windows / Internet Explorer / Edge limitation on the length of URLs.

NB: There are reports that even with Firefox on Windows 7 you might
still run into this problem.
See [#617 Ship load out link error](https://github.com/EDCD/EDMarketConnector/issues/617).

There is an option to use an alternate method of opening a URL for
shipyard links. It's called 'Use alternate URL method' and is located
in the 'File' > 'Settings' dialogue on the 'Configuration' tab, next
to the dropdown used to choose shipyard provider. If your setup results
in coriolis.io or edsy.org saying they can't load your build then try
toggling this on.

This method writes a small .html file,
`%LOCALAPPDATA%\EDMarketConnector\shipyard.html`, (or other-OS equivalent
location), and directs your browser to open that. The file contains a
meta refresh redirect to the URL for your build on your chosen
shipyard provider. The file is not deleted after use, so you can also
use this as "let's re-open that last build" facility even without EDMC
running.

<!-- vim-markdown-toc Redcarpet -->

<a name='very-long-quot-cooldown-quot-period'></a>

<!-- vim-markdown-toc -->

## Very long "cooldown" period

You'll see a very long cooldown period if your system's time of day changes while you're running the app. To fix this:

- Quit the app.
- Double-check your system's Date and Time settings.
- Windows: Run the RegEdit program and locate and delete the key `HKEY_CURRENT_USER\Software\Marginal\EDMarketConnector\querytime`.
- Mac: Copy and paste the following into a Terminal app window: `defaults write uk.org.marginal.edmarketconnector querytime -int 0` and press Enter.
- Linux: Edit `$XDG_CONFIG_HOME/EDMarketConnector/EDMarketConnector.ini` (`$XDG_CONFIG_HOME` is usually `$HOME/.config`), set `querytime` to `0`
- Re-start the app.

______________________________________________________________________

<!-- vim-markdown-toc Redcarpet -->

<a name='multi-accounting'></a>

<!-- vim-markdown-toc -->

# Multi-Accounting

<!-- vim-markdown-toc Redcarpet -->

<a name='i-run-two-instances-of-e-d-simultaneously-but-i-can-39-t-run-two-instances-of-edmc'></a>

<!-- vim-markdown-toc -->

## I run two instances of E:D simultaneously, but I can't run two instances of EDMC

This application supports this scenario if you run the second instance of
the Game in a *different* user account - e.g. using `runas` on Windows. Run the
second instance of this application in the same user account as the second
instance of the Game:

`runas /user:<USER> "\"c:\Program Files (x86)\EDMarketConnector\EDMarketConnector.exe\" --force-localserver-for-auth"`

(Obviously adjust the path if you have the application installed elsewhere.)

The `--force-localserver-for-auth` flag is necessary to ensure the callback
from Frontier Authentication reaches the correct instance of this application.

This application doesn't support running two instances of the Game in the *same*
user account. The application will only respond to the instance of the Game that
you ran last, because its Journal file will then be the most recent.

<!-- vim-markdown-toc Redcarpet -->

<a name='linux'></a>

<!-- vim-markdown-toc -->

### Linux

EDMC respects `XDG_DATA_HOME` and `XDG_CONFIG_HOME` for its plugin and config dirs.
Running multiple instances of EDMC simply requires that you change the two environment
variables to point to new directories; `XDG_DATA_HOME=./my_cmdr XDG_CONFIG_HOME=./my_cmdr python3 ./EDMarketConnector.py`
is sufficient

<!-- vim-markdown-toc Redcarpet -->

<a name='opening-plugins-location-doesn-39-t-work-under-39-runas-39'></a>

<!-- vim-markdown-toc -->

## Opening plugins location doesn't work under 'runas'

As per
[Can't open plugins folder when running EDMC under other user](https://github.com/EDCD/EDMarketConnector/issues/1113)
this is a known issue on Windows when you `runas` another user.\
Our working assumption is that the root issue is either with Python's
`webbrowser` module under these circumstances, or else a Windows OS issue
relating to "the visible desktop is another user".

Work around this by just manually opening up the path in a Windows File
Explorer window instead.  The path shown in our Settings > Plugins tab will
be under the 'runas' user's home folder, e.g. `c:\Users\SomeOtherUser\`.
The default [is documented](./Plugins.md#more-info).

<!-- vim-markdown-toc Redcarpet -->

<a name='error-wrong-cmdr'></a>

<!-- vim-markdown-toc -->

# Error: Wrong Cmdr

The Frontier server that supplies data to this app is supplying data for a different Cmdr than the one that you're currently playing. You are redirected to Frontier's authentication website and prompted again for your username and password. Either:

1. You have multiple accounts and the username/password setting is not for the account that you're currently playing; or
1. You have reset your Cmdr but Frontier's server is still supplying data for the old Cmdr.

If 1 check your username/password settings.

If 2 this problem may or may not resolve itself in time.

<!-- vim-markdown-toc Redcarpet -->

<a name='kill-switches'></a>

<!-- vim-markdown-toc -->

# Kill Switches

<!-- vim-markdown-toc Redcarpet -->

<a name='i-see-a-popup-when-i-start-edmc-or-errors-in-the-status-line-saying-something-was-disabled'></a>

<!-- vim-markdown-toc -->

## I see a popup when I start EDMC, or errors in the status line saying something was disabled

This means that we have disabled some features of your current EDMC version due to bugs or unexpected behaviour. The
best solution is to update to the latest version of EDMC.
