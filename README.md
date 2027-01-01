<p align="center"><a href="README.tr.md">Türkçe</a></p>

<h1 align="center">Feather Pedals</h1>

<p align="center"><strong>Press the pedals as much as you want.</strong><br>
Gradual throttle, brake and clutch from your keyboard and mouse, plus steering with the mouse or A/D.</p>

<p align="center"><img src="images/feather-loop-en.gif" width="680" alt="The feather in the app fills as keys are pressed: W alone gives 75% throttle; holding Z leaves the feather empty until W is pressed too, giving 35% throttle; Shift + W gives 100% throttle; Ctrl + S gives 50% brake; then the clutch at 75% and 100%"></p>

<p align="center"><a href="https://github.com/fefbrk/feather-pedals/releases/latest"><img src="images/download-en.svg" alt="Download Feather Pedals for Windows 10/11 (64-bit), free"></a></p>

https://github.com/user-attachments/assets/56cefb76-9dad-4bb1-b3c6-6b687230b137

## What does the feather show?

How far you are pressing each pedal right now.

- **Right side:** throttle
- **Left side:** brake
- **Shaft in the middle:** clutch

Each side has 100 lines, and each line is 1%. At 35% throttle, 35 lines on the right are orange. The clutch fills the shaft in white from the bottom up.

## What it does

- **Throttle and brake in steps.** W (throttle) and S (brake) press to 75%. Hold Shift for 100%, Ctrl for 50%, Z for 35%, Alt for 25% or `<` for 10%. You can change these levels and add your own keys.
- **A clutch you can set.** The middle mouse button presses the clutch fully. Side button 2 presses it as far as you choose, from 10% to 90% (75% by default). You can assign both to other keys.
- **Smooth pedals.** Throttle, brake and clutch each have their own press and release times, from 0 to 1000 ms.
- **Mouse or A/D steering.** Steer with the mouse, or switch to the A and D keys.
- **Active only in your game.** Your keys and mouse reach the virtual wheel only while the game you chose is in front.

![Keys page: throttle and brake levels, clutch settings and shortcuts](images/keys-en.png)

The app is in English and Turkish.

## Steering and pedals on top of your game

Feather Pedals can draw a steering and a pedal indicator over the game, each with its own on/off switch. On the **Steering** page, click a button to add a piece, and click it again to remove it. Show any of them together.

- **Steering indicator:** Wheel, Arc
- **Pedal indicator:** Feather, Bars

Press **Ctrl+J** to hide or show them while you drive.

![Adjust position screen with the steering and pedal indicators over a sample road](images/indicators-en.jpg)

*The Adjust position screen. The road is the app's own sample scene, not a game.*

On the same page, click **Adjust position**, then click a piece and drag it into place. Each piece has its own position and size (50–180%). Set **Wheel rotation** to the same degrees as in your game, from 180° to 1440° (900° by default). This changes only how the wheel is drawn, not how the car steers.

The indicators may not appear in exclusive fullscreen. If so, run the game in a borderless window.

## Setup

1. **Install Feather Pedals.** Download and run `FeatherPedals-Setup.exe`. You need 64-bit Windows 10 or 11. If Windows shows a warning, choose **More info → Run anyway** ([why?](#why-does-windows-say-unknown-publisher)).
2. **Install the virtual wheel.** In the app, click **Set up virtual wheel** and approve the Windows prompt. This installs vJoy, the free driver that carries your inputs to the game.
3. **Choose your game.** Open the game, then click **Choose game** in the app's bottom bar. You do this each time you start Feather Pedals.
4. **Set the game's controls.** Choose **vJoy** as the device and assign the axes and buttons below. Remove the game's own W/A/S/D driving keys.
5. **Drive.** Press **F8** to pause or resume. Pause first when you need the mouse in a game menu.

| Control | On vJoy |
| --- | --- |
| Steering | X axis |
| Throttle | RZ axis |
| Brake | RY axis |
| Clutch | RX axis |
| Gear up (left click) | Button 1 |
| Gear down (right click) | Button 2 |

## Questions

### Why does Windows say "unknown publisher"?

The Feather Pedals installer is not code-signed, so Windows may warn you when you open it. Choose **More info → Run anyway** to continue.

### What is vJoy, and why do I need it?

[vJoy](https://github.com/BrunnerInnovation/vJoy) is a separate, free driver that adds a virtual controller to Windows. Feather Pedals moves that controller, and the game reads it like a real wheel. The app downloads the official vJoy installer and checks its signature before running it. vJoy was originally created by Shaul Eizikovich ([original project](https://github.com/shauleiz/vJoy)). Feather Pedals installs the [Brunner version](https://github.com/BrunnerInnovation/vJoy), which is signed for Windows 10 and 11.

### Which games has it been tested with?

Euro Truck Simulator 2, American Truck Simulator and Assetto Corsa EVO. Other games have not been tested.

### Can I use it in online games?

It is made for single-player games. Online games and anti-cheat systems have their own rules, and some may block virtual controllers. Check your game's rules before you use it online.

### Does it change my game files?

No. It does not read or write game files.

### How do I update it?

Close your game, open **Settings** and click **Check for updates**. If there is a new version, click the same button again to install it. Your settings stay.

### How do I uninstall it?

Remove **Feather Pedals** from **Installed apps** in Windows Settings. Your settings file stays on your computer.

vJoy also stays. To remove it, uninstall **vJoy** separately from the same list. Keep it if another program uses it.

### Can I copy or share it?

Feather Pedals is free to use, but it is not open source. Please don't copy, modify or redistribute it without permission. To share it, send people the link to this page. vJoy and other third-party components have their own licenses.

---

Feather Pedals is free. If you like it, you can [buy me a coffee](https://buymeacoffee.com/fefbrk).
