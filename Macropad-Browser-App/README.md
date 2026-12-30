# ArmourGrade Macropad Browser App 1.0

Set up your ArmourGrade MP-01 macropad in the browser, without programming and without installing a program. Click a key, choose what it should do, press **Save to macropad**. After that the macropad works on its own, also when the app is closed.

![The app with a few programs in the main menu](images/main-menu.png)

### [⬇ Download the Browser App 1.0 (ZIP)](https://github.com/ArmourGrade/MacroPad-Mechanical-Keyboard/raw/main/Macropad-Browser-App/ArmourGrade-Macropad-Browser-App-1.0.zip)

The ZIP has the app **and** the firmware for the macropad.

> **This is the browser app.** It is one page that you open in Microsoft Edge or Google Chrome. A separate Windows app is in the works and will get its own folder.

## What makes it special

| Pomodoro timer on the LED strip | Your own screen savers |
|---|---|
| [![The timer while it runs](images/timer.png)](#timer) | [![The Screen savers page](images/screen-savers.png)](#screen-savers) |
| Work 25, 50 or 90 minutes, or your own time, then take a pause. The strip gets shorter and goes from green to red. It runs in the macropad, so the app can be closed. | 11 animations are built in. Add your own from any GIF, picture or video. |
| **A screen that tells you what every key does** | **99 ready-made layers** |
| [![The main menu with a program on each key](images/main-menu.png)](#how-the-macropad-works) | [![The Library](images/library.png)](#library) |
| The main menu has a key for each of your programs. Inside a program, the screen shows a word for each key. | For SolidWorks, KiCad, Altium, Fusion 360, Excel, Photoshop, OBS, YouTube and more. Add them with one click and change what you like. |

- **[Clock and weather](#screen-savers)** on the small screen, for your city.
- **[LED strip as a volume meter](#how-the-macropad-works):** turn the bottom knob and see how loud it is.
- **[A colour for every key](#keys-page-change-what-a-key-does)**, and smooth light effects.
- **[More than shortcuts](#keys-page-change-what-a-key-does):** one key can type a whole message, open a website or program, or do several steps in a row.
- **[A bottom knob that changes with the layer](#keys-page-change-what-a-key-does):** volume in one, track width in KiCad in another.
- **[Share your layers](#keep-a-copy-and-share)** as small files, and import those of others.
- **Works without the app:** everything you save is in the macropad itself.

## Is this QMK or VIA?

**The firmware is QMK, without VIA.** You set it up with this app, not with the VIA app.

| Firmware | Made with | Set it up with |
|---|---|---|
| **This folder:** `macropad-firmware.uf2` | QMK | **ArmourGrade Macropad Browser App** |
| [`Firmware/armourgrade_via.zip`](../Firmware/armourgrade_via.zip) (older) | QMK with VIA switched on | The VIA app |
| [`Firmware/armourgrade.zip`](../Firmware/armourgrade.zip) (older) | QMK | By changing the code |

The macropad holds one firmware at a time. The Browser App does not work with the two older ones, and VIA does not work with this one. You can change from one to another by installing it the same way as in step 2 below.

## Contents

- [What makes it special](#what-makes-it-special)
- [Is this QMK or VIA?](#is-this-qmk-or-via)
- [What you need](#what-you-need)
- [First-time setup](#first-time-setup)
- [How the macropad works](#how-the-macropad-works)
- [Keys page: change what a key does](#keys-page-change-what-a-key-does)
- [Library](#library)
- [Screen savers](#screen-savers)
- [Timer](#timer)
- [Settings](#settings)
- [Keep a copy and share](#keep-a-copy-and-share)
- [Update the firmware later](#update-the-firmware-later)
- [If something does not work](#if-something-does-not-work)
- [Good to know](#good-to-know)
- [Source code and licences](#source-code-and-licences)

## What you need

- An assembled MP-01 macropad with a **SparkFun Pro Micro RP2040** (the red board). This firmware is made for that board and its 16 MB of memory. It does not work on ATmega32U4 boards.
- A **USB-C data cable**. Some cables only charge, and those will not work.
- A computer with **Microsoft Edge** or **Google Chrome**. Firefox and Safari can't talk to a macropad. The ready-made shortcuts are made for Windows.

## First-time setup

You do steps 1 and 2 only once.

### Step 1: Download and unpack

1. Download the [ZIP file](https://github.com/ArmourGrade/MacroPad-Mechanical-Keyboard/raw/main/Macropad-Browser-App/ArmourGrade-Macropad-Browser-App-1.0.zip).
2. In File Explorer, right-click it and choose **Extract All**. Don't work inside the ZIP.
3. Keep the unpacked folder somewhere permanent, such as Documents. These are the files that matter:

| File | What it is |
|---|---|
| `ArmourGrade Macropad Browser App.html` | The app |
| `macropad-firmware.uf2` | The firmware, the software inside the macropad |
| `kicad-macropad.hotkeys` | Only for KiCad, see [Good to know](#good-to-know) |

### Step 2: Put the firmware on the SparkFun board

The red board has two very small buttons, one on each side of the small connector at the end away from the USB port. They have no names on the board, so use this picture:

<img src="images/board-buttons.png" alt="With the USB connector up, BOOT is the button at the bottom left and RESET is the one at the bottom right" width="560">

1. Connect the macropad to the computer with the USB cable.
2. **Hold down BOOT**, and keep holding it.
3. **Press RESET once** and let it go.
4. **Let go of BOOT.**
5. A new drive called **RPI-RP2** appears in File Explorer, like a USB stick.
6. Drag **`macropad-firmware.uf2`** onto that drive and wait until it is copied.
7. The drive disappears by itself and the macropad starts. That is how it should be. Windows may say that the drive was removed, and you can ignore that.

The small screen now shows **No programs yet. Add them in the macropad app.** Your macropad is ready for the app.

**Is it hard to reach both buttons?** Unplug the cable, hold down BOOT, plug the cable in, then let go of BOOT. The RPI-RP2 drive appears too.

**No RPI-RP2 drive?** Try again, holding BOOT a little longer. If that doesn't help, try another USB port and another cable.

> Installing this firmware replaces the firmware that is on the board now.

### Step 3: Open the app and connect

1. Double-click **`ArmourGrade Macropad Browser App.html`**. If it opens in another browser, right-click it, choose **Open with**, then Microsoft Edge or Google Chrome.

   ![The app when you open it for the first time](images/first-start.png)

2. Press **Connect…** at the top right.
3. The browser shows a small list. Choose **ARMOUR-MACRO** and press **Connect** there.
4. The dot at the top turns green and says **Macropad connected**.

   ![The app with the macropad connected](images/connected.png)

If the list is empty, press Cancel. The app then explains what to do, and **Install firmware** shows the steps from above again.

| | |
|---|---|
| ![The Connect window](images/connect.png) | ![The Install firmware window](images/install-firmware.png) |

The app may ask **Is this your keyboard?** Choose the keyboard language that Windows uses. With the wrong one, typed text and some shortcuts come out wrong.

### Step 4: Add your first program

1. Press **Add software**.
2. Choose a ready-made program, for example KiCad, Excel or YouTube. Its keys are filled in for you. You can also type a title of your own at the top and press **Add** to start with empty keys.

   ![Choosing a program](images/add-software.png)

3. Repeat this for the other programs you use. Each one gets a key in the main menu.
4. Press **Save to macropad** at the top right.

   ![The app after saving](images/saved.png)

**That's it.** Press a key on the macropad to open a program, then try its keys. You can close the app.

> Nothing changes on the macropad until you press **Save to macropad** (or Ctrl + S). Only the two brightness settings and the timer work at once.

## How the macropad works

Three words are used everywhere:

- **Main menu:** the first screen. Each key opens one of your programs.
- **Software:** a program in the main menu, for example KiCad. It can have up to 16 layers.
- **Layer:** one set of 12 keys. KiCad, for example, has one for the board and another for the schematic.

| On the macropad | In the main menu | In a layer |
|---|---|---|
| **12 keys** | Open that software | Do their function |
| **Top knob, turn** | Next 12 software, if you have more than 12 | Next or previous layer of this software |
| **Top knob, push** | Back to where you were | Open the main menu |
| **Bottom knob** | Volume, unless you change it | What you choose for that layer |
| **LED strip** | White, shows the volume | Colour of the layer, shows the volume |
| **Screen** | Names of your software | A word for each key, in the same places as the keys |

After a while without use the screen saver starts, and then the screen goes dark to protect it. The first press or turn after that **only wakes the macropad**. The next one does its function.

## Keys page: change what a key does

Click a software on the left, then one of its layers. The picture shows its 12 keys, and the right side shows what they do.

![A layer with all its functions](images/layer.png)

Click a key to change it:

![A key and what it does](images/key.png)

1. **Short word on the screen:** up to 7 letters.
2. **Colour of this key:** the same as the layer, or its own.
3. **What the key does:** choose one of these.

| Choice | What the key does |
|---|---|
| **Shortcut** | Presses one key or several together, such as Ctrl + C. Press **Record** and then the keys, or choose them with the buttons. For Ctrl + W, T and N use the buttons, because the browser uses these itself |
| **Type a sentence** | Types a text for you, also one of several lines |
| **Library** | A ready-made function with its word |
| **Open** | Opens a website, folder or program. The macropad presses Win + R and types it |
| **Several steps** | Does several things in a row: keys, waits, texts, and a jump to another layer |
| **Macropad** | A function of the macropad itself: main menu, next layer, lights, screen brightness, clock, timer |
| **Nothing** | The key does nothing |

4. Press **OK** to go to the next key, and **Save to macropad** when you are done.

| Type a sentence | Several steps |
|---|---|
| ![Type a sentence](images/type-a-sentence.png) | ![Several steps](images/several-steps.png) |

> Don't put passwords on a key. Anyone who presses the key types them, and they are readable in the files you save.

**The bottom knob** can do something different on each layer. Click it in the picture, then choose **Volume** or **Screen brightness**, or your own functions for turning left, turning right and pushing.

![The bottom knob](images/bottom-knob.png)

**More on this page**

- Drag a key onto another one to swap them. This works in the main menu too.
- Drag software or layers in the list on the left to change their order.
- **Add a layer** gives a software another set of 12 keys.
- Click a layer to change its name and colour, copy it, or remove it.
- The arrows at the top undo and redo.
- Rest the mouse on something for two seconds to see what it does.

## Library

The Library has 99 ready-made layers for 23 programs and groups:

Altium, Browser, ChatGPT, Claude, CorelDRAW, DaVinci Resolve, Edit, Excel, FL Studio, FreeCAD, Fusion 360, KiCad, Lights, Mathcad, Media, Micro-Cap, OBS, Photoshop, SolidCraft, SolidWorks, Teams, VS Code and YouTube.

![The Library with the SolidWorks layers](images/library.png)

- **Software:** open a program and click a layer to see every key. **Add to macropad** takes one layer, the button above the list takes all of them.
- **Functions:** single functions. Click one, press **Put on a key**, then click the key that should get it.
- **My software:** everything you saved yourself with **Save to Library** on the Keys page.

![Single functions in the Library](images/library-functions.png)

**Read the note above the keys** if a layer has one. OBS has no shortcuts of its own, so you assign them once in OBS. Some SolidWorks and Fusion 360 layers also need shortcuts that you set in the program first.

## Screen savers

Choose what the small screen plays when you are not using the macropad. When it starts is in Settings, under **Go to sleep after**.

![The Screen savers page](images/screen-savers.png)

1. Click a picture, then **Use on macropad**. **Play on the macropad now** shows it right away.
2. Press **Save to macropad**.

**What plays** can also be all of them in turn, or nothing.

**Add your own:** press **+ Add screen saver** and choose a GIF, picture or video. The app turns it into black and white. Set the size and the light until it looks good, then press **Add** and **Save to macropad**. Up to one minute is used.

![Adding your own screen saver](images/add-screen-saver.png)

**Clock and weather:** click it, type your city, press **Search** and choose it. The macropad gets the time and the weather from the app, so keep the app open for fresh weather. Without the app the clock runs on, and the weather disappears after 6 hours. After the cable was out, open the app once to set the clock.

![Clock and weather](images/clock-weather.png)

## Timer

A Pomodoro-style timer: work for a while, then take a pause. The LED strip shows how much time is left.

![The timer while it runs](images/timer.png)

1. Choose 25, 50 or 90 minutes of work with a matching pause, or **My own**.
2. Press **Start**. The timer runs in the macropad, so you can close the app.

- **Work:** the strip starts full and green, gets shorter, and turns orange and then red.
- **Work is over:** the strip flashes red for 10 seconds, then the pause starts by itself.
- **Pause is over:** the strip flashes green and stays green until you press a key. That press only starts the next round.

**Put on a key** gives the timer a key on the macropad. Press it to start or hold, and keep it down for about a second to stop.

## Settings

![The Settings page](images/settings.png)

| Setting | What it does |
|---|---|
| **Screen brightness** | 10 to 100%. Darker is kinder to the screen |
| **Backlight** | How bright the keys and the LED strip are, together |
| **Go to sleep after** | When the screen saver starts |
| **Windows keyboard language** | Has to be the same as in Windows |
| **Profile file** | Saves everything as a file, or opens one |
| **Firmware** | Shows the version and installs the firmware |
| **Start over** | Empties the main menu. The Library stays, and the macropad changes only when you save |

## Keep a copy and share

- **Everything:** Settings, **Save as a file**. Your layers are in the macropad, but your own Library is only in this browser on this computer. Make a copy before you clear the browser data or change computers. **Open a file** brings it back. Screen savers that you added are not in this file. Save each one on the Screen savers page.
- **One layer or one software:** **Export** on its page makes a small file for someone else.
- **From someone else:** Library, **Import layer**. The app shows what every key does before it adds anything. Look at keys that type a text or open something if you don't know who made the file.

## Update the firmware later

When there is a new version, download the new ZIP and open the new app. If your macropad needs it, the app shows **Update macropad…**

1. Save your work with Settings, **Save as a file**, to be safe.
2. Press **Update macropad…**, or Settings, **Install again**, then **Start**. No buttons on the red board are needed.

   ![The update window](images/update.png)

3. The macropad appears as the **RPI-RP2** drive. Drag the new `macropad-firmware.uf2` onto it.
4. Press **Connect**. Your layers and settings stay as they are.

If you change your mind before copying the file, unplug the cable and plug it in again. The macropad then works as before.

## If something does not work

| Problem | What to do |
|---|---|
| The RPI-RP2 drive does not appear | Check that you hold **BOOT** and only press **RESET** once, not the other way round. Try another USB port, without a hub, and another cable |
| The list is empty when you press Connect | The firmware is not on the macropad yet. Do [step 2](#step-2-put-the-firmware-on-the-sparkfun-board) |
| "Open this page in Edge or Chrome" | You opened the app in another browser |
| ARMOUR-MACRO is in the list, but it does not connect | The macropad may still have the older firmware or the VIA one. Do [step 2](#step-2-put-the-firmware-on-the-sparkfun-board). Also close other programs and pages that use the macropad |
| "The macropad does not answer" | Unplug it, plug it in again and press Connect |
| Typed text has wrong letters | Settings, **Windows keyboard language** |
| A key does nothing | The program has to be the window in front. Check that you are in the right layer, and that you pressed **Save to macropad** |
| The first press does nothing | The macropad was asleep. The first press only wakes it |
| The strip shows the wrong volume | It counts the turns of the knob and can't read the volume of Windows. Turn the volume all the way down once |
| The lights are weak or the macropad restarts | Set **Backlight** to 50% or lower, and use a USB port of the computer itself |
| My Library is empty | It is kept by one browser on one computer. Open your profile file in Settings |

Still stuck? [Open an issue](https://github.com/ArmourGrade/MacroPad-Mechanical-Keyboard/issues) and write what you did and what you saw.

## Good to know

- **Internet:** the app works without it. Only the weather uses it, and then the name of your city goes to [Open-Meteo.com](https://open-meteo.com). The app sends nothing else.
- **Room:** 48 software, 16 layers in one software, and 128 layers together.
- **KiCad:** the keys TOP, BOTTOM, LEFT, RIGHT, GAP H and GAP V of the layer *Align and route* need shortcuts that KiCad does not have by itself. Import `kicad-macropad.hotkeys` once in KiCad's hotkey preferences.
- **Shortcuts** can differ between versions and languages of a program. If one is different for you, click the key and change it.

## Source code and licences

- **Firmware:** made with [QMK](https://qmk.fm), licence GPL-2.0-or-later. The full source of version 1.0 is in [`firmware-source`](firmware-source), with build steps in its readme.
- **Font in the app:** Barlow, SIL Open Font License. The licence is in the ZIP.
- **Weather data:** [Open-Meteo.com](https://open-meteo.com), CC BY 4.0.
- **Board pictures and buttons:** checked with SparkFun's [hookup guide](https://learn.sparkfun.com/tutorials/pro-micro-rp2040-hookup-guide/all) and board files.

The pictures of the app were made with a simulated macropad.
