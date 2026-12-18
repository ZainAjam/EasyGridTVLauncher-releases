# Easy Grid TV Launcher

**A simple, fast home screen for Android TV and Google TV: a grid of the apps you choose, sorted into
categories you name, with an app drawer, recent apps and "now playing" controls one button away.**

[**Download the latest version**](https://github.com/ZainAjam/EasyGridTVLauncher-releases/releases/latest)
· [How to install](#install) · [What it does](#what-it-does) · [Settings](#settings) · [Support](#support-the-developer)

![The home screen: streaming apps in tidy rows](screenshots/01-home.png)

> Easy Grid TV Launcher is not on Google Play. It is shared here as a signed APK, and it can update itself from
> this page.

## What it does

- **Your apps, your grid.** Put the apps you really use on the home screen, 3 to 6 tiles in a row, and nothing
  else. No ads, no recommendations, no promoted rows.
- **Categories.** Group apps under titles of your own, such as *Streaming* or *Kids*, and give each title its own
  font, colour and icon. First-time setup can sort several apps at once.
- **Folders.** Keep related apps together in a folder on the home screen, with a badge and tile colour of your
  choice.
- **App lock.** Ask for a 4-digit PIN before opening the apps you choose.
- **App drawer.** Hold Home, or press a remote button you choose, to slide in a list (or grid) of every app, to add
  it to the home screen (choosing its category), open it, rename it, pin it to the top, hide it or uninstall it. Pinned
  apps get their own **Pinned** section above the rest.
- **Every kind of app.** TV apps, phone apps, sideloaded apps and the box's own apps are all listed, and any of them
  can go on the home screen. Phone apps, and apps with no TV banner, get a tile with their icon and name on the icon's
  colour.
- **Recent apps.** Press Home twice, or a button you choose, to see the apps that are open, switch to one, or close
  one. **Close all** frees up a slow box in one press.
- **Now playing.** A button on the home screen shows what is playing in the background, and a small-window
  (picture-in-picture) video, with **Open** and **Stop**.
- **Make it yours.** Android TV, Google TV or [One UI theme](#themes), round or square tiles, your own tile pictures and names, a
  wallpaper of app colours, a solid colour, your own photo or a slideshow of a folder of pictures.
- **Back up and copy.** Save your whole setup to a file, or copy it from one TV to others on the same network.
- **Home Assistant.** Connect your own Home Assistant server, and control lights, air conditioners, switches, blinds
  and doors, locks, vacuums, fans, cameras and sensors from a side panel, with your favourites at the top. Open it
  from the home screen, or from any app with a button on your remote.
- **Camera alerts.** When a Home Assistant sensor or event happens, such as a doorbell, a camera's picture or video
  comes up in a corner of the screen, or full screen, over any app.

| Home screen with titled categories | Google TV style, rounded tiles |
|---|---|
| ![Categories with their own fonts, colours and icons](screenshots/02-categories-styled.png) | ![The Google TV style](screenshots/03-google-tv-style.png) |

| All apps | Recent apps |
|---|---|
| ![The app drawer, sliding in from the right](screenshots/04-all-apps.png) | ![Recent apps, with a small-window video and Close all](screenshots/05-recent-apps.png) |

*The apps in these pictures are stand-in demo apps made for the screenshots. The names and logos belong to their
owners, who are not connected with this launcher.*

## Install

**You need:** an Android TV or Google TV box or TV running **Android 6.0 or newer**. Easy Grid TV Launcher has been
tried on a TV box running Android 12. Other models and versions have not been tested.

1. **Get the file.** Open the [latest release](https://github.com/ZainAjam/EasyGridTVLauncher-releases/releases/latest)
   and download **`EasyGridTVLauncher-<version>.apk`**.
2. **Put it on the TV.** Any of these works:
   - Copy it to a USB drive and open it with a file manager app on the TV.
   - Open the link in a downloader app on the TV.
   - From a PC, with the TV's network debugging on:
     ```powershell
     adb connect <tv-address>:5555
     adb install EasyGridTVLauncher-<version>.apk
     ```
3. **Allow the install** when Android asks about "unknown sources" or "install unknown apps" for the app you
   opened the file with.
4. **Open Easy Grid TV Launcher** from your apps. It starts with a short setup.

The APK is signed with the author's own key and is the same one the launcher updates itself with. Your TV or Play
Protect may warn that the app is not from the Play Store. Check the file's name and where it came from, then continue
only if you trust it.

### Updating

In **Launcher settings → About → Check for updates**, the launcher asks this page whether there is a newer
release. It looks only when you press the button. If there is one, it shows the version and what is new, and
**Download and install** hands the file to Android, which asks before installing. From Android 8 you first allow
Easy Grid TV Launcher to install apps. It uses that only for its own updates.

## First-time setup

On first launch you can restore a backup, or set up as new in five steps:

1. **Theme:** Android TV, Google TV or One UI (see [Themes](#themes)). You can change it any time.
2. **Permissions:** each is optional, and only switches on the feature it names:
   - **Debugging access** lets the launcher list and close recent apps, show the picture-in-picture button, and
     make itself the TV's default home screen. It connects only to your own TV (`127.0.0.1`), never to anything
     else. You turn on **network debugging** in Android's Developer options, then tick **Always allow** when the
     TV asks.
   - **Notification access** lets the **Now playing** button see what is playing. It reads media controls only,
     never your notifications.
   - **Accessibility permission** lets the launcher notice a held Home button, a double press of Home, and the remote
     buttons you choose, and lets **App lock** ask for its PIN everywhere. Nothing on the screen is read. Skip it if
     you use none of these.
3. **Remote control:** should the launcher act on your remote to open Recent apps, the app drawer and smart home
   panels? **Yes** turns on **Hold Home** for the app drawer and **Press Home twice** for Recent apps, keeping any
   button you had already chosen. **No** turns all of the launcher's remote buttons off, for a box that another app,
   such as a button remapper, already manages.
4. **Categories:** optional. Tick several apps at once, then put them in a category (new or existing), in none, or
   keep them off the home screen. Apps kept off it stay in the app drawer.
5. **Default launcher:** make it your home screen now, or keep the current one for the time being.

Anything you skip can be done later in **Launcher settings**, and **Run setup again** goes through it once more.

### Making it your home screen

Most TV boxes keep their own home screen no matter what, so **Make default launcher** (Launcher settings →
Default and Permissions) asks Android to switch off the box's own Android TV / Google TV home screens and use this one. It shows
exactly what it will turn off, and asks first. It needs debugging access.

> **Switch it off before you uninstall the launcher.** Otherwise the box may be left with no home screen. If that
> happens, from a PC turn the original back on:
> ```powershell
> adb connect <tv-address>:5555
> adb shell pm enable com.google.android.tvlauncher
> adb shell pm enable com.google.android.apps.tv.launcherx
> adb shell pm enable com.google.android.tungsten.setupwraith
> ```
> (Only the ones your box had will exist. The launcher lists what it turned off before it does it.)

## Using it

| Remote | Does |
|---|---|
| **Home** | Home screen |
| **Hold Home** | App drawer, sliding in from the right |
| **Press Home twice** | Recent apps |
| **OK** on the gear button | **Launcher settings** or **System settings** |
| **Hold OK** (or Menu, Info) on a home tile | A menu: **Move**, **Add to category**, **Add to folder**, **Edit tile**, **Remove from home screen**, **App info** |
| **Hold OK** on an app in All apps | **Add to home screen** (asking which category first), **Pin to top of All apps**, **Edit tile**, **Hide from All apps**, **App info**, **Uninstall** |
| **Up** on a recent app | Closes it |
| **Back** | Closes the drawer; on the home screen, selects the first tile |

### Remote control buttons

The **App drawer**, **Recent apps** and **Home Assistant** (under **Smart home**, once connected) each have a
**Remote control button** setting in **Launcher settings**, and they work alike:

- **Off**; or **Hold Home** for the app drawer and **Press Home twice** for Recent apps; or **another button** of your
  remote.
- For another button, press it when asked, then choose a **single press**, or a **long press** so that a short press
  keeps doing what it did (a few apps act the moment a button goes down, and still will).
- A button opens one thing only. Home, Back, the arrows, OK, power and volume can't be chosen, and if nothing happens
  when you press another, your box keeps that button for itself.

They need the Accessibility permission, which is asked for when you turn one on. **If another button remapper, such as
tvQuickActions, Button Remapper or Button Mapper, already manages your box through Accessibility, leave them off.**

Boxes whose remote cannot hold or double-press Home can use a button remapper (such as tvQuickActions) to open the
launcher's screens instead. They are called **Easy Grid TV Launcher**, **Launcher settings**, **All apps** and
**Recent apps**. If you set a remapper up before version 1.7.4, choose its **All apps** and **Recent apps** actions
again: their activities are now `.AppsDrawerActivity` and `.RecentAppsActivity`.

### Moving tiles and categories

On a home tile choose **Move**. The tile you are moving keeps its colour and grows a little, while everything else
goes grey, so it is clear what is being moved. Use the arrows and watch it trade places with its neighbour. **OK**
saves, **Back** cancels. To move a whole category, go left from the first tile in it, choose the move (arrows)
button by its title, and press Up or Down.

### Folders

Hold OK on a home tile and choose **Add to folder** to start a folder or add to one. The folder's tile shows the first
icons in it and its name, and **OK** opens it.

- **Hold OK on the folder:** add or remove apps, rename, move, put it in a category, or delete it. Deleting a folder
  keeps its apps on the home screen.
- **Hold OK on an app inside:** **Move** it with the arrows (**OK** saves, **Back** cancels), or remove it from the
  folder.
- **Launcher settings → Home screen → Folders** sets the folder badge, or none, and the folder tile colour.

### App lock

**Launcher settings → App lock** asks for a 4-digit PIN before opening the apps you choose, from the home
screen, All apps and Recent apps. **Ask everywhere else**, as by voice or from another app, is optional and needs the
Accessibility permission. You can be asked each time, or again only after the TV sleeps.

> **Remember the PIN.** A forgotten one can only be removed by clearing the launcher's data in Android's settings,
> which also removes every other launcher setting.

It keeps others at the remote out of an app, but it is not a security boundary: whoever can change Android's settings
can get round it.

### Categories

Hold OK on a tile and choose **Add to category**, or manage them in **Launcher settings → Home screen → Categories**. A tile already in a category has **Move to another category** instead: pick another one, make a new one,
or choose **No category**. In lists like this, rows that do something have an icon and a colour of their own, so they
aren't mistaken for your category names.

Each category can be renamed, restyled (font, size, bold, italic, colour and icon, with icons for
entertainment, video, photos, cloud, shopping, privacy, tools, system tweaks and more), moved up or down, or
deleted. Deleting a category keeps its apps.

### Recent apps and Now playing

**Recent apps** lists apps that are playing, apps with an open screen, and other apps still running. An app Android
has put to sleep shows greyed out, and you choose whether such apps look the same, greyed, or are left out. Press
OK to open one, Up to close it, or **Close all**.

On the home screen, the **Now playing** button (three moving bars) and the **picture-in-picture** button appear
at the top left while something is playing. They open a card with the artwork, title, **Open** and **Stop**.
**Exclude from Recent apps** protects the apps you never want closed from the launcher.

### Home Assistant

If you run a [Home Assistant](https://www.home-assistant.io/) server on your home network, the launcher can show a
panel for the devices you choose, and control them. It talks only to your server, with an access token that you make.

**Connect it.** In Home Assistant, open your profile, then **Security**, and create a **long-lived access token**. On
the TV, open **Launcher settings → Smart home → Home Assistant → Connect to Home Assistant**. Give the server's
address, such as `http://192.168.1.20:8123` (without a port, 8123 is used), and then the token. The token is long, so
the phone keyboard of the Google TV remote app helps. A server at an `https://` address with its own certificate is not
supported.

**Choose the devices.** **Devices on the panel** lists the kinds of device, such as lights or climate. Open one, and
tick the devices to show, using **Search** to find them by part of a name. **Refresh devices** reads everything from
Home Assistant again, and takes off the panel anything it no longer has.

**The panel.** A smart home button at the top of the home screen, a house unless you give it the Home Assistant icon,
opens a side panel in the chosen look. Until Home Assistant is connected, the button asks whether you want to set up
your smart home, and takes you to its settings. The panel has a small button for each kind of device, ending with a silver **Settings** button, and your favourites
below.

| On the panel | Does |
|---|---|
| **OK** on a device that only turns on and off | Switches it |
| **OK** on a device with more to it | Opens a popup of its controls (see below). One with an on and off button opens with it selected |
| **Left** and **Right** on a light or thermostat | Dims or brightens it, or changes the temperature |
| **OK** on a camera | Shows its picture, renewed every couple of seconds |
| **Hold OK** on a device | **Set as favourite** or remove it, **Rename**, and **Move** (in the favourites) |
| **Hold OK** on a kind-of-device button | **Edit title**, **Colour**, **Move** along the row, and reset |
| **OK** on a kind-of-device button | Lists its devices; **Back** returns |
| **OK** on the **Settings** button | Opens Home Assistant's settings over the panel; **Back** returns |

**Device popups.**

- **Air conditioners** have a large temperature dial with **−** and **+** under it, tiles for the mode, and rows for
  fan, swing and preset. The popup widens to fit them.
- **Vacuums** have a battery dial, buttons to start or pause, stop, dock, clean a spot and locate, and the fan speed.
  Only what your vacuum supports is shown.
- **Lights** have a brightness dial, thick bars for brightness and white (**Left** and **Right** move them), colours
  and effects.
- **Fans, blinds and doors** have sliders and buttons for speed, direction, position and more.

A light, switch, fan, air conditioner or vacuum shows a solid picture while it is on or working, and a dimmer
outline when it is not. Sensors are shown but not switched, and unlocking a lock asks first. A lock that is unlocked
shows an open padlock.

**Locks that need a code.** If Home Assistant asks for a code to unlock a lock, the launcher asks on a number pad and
sends what you type. If the lock has not opened a few seconds later, it tells you the code may be wrong, with **Try
again**. Closing a lock needs no code from you.

**Remote lock codes.** So that no one watching the TV sees your digits, **Launcher settings → Smart home → Home
Assistant → Remote lock codes** lets you record a run of 4 to 12 remote buttons, twice, and tie it to a lock's code.
Press the same buttons later and the lock opens, showing only dots. After two wrong tries the number pad takes over.
These codes are kept sealed on the TV, and are never in a backup or copied to other TVs.

**Camera alerts.** In **Launcher settings → Smart home → Home Assistant → Camera alerts**, pair a camera with a binary
sensor (when it turns on or off) or an event. When it happens, the camera shows in a corner of the screen over any app,
or full screen. For each alert you choose:

- a **name**, and whether the **title** shows on the picture (hidden to begin with);
- a **picture** or **video** (video to begin with);
- the **size**: Small, Medium, Large (to begin with), Huge or Full screen;
- the **corner**: bottom right to begin with;
- how long it shows: 10, 20 (to begin with), 30 or 60 seconds;
- whether to **pause** what is playing (it keeps playing to begin with).

**Try it now** shows an alert at once. The launcher asks Home Assistant for the chosen sensors every 2 seconds, only
while the TV is on, so a sensor that turns on and off again within that time can be missed.

Alerts need Android's **Display over other apps** permission for the launcher. Making an alert asks for it at the
end, with **Allow**, so that it is not missed. It is given through the launcher's own debugging if that is approved,
and otherwise Android's screen for it opens. Until it is given, the alert's page and the Camera alerts row say it
will not show yet. If the launcher's Home button permission (the Accessibility service) is already on, that draws
the alerts instead and needs nothing extra.

Alerts are part of a backup and can be copied to other TVs, and hold only names and choices.

**A button on your remote.** In **Launcher settings → Smart home → Home Assistant → Remote control button**, choose a
button, and it opens the panel over any app; pressing it again closes the panel. See
[Remote control buttons](#remote-control-buttons).

**The home screen button.** It shows from the start, whether or not a smart home is connected. In **Launcher
settings → Status bar → Smart home icon** you can hide it, or give it a plain house or the Home Assistant
icon. A button remapper can also open the panel, as the activity
`com.zainajam.easygridtvlauncher/.HomeAssistantActivity`, listed as **Home Assistant**.

*Home Assistant and its logo are trademarks of the Open Home Foundation. Easy Grid TV Launcher is not made by or
affiliated with Home Assistant or the Open Home Foundation.*

**Backups and other TVs.** A backup keeps the server's address, the chosen devices, favourites, names and button
settings (the remote control button and the home screen button included), but never the access token, so after restoring you enter the token again. Copying to other TVs can send the
token too, over the paired connection.

### Your own names and pictures

**Edit tile** gives any app a name and tile picture of your own. The launcher has its own picture chooser for
boxes without a file picker. It also does for your wallpaper photo.

## Settings

Press OK on the **gear** button, then **Launcher settings**.

| Page | What is in it |
|---|---|
| **Look** | Launcher Theme (Android TV, Google TV or One UI) · Tile corners · Tile border colour |
| **Home screen** | Tiles per row · App names · Focus effect (border or glow) · Name on icon tiles · Spacing · Categories · Folders · Wallpaper (app colours, a colour, a photo or a folder slideshow) and dimming |
| **Status bar** | When scrolling (stays at the top with an adjustable shade, or scrolls with the tiles) · Smart home icon · Network icon · Settings icon · Clock |
| **App drawer** | Remote control button · Layout (list or grid) · Panel width · Tiles and icons, and their size · Hidden apps |
| **Recent apps** | Remote control button · Exclude from Recent apps · Inactive apps |
| **App lock** | PIN · Locked apps · where to ask · Ask again |
| **Smart home** | Home Assistant: connect · remote control button · devices on the panel · refresh devices · disconnect |
| **Batch settings** | Back up and restore · Copy between TVs · Run setup again |
| **Default and Permissions** | Make default launcher · Debugging access · Notification access · Accessibility permission. The row says **Needs attention** when one is missing |
| **About** | About (features and what is new) · Support the developer · Check for updates |

Every setting has its own icon, and a row with an arrow opens a page. **Back** or **Left** returns to the row that opened it.

![Launcher settings: General and Home screen](screenshots/06-settings-general.png)

| App drawer and Recent apps | Advanced and Permissions |
|---|---|
| ![App drawer and recent apps settings](screenshots/07-settings-drawer-recent.png) | ![Advanced settings and permissions](screenshots/08-settings-advanced-permissions.png) |

### Themes

**Launcher Theme**, under **Look**, changes the look of every screen of the launcher, including its menus and questions.

| Theme | Looks like | Font |
|---|---|---|
| **Android TV** (to begin with) | Flat panels down the right of the screen | Your TV's own |
| **Google TV** | Navy surfaces, rounded cards, and settings that fill the screen | Google Sans |
| **One UI** | Black screens, large titles, rows grouped in rounded blocks, and menus along the bottom | Hind |

- Android 6 and 7 show every theme in the TV's own font. So do letters a theme's font lacks: Hind has Latin letters
  only.
- One UI follows the dark mode of Samsung's
  [One UI design guidelines](https://developer.samsung.com/one-ui/index.html). Samsung's own fonts are not included.
- Google Sans, and Hind by Indian Type Foundry, are used under the
  [SIL Open Font License](https://openfontlicense.org); their licences are inside the app.
- Neither Google nor Samsung makes or endorses this launcher.

### Backup, restore and copying to other TVs

- **Back up** saves the settings you tick (your home screen, categories, looks, wallpaper, tile names and pictures
  and more) to a file in `Download/EasyGridTVLauncher/`. **Restore a backup** lists what the file holds and puts
  back the ones you tick, for example on a new box. The backup holds no passwords or keys.
- **Send a backup from a PC.** With network debugging on, a backup file can be sent to the TV with `adb`, and the TV
  restores it at once, asking nothing. The Home Assistant part of a backup has an empty `"token"` line, which you can
  fill in by hand if you want the token restored too. The steps are in the release notes.
- **Copy between TVs** sends chosen settings from one TV running Easy Grid TV Launcher to others on the same
  network. You pair TVs once with a 6-digit code. Each receiving TV chooses whether to **ask each time** or
  **always allow** a sending TV, and the **Paired TVs** list shows what each TV has allowed, which version of the launcher it has, and whether it
  can take the settings you are sending.

## Privacy

- No account, no ads, no tracking, no analytics.
- The launcher uses the network only to talk to **your own TV** (for recent apps and the default launcher), to **other
  TVs you pair** on your home network, to **your own Home Assistant server** if you connect one, and to **GitHub when
  you press Check for updates**.
- The Home Assistant access token is kept on the TV, sealed with a key in the TV's key store. It is not in a backup,
  and it goes to another TV only if you choose to copy it to one you have paired. A backup leaves its token line empty unless you fill it in yourself.
- It never reads your notifications and never reads what is on the screen. Only while **App lock** is set to ask
  everywhere else is it told which app comes to the front.
- Everything it knows about your setup stays on the TV, apart from backups you make yourself.

## Questions and problems

- **Recent apps says network debugging is off.** In Android's *Settings → Device Preferences → About*, press
  *Build* seven times to unlock **Developer options**, then turn on **Network debugging** (or *ADB debugging* over
  the network) and open Recent apps again. Boxes that offer only *Wireless debugging* with a pairing code and no
  plain network debugging are not supported.
- **Hold Home, double-press Home or a chosen button does nothing.** Turn on the **Accessibility permission**, and check
  the **Remote control button** under *App drawer*, *Recent apps* or *Home Assistant*. If another app already manages
  your remote, let that one do the job and leave the launcher's settings off.
- **My box asks me to choose a home screen.** You have not used **Make default launcher** yet, or another launcher is
  also installed.
- **An update will not install.** The TV must allow installs from the app. The new file must also be signed with the
  same key as the one you have.
- **Something else.** Open an issue on this page's **Issues** tab and say which TV or box and which Android version
  you have.

## Support the developer

Easy Grid TV Launcher is free. If you enjoy it, you can support its developer:

- [Ko-fi](https://ko-fi.com/zainajam)
- [GitHub Sponsors](https://github.com/sponsors/ZainAjam)
- [PayPal](https://paypal.me/zainajam)

In the launcher, **Launcher settings → About → Support the developer** shows each one with a code to scan with
your phone. No payment goes through the launcher.

## Version history

See the [releases page](https://github.com/ZainAjam/EasyGridTVLauncher-releases/releases) for what changed in
each version. The same list is in the app, under **About → About**.
