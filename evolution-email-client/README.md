# Install and configure the Gnome Evolution email client

Gnome Evolution is an email client for Linux/Ubuntu that works with Microsoft Exchange servers.

It is easiest to configure using a backup of your existing Evolution instance on another machine as described below (if you have one). Otherwise, if you are doing a fresh install, use the settings below, see esp. the settings for OAuth2 below if your organisation uses that with Microsoft Office365. 

The configuration examples below are for employees and students at Lund University, Sweden - the configurations need to be adjusted according to your specifics if you are with another organisation.

If Gnome Evolution does not work for you, or if you want a backup solution, you may want to [install Outlook as a PWA using Edge on Linux](https://github.com/bjornregnell/ubuntu-tweaks/tree/master/edge-outlook-teams).

## Install flatpak version of Gnome Evolution

Install flatpak and flathub, see  https://www.omgubuntu.co.uk/2019/02/how-to-install-flatpak-on-ubuntu-flathub and https://wiki.gnome.org/Apps/Evolution/Flatpak
```
sudo add-apt-repository ppa:alexlarsson/flatpak

sudo apt update && sudo apt install flatpak

flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo

sudo apt install gnome-software-plugin-flatpak

flatpak install flathub org.gnome.Evolution
flatpak config --set languages 'en;sv'

```

Alternative to flatpak that is simpler to install and that may be ok in the future when newer version arrive: `sudo apt install evolution-ews`


### Why not install with apt?

The Ubuntu package manager `apt` is not recommended as it installs an old version that does seem not to be updated with the latest MS Exchange stuff. It might for example give this strange error: 

`Error performing TLS handshake: The Diffie-Hellman prime sent by the server is not acceptable (not long enough)`

So I have found that THIS DOES NOT WORK: *sudo apt update && sudo apt install evolution evolution-ews* so instead use the flatpak version as described in the previous section.


## Bootstrap form existing install

This is the simplest way of getting everything to work, but it requires that you already have another working installation...

1. If you have another machine where you already have a working Gnome Evolution instance you can bootstrap another machine like so:
   * On the existing working installation: File -> Back up Evolution Data

2. Save file somewhere and transfer to this machine and use "Restore from backup in the wizard" or do:
   * On the new machine: File -> Restore Evolution Data

3. When Evolution is up and running, trigger a new EWS login by opening Properties -> Receiving Email (all stuff should be filled in by the restore backup above) and clicking **Fetch URL** and you will be asked to give your credentials and save to your key ring.
 
If you don't have a working installation continue with manual settings for OAuth2 below.


## Settings for OAuth2 with Microsoft EWS Office365 at Lund University

You need to use an Evolution-EWS account.

From January we switched abruptly from our own EWS hosting to Microsoft Azure hosting and settings needed to be updated as reflected below. The old deprecated settings are avaliable [here](https://github.com/bjornregnell/ubuntu-tweaks/tree/master/evolution-email-client/old-outdated-by-office365-swap).

You change the settings by right-clicking on your email account and select "Properties" to open the "Account Editor". Make sure settings are as follows.

### Settings for "Identity"

You should use your own public email as exemplified below:

![Identity](1-evolution-identity.png)


### Settings for "Receiving Email" 

In the tab "Receiving Email" in the "Account Editor" use these values of each field:

* Username: `your-lucatid@lu.se`  (NOTE for Lund University employees/students: don't use your email but your Lucat or StilID)
* Host URL: 
  ```
  https://outlook.office365.com/EWS/Exchange.asmx
  ```

* OAB URL:
  ```
  https://outlook.office365.com/OAB/deb9b89f-4f7f-4ffd-99c9-6bef306143ed/oab.xml`
  ```

- [x] Check "Override Office365 OAuth2 settings

* Application ID: 
  ```
  20460e5d-ce91-49af-a3a5-70b6be7486d1
  ```
  * Note 1: The old application id was `ccae0f55-9eb5-4819-a12d-27d9dfc7b8be` but it stopped working 2025-10-22. This [issue](https://gitlab.gnome.org/GNOME/evolution-ews/-/issues/227) suggest another application ID [here](https://gitlab.gnome.org/GNOME/evolution-ews/-/issues/227#note_1724587) `d3590ed6-52b3-4102-aeff-aad2292ab01c` but I haven't tried that.
  * Note 2: The App ID can be found in the azure backen via [entra.microsoft.com](https://entra.microsoft.com/#view/Microsoft_AAD_RegisteredApps/ApplicationsListBlade/quickStartType~/null/sourceType/Microsoft_AAD_IAM) (but you probably don't have access there...) by scrolling down in the long list there to "mail-oauth".

* Tenant ID: 
  ```
  common
  ```

Unfold the "Advanced Setting" part and set the fields as follows:

* Endpoint host: 
  ```
  login.microsoftonline.com
  ```

* Redirect URI: 
  ```
  https://login.microsoftonline.com/common/oauth2/nativeclient
  ```

* Leave Resource URI blank.

Your settings for "Receiving Email" settings should look similar to this (if you are with Lund University):

![Receving Email](2-evolution-receiving-email.png)

NOTE: These settings were adapted from [here](https://hdkb.clemson.edu/phpkb/article.php?id=2668). These settings will not work if you are not an employee or student at Lund University with a LucatID - instead you may find your own organization's Application ID and Tenant ID by logging into your organization's MS Azure instance and look under Applications -> App Registrations and in the long list find the hash of `mail-oauth` as Application ID [here](https://entra.microsoft.com/#view/Microsoft_AAD_RegisteredApps/ApplicationsListBlade/quickStartType~/null/sourceType/Microsoft_AAD_IAM )  Perhaps if `common` does not work for your Tennant ID you may want to try the Tenant ID [from here](https://entra.microsoft.com/#view/Microsoft_AAD_IAM/TenantOverview.ReactView).

* Click OK. You will be prompted to log in for each service, including email, one for each remote calendar, global address book, one for each remote contact list, tasks etc. So just keep login in until all are done...

### Settings for "Receiving Options"

These are my settings, but you may want others:

![Receiving Options](3-evolution-receiving-options.png)

### Settings for "Default"

As defaults might have changed you may need to update them similar as follows but with our own account name:

![Defaults](4-evolution-defaults.png)

### Providing repeated authentication

When reconnecting with new settings you need to provide authentication many times for each service: email, global address list, contacts, etc.

Each time you must check that you have `your-lucat@lu.se" and NOTE that it should NOT be your email address. You must also everytime again and again for eternity confirm that you trust Lund University (if you do :) 

It looks like this (I have greeked my lucat-id):

![login](5-login.png)

![trust](6-trust-alert.png)


## Workaround for bug: no preview + cpu thread 100%

**Symptom:** The message preview pane is blank, and opened emails are blank too. `top` shows one or more `WebKitWebProcess` at 100% CPU each. See the bug report and my comments in [flathub/org.gnome.Evolution#234](https://github.com/flathub/org.gnome.Evolution/issues/234) (seen with Evolution 3.62.2 on the GNOME 51 runtime, Ubuntu 24.04, December 2026). I reported it earlier as [WebKit 326509](https://bugs.webkit.org/show_bug.cgi?id=326509) and [GNOME/evolution#3410](https://gitlab.gnome.org/GNOME/evolution/-/work_items/3410). The upstream bug to follow is [WebKit 325185](https://bugs.webkit.org/show_bug.cgi?id=325185).

**Cause:** It's a WebKitGTK (Skia) bug, triggered by WOFF fonts and a shared font cache. It's not an Evolution bug:

1. Package `fonts-ebgaramond-extra` installs EB Garamond as `.otf`, `.ttf` *and* as `.woff` web fonts in `/usr/share/fonts/woff/`. Other packages with `.woff` files, such as `fonts-font-awesome`, `fonts-katex` and `fonts-opendyslexic`, trigger it too.
2. Newer fontconfig (2.17 and later) stores a placeholder for each WOFF/WOFF2 file, with only the file name and `fontwrapper=WOFF` and no font family name. This is by design. Google Chrome 154 and later (and probably Edge and Electron apps such as VS Code) bundles such a fontconfig. When it runs, it writes `*.cache-12` files with these placeholders into the shared `~/.cache/fontconfig` ([fontconfig#565](https://gitlab.freedesktop.org/fontconfig/fontconfig/-/work_items/565)). Ubuntu 24.04's own fontconfig (2.15) only writes `*.cache-9`, where the same fonts have proper families.
3. The Evolution flatpak (GNOME 51 runtime, fontconfig 2.18) reads those `cache-12` files from the host via `/run/host/user-fonts-cache`.
4. Skia's `GetFamilyNames()` in WebKit goes through all fonts. On a font without a family name it loops forever, so the preview is never drawn ([WebKit 325185](https://bugs.webkit.org/show_bug.cgi?id=325185), [rhbz#2542395](https://bugzilla.redhat.com/show_bug.cgi?id=2542395)).

Deleting `~/.cache/fontconfig/*.cache-12` fixes it only until Chrome runs again. Removing `fonts-ebgaramond-extra` also works, but is not needed: LaTeX uses its own EB Garamond from TeX Live.

**Workaround:** Let Evolution see all fonts except web fonts.

1. Create the file `~/.var/app/org.gnome.Evolution/config/fontconfig-nowoff.conf` with this content:
   ```xml
   <?xml version="1.0"?>
   <!DOCTYPE fontconfig SYSTEM "urn:fontconfig:fonts.dtd">
   <fontconfig>
     <include>/etc/fonts/fonts.conf</include>
     <selectfont>
       <rejectfont>
         <glob>*.woff</glob>
         <glob>*.woff2</glob>
       </rejectfont>
     </selectfont>
   </fontconfig>
   ```

2. Make Evolution always use it, then restart Evolution:
   ```
   flatpak override --user --env=FONTCONFIG_FILE=$HOME/.var/app/org.gnome.Evolution/config/fontconfig-nowoff.conf org.gnome.Evolution
   flatpak kill org.gnome.Evolution
   ```

Check that the override is set with `flatpak override --user --show org.gnome.Evolution`.

Don't delete or move `fontconfig-nowoff.conf` while the override is set. If the file is missing, Evolution may find no fonts at all.

Forgetting to undo the override is harmless: Evolution doesn't need system WOFF web fonts, because HTML emails download their own web fonts. When a fixed WebKitGTK reaches the GNOME runtime, remove only this setting with:
```
flatpak override --user --unset-env=FONTCONFIG_FILE org.gnome.Evolution
```
Avoid `flatpak override --user --reset org.gnome.Evolution` here, as it removes *all* your user overrides for Evolution.

Do *not* use a config that only lists font directories, such as the one in the original bug report. It drops the normal rendering rules in `/etc/fonts/conf.d`, so fonts look ugly. Also, use the `*.woff` glob rather than a path such as `/run/host/fonts/woff/*`. The Chrome-written cache lists these fonts as `/usr/share/fonts/woff/...`, so a path-based rule may not match them.


## Modify the keyboard shortcuts of Gnome Evolution

List of shortcuts that I want to modify (see how to modify them below)

* `Alt-c ` focus search field, then enter to filter
* `Ctrl-j ` mark as junk
* `Ctrl-k ` mark as read
* `Ctrl-u ` mark as unread
* `1 ` mark as important
* `0 ` unmark as important

How to modify:

https://defkey.com/evolution-linux-shortcuts

https://askubuntu.com/questions/1125058/how-to-change-evolutions-keyboard-shortcuts

1. Make sure that Evolution is not running.

2. Open the file ~/.config/evolution/accels with a text editor

3. Find the line for the command you want to edit, for example Reply to All which looks like:
; (gtk_accel_path "<Actions>/mail/mail-reply-all" "<Primary><Shift>r").

4. Here the spaces are only for indentation, but the semicolon at the beginning of the line comments-out the line.

5. Remove the semicolon and make your change so that line might look now like, for example: 
```
(gtk_accel_path "<Actions>/mail/mail-reply-all" "<Super>r")
```
6. Make sure you save, and then close the file in your text editor.

7. Now, re-open Evolution and you should see that the keyboard shortcut for Message->Reply to All has changed.

My mods are here https://github.com/bjornregnell/ubuntu-tweaks/raw/master/evolution-email-client/accels 


## DEPRECATED: Old settings for EWS:

See old settings from when we self-hosted EWS [here](https://github.com/bjornregnell/ubuntu-tweaks/tree/master/evolution-email-client/old-outdated-by-office365-swap).


