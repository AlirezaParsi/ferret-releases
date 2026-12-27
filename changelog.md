# Ferret changelog

## v1.1.0
The biggest update so far. Ferret is a Zygisk module now, opens your games and apps with your own mods in them, and has a new home screen.
Everything that was free in 1.0.0 is still free.

### Zygisk module
* Ferret comes as one zip with the app in it. Install it in KernelSU, APatch or Magisk and restart the phone
* Your mods are in an app before the app itself starts
* Nothing goes into an app by itself. Only when you open it with its mods from Ferret, and only in apps you allowed
* Mods work without Zygisk too, Ferret picks what your phone can do
* Your root app tells you when a new version is out and installs it
* Tap the module's page or its action button in the root app and Ferret opens. Is the app missing, the page installs it
* Ferret asks to update the module when it is older than the app
* If the phone fails to start three times in a row, the module turns itself off
* The APK alone is still there for everybody who does not want a module

### Ferret Pro
* Mods for one app: scripts, Java code and native libraries that run inside it
* Not only for games: give an ordinary app the button or the feature it does not have
* Say what you miss and the AI assistant writes the mod
* Open an app with its mods from the home screen, turn each one on or off
* Call the methods of a Unity game yourself: fill in the values, tap Call, and keep it as a mod
* Change what a method does each time the game runs it: other values, ten times the reward, or no damage for your player only
* Let the game call another method with it, with the values you choose
* Mods can have a menu of their own: switches, sliders, numbers and buttons, right on the card. What you set is still there the next time
* A mod you make from a method gets its menu by itself, no code needed
* Clock speed, for games that have no speed setting of their own
* One licence for one phone. It works without internet once it is added
* Only for offline apps. A game with anti-cheat can see mods and ban you, so Ferret asks before the first one

### Home screen
* Tap a game and it opens with the bubble already on it
* Lists for running, installed and with mods. You see what really runs and what is asleep
* Hold an app to close it completely
* A tile for the quick settings that floats Ferret or puts it away

### Search and results
* Undo for results: take back a refine, a compare or a removed row
* Choose how many results to show
* Small counters of old Java games are found, also in games you play in J2ME Loader
* Types show the short names you know from GameGuardian
* The number keypad has a cursor
* Numbers in your language works in Persian too, also on the Settings page
* Persian: the keypad, values, bytes and code read from left to right, so -2 looks like -2

### Names
* The panel says what an app is made with, like Unity, Unreal, Godot, Cocos or GameMaker
* See every method of a Unity game that uses the one you picked, without playing. Tap one to go there and see who uses that
* Watch who calls a Unity method while you play, and on which objects
* See which methods of a Unity class the game uses while you play
* Start with a tap on Money, Prices, Health or Damage, or save all names of a game to one file
* Change or hold a value in all objects of a class at once, like the health of every enemy
* A held value lets go when its object is gone
* Java names for more Android versions, 10 to 17
* A held value is found again when a Java app moves it

### Speed
* Game speed works in more Unity games, and says what is missing when it does not

### Save files
* Not only app settings any more: files a game writes itself can be changed too (XML, JSON, cfg)
* One search looks in all files of the game
* The file as it was is kept, one button puts it back

### Scripts
* Add a script from any folder with Ferret's own file list
* Scripts of other players for your game, checked before they show. Read one first, then save it, or share your own
* Scripts can read and change the files of the picked game, after asking you once
* A question from a script can be put aside as a small bubble

### AI assistant
* Shrinks to a small box, so you can play and chat
* Runs, reads and edits your saved scripts, and writes ones with menus
* Your own instructions, sent with each chat
* A second, cheaper profile can do the long searches
* Put your AI profiles in groups and swipe between them. Hold a profile and drag it to move it
* Keep a profile in its own group only, so the full list stays short
* Sort your groups and hide the ones you do not need, the full list too. An empty group hides by itself
* See how many tokens each profile used today and this month
* Change the model or the key of many profiles in one go
* Give a saved chat a name, a star that keeps it on top, or a lock so it is not deleted by mistake
* Shares what worked in a game with other players, only when you say yes, and looks up what they found
* Shows the picture it got, and a dot where it taps
* Long chats and Claude cost less
* Knows more: save files, mods, playing for you, and Java, Unity, Unreal, Godot and Mono games

### Community
* ferret.copg.my has notes and scripts for games, with votes for what works

### Look and feel
* The panel fits around the notch, the status bar and the keyboard on many more phones, also with a small window open over the game
* Landscape: the text box stays above the keyboard, and the panel can be a window or the full screen
* Better to read over bright games, less colour, settings in groups
* Hold a field to paste, also when it is empty
* Persian texts read right, also with English words in them

### Help
* Make the report in Settings, Help: one file to send when Ferret itself has a problem. Your AI keys, chats and scripts are not in it

### Fixed
* Ferret was closed by Android when a big game needed the memory. It is as safe as the game itself now while it floats
* Touches went dead on some Android 12 phones while Ferret drew over the game
* The results list could crash with small number types on
* The bubble did not start from the tile on some phones
* Several problems with Gemini, and empty AI answers
* Closing the list of apps too fast could lose the app you picked, with its results and held values
* Full screen lost its close button on some phones in landscape
* Opening the notifications left a strip of the game under the full screen panel for a moment

## v1.0.0
First public release.

### Search
* Exact, range, group, unknown value (increased, decreased, changed), every type including Auto
* Finds the number behind a rounded label (`≈3600`, `3.6k`)
* XOR, hex, text and byte patterns with wildcards
* Pointer search and pointer chains that survive a restart
* Protected values (xor and decode pairs)
* Huge result sets stay fast

### Edit and hold
* Edit one or all, hold values (normal, may increase, may decrease, in range)
* Undo for every change Ferret made
* "What changed" between scans, value history

### Memory and code
* Memory viewer with names from the app's libraries
* ARM64, ARM and Thumb disassembler and assembler
* "Always return N" for a function, saved patches that come back after a restart

### Names, not addresses
* Java and Kotlin, Unity IL2CPP, Unreal Engine 5, Godot 4, Mono / MonoGame
* Save file editor (shared_prefs, PlayerPrefs)

### Speed
* Speed for Unity, Unreal, Godot 4 and MonoGame without touching the app's code
* Speed keys on the floating bubble

### Scripts
* Runs GameGuardian Lua scripts (full `gg.*` API), records steps into a script

### AI assistant
* Your own key (OpenAI style, Anthropic, Gemini), drives Ferret for you
* Saves a report when it hits a limit, ready for a GitHub issue

### App
* Small floating bubble, full control over any app
* English and Persian, themes, update check

Full feature list: https://github.com/AlirezaParsi/ferret-releases
