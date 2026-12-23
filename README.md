<p align="center"><img src="art/logo.png" width="140" alt="Ferret"></p>

<h1 align="center">Ferret</h1>

<p align="center">
  <b>See inside running Android apps, and change them.</b><br>
  Memory, code, class names, speed, save files, scripts and an assistant, all in one floating bubble. For rooted Android.
</p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/github/v/release/AlirezaParsi/ferret-releases?style=flat-square&color=F0A83A&label=release" alt="Release"></a>
  <a href="../../releases"><img src="https://img.shields.io/github/downloads/AlirezaParsi/ferret-releases/total?style=flat-square&color=12181E&label=downloads" alt="Downloads"></a>
  <a href="https://t.me/FerretApp"><img src="https://img.shields.io/badge/Telegram-FerretApp-26A5E4?style=flat-square&logo=telegram&logoColor=white" alt="Telegram"></a>
  <img src="https://img.shields.io/badge/Android-8.0%2B%20arm64-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android 8.0+ arm64">
  <img src="https://img.shields.io/badge/root-required-555?style=flat-square" alt="Root required">
</p>

<p align="center">
  <a href="https://ferret.copg.my"><b>Website</b></a> &nbsp;·&nbsp;
  <a href="../../releases/latest"><b>Download</b></a> &nbsp;·&nbsp;
  <a href="https://ferret.copg.my/community"><b>Community</b></a> &nbsp;·&nbsp;
  <a href="https://t.me/FerretApp"><b>Telegram</b></a> &nbsp;·&nbsp;
  <a href="../../issues/new/choose"><b>Report a problem</b></a>
</p>

---

Ferret began as a memory scanner. It still is one, and a fast one, but finding a number is only the first step now. It
tells you which class and field the number belongs to, shows the code that works with it, changes that code, runs the app
faster or slower, edits its save files and runs your scripts. If you know GameGuardian you will find your way around.

It is made for reverse engineering, debugging and modding your own apps and games. The current release does all of this from
its own process (`process_vm_readv` / `writev`, `/proc/<pid>/mem`). Nothing is injected into the app: no library, no agent, no
hook.

## What it does

<table>
<tr>
<td width="50%" valign="top">

**Find it**<br>
Exact, range, group, unknown value, XOR, text and byte patterns. `≈3600` finds the number behind a rounded `3.6k` label, and
huge result sets stay quick.

</td>
<td width="50%" valign="top">

**Know what it is**<br>
Reads Unity IL2CPP, Java and Kotlin, Unreal Engine 5, Godot 4 and Mono by name. You see the class and the field, not only
an address.

</td>
</tr>
<tr>
<td valign="top">

**Change the code**<br>
Disassembler and assembler for ARM64, ARM and Thumb. Make a function always return a number in one tap, and keep the patch
for the next start.

</td>
<td valign="top">

**Change the speed**<br>
Unity, Unreal, Godot 4 and MonoGame run faster or slower, with speed keys on the floating bubble.

</td>
</tr>
<tr>
<td valign="top">

**Edit save files**<br>
Open what an app has saved (shared_prefs, Unity PlayerPrefs), change a value and start the app with it.

</td>
<td valign="top">

**Hold and undo**<br>
Keep a value where you want it. Every change in memory can be taken back, one by one or all together.

</td>
</tr>
<tr>
<td valign="top">

**Run scripts**<br>
GameGuardian Lua scripts work, most of them unchanged: the whole `gg.*` API of GG 101.1 is there. Or record your own steps
as a script.

</td>
<td valign="top">

**Ask the assistant**<br>
Say what you want in your own words. It works Ferret for you with your own key (OpenAI style, Anthropic, Gemini).

</td>
</tr>
</table>

## Getting started

1. Download the APK from [Releases](../../releases/latest) and install it.
2. Open Ferret, allow root and "display over other apps".
3. Tap the floating bubble, pick an app and start searching.

Ferret checks this repo for new versions and tells you when one is out. New versions are also posted on
[Telegram](https://t.me/FerretApp).

## Features

<details>
<summary><b>Search</b></summary>

- Exact, range (`a~b`, outside `a~~b`), group and ordered group search, unknown value (increased, decreased, changed,
  unchanged, changed by N), repeated "unchanged" steps
- Byte, Word, Dword, Qword, Float, Double, signed and unsigned; Auto (all types in one pass, each result keeps its type)
- Shown values: `≈3600` and `3.6k` find the number behind a rounded label
- XOR search (`100X8`, key at a distance; Type X), hex `BAADh`, reverse hex `BAADr`
- Text and byte patterns: UTF-8, UTF-16LE, hex with `??` wildcards, mixed in one search; search and replace
- Address mask ("ends with"), only within a range, only the first N, unaligned, big-endian
- Pointer search plus pointer chains back to a module's `.data` / `.bss` (`libfoo.so+0x1a2b0 0x10 0x8`) that survive
  a restart
- Search nearby, memory ranges by class (Jh, Ch, Ca, Cd, Cb, PS, A, S, As, O, Xa, Xs), zygote pages skipped
- Protected values: xor pairs, decode-on-read pairs, float and 64-bit variants
- Large result sets handled without slowing down

</details>

<details>
<summary><b>Results and held values</b></summary>

- Edit one or all, add instead of replace, fill (set all, add, count up), revert
- Live values, hex and memory-order views, copy in any format, sort
- Hold (freeze) values: normal, may increase, may decrease, in range; names; save and load lists in GG's file format
- Undo for everything: every write remembers the old value, "Changed by Ferret" with restore and restore all
- "What changed" between scans and a value history line

</details>

<details>
<summary><b>Memory and code</b></summary>

- Memory viewer: Dword, Float, Qword, Double with raw bytes, tap to edit, back and forward, go to pointer, filter
- Names from the target's `.so` files (dynamic and static symbols, `.plt` stubs, C++ demangled): `lib.so!function+0x10`
- ARM64, ARM and Thumb disassembly and assembly, opcode search, branch arrows that follow `B` / `BL` / `CBZ`
- "Always return N": make a function return a number in one step, undoable
- Saved patches kept by library, symbol and offset, switched on again with one tap after a restart
- Code that has not run yet is read from its file instead of showing `??`
- Dump a region, copy memory, region log, calculator (dec, hex, float, double), offset calculator

</details>

<details>
<summary><b>Runtimes by name</b></summary>

- Java / Kotlin (ART): the class and field behind any heap address, traced back to the app's own field; method
  patching from the compiled odex, kept by method name across restarts and recompiles
- Unity IL2CPP: classes, fields, methods, dictionaries and live objects by name (metadata 29 to 31, 38, 39),
  scrambled types decoded
- Unreal Engine 5: properties of live objects by name
- Godot 4: script variables by name
- Mono / .NET for Android (MonoGame, Xamarin): classes, statics and live objects by name
- Save files: shared_prefs and Unity PlayerPrefs editor

</details>

<details>
<summary><b>Time</b></summary>

- App speed without code in the target: Unity, Unreal, Godot 4, MonoGame, and apps with a named speed setter
- Speed keys on the floating bubble, time jump, Unity unrandomizer

</details>

<details>
<summary><b>Scripts</b></summary>

- GameGuardian Lua scripts: the whole `gg.*` API of GG 101.1 and `bit32`
- Record steps into a script, log script calls

</details>

<details>
<summary><b>AI assistant (your own key)</b></summary>

- OpenAI-compatible providers, Anthropic and Gemini; the key stays in the Android Keystore and requests go straight to
  the provider
- Drives the engine itself: searches, edits, scripts, screenshots, taps, waits for a value to change, web search
- Notes per app, saved chats, voice input, cost meter, undo of everything it changed, a report file when Ferret
  hits a limit

</details>

<details>
<summary><b>App</b></summary>

- Small floating bubble over any app, full control in the panel, the app behind stays touchable
- Themes (including pure black), English and Persian (right to left), menu size, opacity, hot key, built-in keypad
- Pause the target while you work, kill and restart it, its log
- Update check from this repo's releases

</details>

## Requirements

| | |
|---|---|
| Android | 8.0 or newer |
| CPU | arm64 |
| Root | any root manager |

## Use

Ferret is for apps you own or are authorized to analyze, and offline single-user software. Do not use it on online,
multiplayer or competitive apps: changes there affect other people.

## Reporting a problem

When Ferret's AI hits something Ferret cannot do (a runtime version it does not read, a command that fails on an
app), it saves a report in `/sdcard/Ferret/reports/`. Open a [new issue](../../issues/new/choose), pick "Limit or bug
report" and paste the file. It holds the device, Android, Ferret and app versions and nothing personal.

---

<p align="center">This repo holds releases and issue reports. The source is not public.</p>
