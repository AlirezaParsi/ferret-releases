<p align="center"><a href="../../releases/latest"><img src="art/show/hero.png" alt="Ferret. Type a number, get 999,999. A game on a phone with Ferret's panel over it and 999,999 coins"></a></p>

<h1 align="center">Ferret</h1>

<p align="center">
  <b>Your game says 1,250 coins. It could say 999,999.</b><br>
  Memory scanner and code injection for Android. Installs as a Zygisk module.
</p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/github/v/release/AlirezaParsi/ferret-releases?style=flat-square&color=F0A83A&label=release" alt="Release"></a>
  <a href="../../releases"><img src="https://img.shields.io/github/downloads/AlirezaParsi/ferret-releases/total?style=flat-square&color=12181E&label=downloads" alt="Downloads"></a>
  <img src="https://img.shields.io/badge/Zygisk-module-F0A83A?style=flat-square" alt="Zygisk module">
  <img src="https://img.shields.io/badge/KernelSU%20%7C%20APatch%20%7C%20Magisk-supported-12181E?style=flat-square" alt="KernelSU, APatch and Magisk">
  <img src="https://img.shields.io/badge/Android-8.0%2B%20arm64-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android 8.0+ arm64">
  <a href="https://t.me/FerretApp"><img src="https://img.shields.io/badge/Telegram-FerretApp-26A5E4?style=flat-square&logo=telegram&logoColor=white" alt="Telegram"></a>
</p>

<p align="center">
  <a href="../../releases/latest"><b>Download</b></a> &nbsp;·&nbsp;
  <a href="#install"><b>Install</b></a> &nbsp;·&nbsp;
  <a href="#for-developers-and-modders"><b>For developers</b></a> &nbsp;·&nbsp;
  <a href="../../releases"><b>What is new</b></a> &nbsp;·&nbsp;
  <a href="https://ferret.copg.my/community"><b>Community</b></a> &nbsp;·&nbsp;
  <a href="https://t.me/FerretApp"><b>Telegram</b></a>
</p>

---

You know the moment. The sword costs 5,000, you have 1,250, and the game wants three more evenings of you. Or thirty more ads.

Ferret is a small bubble on top of your game. Tap it, type the number you see, and make it the number you want. Coins, gems, energy, ammo,
health, levels. Hold it, and it never goes down again.

<br>

<img src="art/show/find.png" alt="Search 1,250, spend a little, search again. One result is left in Ferret's panel">

That is all you have to learn. Search the number, change it in the game, search the new one. What is left is yours.

It does not make you wait either: a search that found 1,353,685 numbers took 0.58 seconds on a phone from 2021. The game writes `3.6k`? Type
`≈3600`. It shows only a bar? Search for what went up or went down.

<br>

<img src="art/show/ask.png" alt="Or just ask for more coins. The assistant in Ferret sets them to 999,999 and offers to hold the health">

No idea how? Write it the way you would tell a friend. The assistant looks into the game, finds the value, changes it and tells you what it
did. Did it go too far? Its changes in memory can be taken back. You bring your own key: OpenAI, Anthropic, Gemini, DeepSeek or any other
service that works like them.

<br>

<img src="art/show/names.png" alt="Type gold and see where the game keeps it. A class with gold, gems and their values">

A plain scanner gives you an address. Ferret gives you the name. Type `gold`, `health` or `damage` and there it is, with its value beside it,
ready to change. For games made with Unity, Unreal Engine 5, Godot 4 and Mono, and for apps in Java and Kotlin.

<br>

<img src="art/show/speed.png" alt="Skip the wait, play five times as fast. Speed keys on the floating bubble over a game">

An hour of farming is twelve minutes at 5×. Slow down the boss you never beat, or freeze the game while you think. The keys sit on the bubble,
so you do not even leave the fight.

<br>

<img src="art/show/mods.png" alt="A cheat menu the game never had. A mod with switches for no damage and free camera and a slider for hit strength">

Here Ferret stops changing numbers and starts changing the game. Switch a mod on, open the game from Ferret, and it is in there with buttons of
its own: no damage, harder hits, a free camera, whatever you or somebody else made for it. You cannot write one? The assistant can.
Mods are part of [Ferret Pro](#free-and-pro).

<br>

<p align="center"><a href="../../releases/latest"><b>Get Ferret</b></a> &nbsp;·&nbsp; <a href="#install"><b>How to install it</b></a></p>

<br>

## There is more under the bubble

<table>
<tr>
<td width="50%" valign="top">

**Your save files, open**<br>
Search a word or a number in everything the game has saved, change it, and go back to the old file with one tap.

</td>
<td width="50%" valign="top">

**Your GameGuardian scripts**<br>
They run in Ferret, most of them unchanged. Or record your own steps and play them again tomorrow.

</td>
</tr>
<tr>
<td valign="top">

**Changes that stay**<br>
Make a function of the game always say yes. Ferret keeps it, and can do it again by itself the next time you play.

</td>
<td valign="top">

**A way back**<br>
Undo one change in memory or all of them. Try things, you will not have to start over.

</td>
</tr>
<tr>
<td valign="top">

**Jump ahead**<br>
Skip 1, 5 or 30 minutes of the game's own clock with one tap, in the games whose speed Ferret can change.

</td>
<td valign="top">

**A community**<br>
See what others found in your game, and share what you found.

</td>
</tr>
</table>

## A plain memory scanner, and Ferret

| | Plain scanner | Ferret |
|---|:---:|:---:|
| Finds the number you type | yes | yes |
| Finds it by its name | no | yes |
| Finds it when you just ask | no | yes |
| Speed keys on the floating bubble | rarely | yes |
| Opens the game's save files | no | yes |
| Runs GameGuardian scripts | no | yes |
| Mods inside the game, with their own menu | no | with Pro |

## For developers and modders

<img src="art/show/code.png" alt="Your code, inside the running app. A Lua script with a slider and a button, and below it what it logs">

No rebuilding, no computer, no cable. Write a script on the phone, and a second later it runs inside the app.

* **Lua injection with native and Java access.** Call the app's own functions, change what they get and what they give back, from its first
  moment or in the middle of a run.
* **Your own `.dex` and `.so`.** They go in the same way, on and off with one switch.
* **A menu in three lines.** Give your mod switches, sliders and buttons, and Ferret draws them.
* **Everything by name.** Classes, fields, methods and live objects while the app runs, and which code uses them.
* **A disassembler with patches.** Read a function, change it, and keep the change for the next start.
* **Pointers, groups, patterns.** Follow a value back to where it starts, so you find it again after a restart.

## Free and Pro

| | Free | Pro |
|---|:---:|:---:|
| Search, hold, undo, save files | yes | yes |
| Names, memory view, patches | yes | yes |
| Game speed | yes | yes |
| Scripts and community | yes | yes |
| The assistant, with your own key | yes | yes |
| Mods with their own menu, inside the game | | yes |
| Your Lua, `.dex` and `.so` in an app | | yes |
| Clock speed, for games without a speed of their own | | yes |

Free changes the numbers. Pro changes the game.

One licence is for one phone and works without internet once it is added. Tap **Get Pro** in Ferret: the page shows your code and where to
send it.

## Install

### Requirements

| What | Which |
|---|---|
| Android | 8.0 or newer, arm64 |
| Root | KernelSU, APatch, Magisk or another root app |
| Zygisk | Only for the module. **Magisk:** built in, switch it on in its settings<br>**KernelSU and APatch:** the module [Zygisk Next](https://github.com/Dr-TSNG/ZygiskNext) or [ReZygisk](https://github.com/PerformanC/ReZygisk) |

### As a Zygisk module (recommended)

1. If Zygisk was off, switch it on and restart the phone once.
2. Download `Ferret-x.y.z.zip` from the [latest release](../../releases/latest). Leave it zipped, the app is in it.
3. Open the modules page of your root app, choose to install from storage and pick the zip.
4. Restart the phone.
5. Open Ferret, allow root and "display over other apps", and tap a game. It opens with the bubble on it.

### Only the app

Install `ferret-x.y.z.apk` from the [latest release](../../releases/latest). No module, no Zygisk, no restart. All of Ferret works. The module makes
mods better: with it they are in the game before the game itself starts.

### Update and remove

Your root app tells you when a new version is out, and so does Ferret. To remove it, remove the module in your root app and uninstall Ferret. Your
scripts and notes stay in `/sdcard/Ferret`.

## What goes into your games

Nothing, unless you say so. Search, names, speed, patches, save files and GameGuardian scripts work from outside. A mod goes in only after you
allowed that app, and only when you open it with its mods from Ferret. Opened from the launcher, the game gets nothing.

If the phone ever fails to start three times in a row, the module turns itself off.

## Questions

**Does it work in every game?** It works in offline games that keep their numbers on your phone. If a game keeps your coins on its server, the old
number comes back, whatever tool you use.

**Can I use it in online games?** No. Ferret is for offline single-player games and for apps you own or are authorized to analyze. Changes in
online games affect other people, and a game with anti-cheat can ban you.

**I have never done this. Is it hard?** If you can type a number, you can do the first one. Everything after that you can ask the assistant.

**I have only the app. Can I add the module later?** Yes, install the zip over it. Your settings stay.

**Something does not work.** In Ferret open Settings, Help, Make the report. Then open a [new issue](../../issues/new/choose) or write on
[Telegram](https://t.me/FerretApp).

<br>

<p align="center"><b>What will you change first?</b><br>
<a href="../../releases/latest">Download Ferret</a>, and if it got you your 999,999, leave a star. It helps others to find it.</p>

## Also by me

<table>
<tr>
<td width="50%" align="center" valign="top"><a href="https://github.com/AlirezaParsi/COPG"><img src="art/more/copg.png" alt="COPG"></a><br>
<b><a href="https://github.com/AlirezaParsi/COPG">COPG</a></b><br>
Your games see a flagship phone and open the high FPS and HD graphics they keep for it. For each app its own device, CPU and more.</td>
<td width="50%" align="center" valign="top"><a href="https://github.com/AlirezaParsi/NextBoard"><img src="art/more/nextboard.png" alt="NextBoard"></a><br>
<b><a href="https://github.com/AlirezaParsi/NextBoard">NextBoard</a></b><br>
More keyboard for your Gboard: an endless clipboard, PC keys, 58 fonts, every symbol and a scanner. Free and open source.</td>
</tr>
</table>

---

<p align="center"><sub>This repo holds releases and issue reports, the source is not public. The game in the pictures is made up, Ferret's panel is drawn after the
real one.</sub></p>
