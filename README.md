# Wristfield updates

Downloads of **Wristfield**, a farm game for Wear OS watches (Wear OS 3 or newer).

**[Download the newest version](https://github.com/Klaasvdb/Wristfield-updates/releases/latest/download/wristfield.apk)**

## Do you have Wristfield 2 from this page?

Then you're set. In the game: pull down your **backpack → Settings → Check for update**. Your farm stays. The first time, your
watch asks whether Wristfield may install apps: allow it.

## First time, or coming from an older Wristfield

You do this once, with a computer. **An older Wristfield has to go first, and its farm goes with it.** Wristfield 2 is a new
game with a new story, so you start over.

1. **On the computer:** download `wristfield.apk` with the link above, and Google's
   [platform tools](https://developer.android.com/tools/releases/platform-tools) (they contain `adb`). Unzip the tools, put
   the APK in the same folder and open a terminal there. On Windows (PowerShell) type `.\adb` where it says `adb`.
2. **On the watch:** Settings → About → Versions (or Software information), and tap **Build number** seven times. Now there
   are **Developer options** in Settings. Turn on **ADB debugging** and **Wireless debugging** there. Watch and computer have
   to be on the same wifi.
3. **Pair them.** On the watch: Wireless debugging → **Pair new device**. It shows an address and a code:
   ```
   adb pair ADDRESS:PORT
   ```
   Type the code when it asks for it.
4. **Connect.** Go back one screen: Wireless debugging shows another address, with another port:
   ```
   adb connect ADDRESS:PORT
   ```
5. **Remove the old game** (this deletes the old farm; skip it if you never had Wristfield):
   ```
   adb uninstall app.wristfield
   ```
6. **Install the new one:**
   ```
   adb install wristfield.apk
   ```
7. Turn Wireless debugging off again. From now on you need no computer. New versions install by themselves while the watch
   is on its charger and nobody is playing (**Settings → Auto update**), as soon as Wristfield may install apps: allow that
   when the first update asks for it. Or press **Check for update** yourself.

**If `Check for update` can't get permission** (some watches have no screen for it), run this once while connected:
```
adb shell appops set app.wristfield REQUEST_INSTALL_PACKAGES allow
```

Never uninstall the game after this: that deletes your farm. An update goes over the old version by itself.

## Art

Tiny Farm RPG asset pack by EmanuelleDev (Maeve Devs), https://emanuelledev.itch.io. The art may not be taken out of the
game, resold or redistributed.
