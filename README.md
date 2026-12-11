<p align="center"><img src="art/logo.png" width="128" alt="Ferret"></p>

# Ferret

A professional memory analysis tool for rooted Android: scanner, editor, disassembler and runtime inspector, in the
spirit of GameGuardian, built for speed. For reverse engineering, debugging and modding your own apps and games.

Ferret runs in its own process and works on the target from outside (`process_vm_readv` / `writev`, `/proc/<pid>/mem`).
Nothing is injected into the target: no library, no agent, no hook.

This repo holds releases and issue reports. The source is not public.

## Features

### Search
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

### Results and held values
- Edit one or all, add instead of replace, fill (set all, add, count up), revert
- Live values, hex and memory-order views, copy in any format, sort
- Hold (freeze) values: normal, may increase, may decrease, in range; names; save and load lists in GG's file format
- Undo for everything: every write remembers the old value, "Changed by Ferret" with restore and restore all
- "What changed" between scans and a value history line

### Memory and code
- Memory viewer: Dword, Float, Qword, Double with raw bytes, tap to edit, back and forward, go to pointer, filter
- Names from the target's `.so` files (dynamic and static symbols, `.plt` stubs, C++ demangled): `lib.so!function+0x10`
- ARM64, ARM and Thumb disassembly and assembly, opcode search, branch arrows that follow `B` / `BL` / `CBZ`
- "Always return N": make a function return a number in one step, undoable
- Saved patches kept by library, symbol and offset, switched on again with one tap after a restart
- Code that has not run yet is read from its file instead of showing `??`
- Dump a region, copy memory, region log, calculator (dec, hex, float, double), offset calculator

### Runtimes by name
- Java / Kotlin (ART): the class and field behind any heap address, traced back to the app's own field; method
  patching from the compiled odex, kept by method name across restarts and recompiles
- Unity IL2CPP: classes, fields, methods, dictionaries and live objects by name (metadata 29 to 31, 38, 39),
  scrambled types decoded
- Unreal Engine 5: properties of live objects by name
- Godot 4: script variables by name
- Mono / .NET for Android (MonoGame, Xamarin): classes, statics and live objects by name
- Save files: shared_prefs and Unity PlayerPrefs editor

### Time
- App speed without code in the target: Unity, Unreal, Godot 4, MonoGame, and apps with a named speed setter
- Speed keys on the floating bubble, time jump, Unity unrandomizer

### Scripts
- GameGuardian Lua scripts: the whole `gg.*` API of GG 101.1 and `bit32`
- Record steps into a script, log script calls

### AI assistant (your own key)
- OpenAI-compatible providers, Anthropic and Gemini; the key stays in the Android Keystore and requests go straight to
  the provider
- Drives the engine itself: searches, edits, scripts, screenshots, taps, waits for a value to change, web search
- Notes per app, saved chats, voice input, cost meter, undo of everything it changed, a report file when Ferret
  hits a limit

### App
- Small floating bubble over any app, full control in the panel, the app behind stays touchable
- Themes (including pure black), English and Persian (right to left), menu size, opacity, hot key, built-in keypad
- Pause the target while you work, kill and restart it, its log
- Update check from this repo's releases

## Use

Ferret is for apps you own or are authorized to analyze, and offline single-user software. Do not use it on online,
multiplayer or competitive apps: changes there affect other people.

## Download

APKs are in [Releases](../../releases). Ferret needs root.

News and new versions on Telegram: [t.me/FerretApp](https://t.me/FerretApp)

## Reporting a problem

When Ferret's AI hits something Ferret cannot do (a runtime version it does not read, a command that fails on an
app), it saves a report in `/sdcard/Ferret/reports/`. Open a [new issue](../../issues/new/choose), pick "Limit or bug
report" and paste the file. It holds the device, Android, Ferret and app versions and nothing personal.
