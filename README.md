# Ferret

Ferret is a memory scanner and editor for rooted Android, in the spirit of GameGuardian: a fast scan engine, pointer
scan, held values, game speed, names for Unity, Unreal, Godot 4, Mono and Java apps, GG script support and an AI chat
that uses your own key.

This repo holds releases and issue reports. The source is not public.

## Scope

Ferret is for apps you own or are allowed to analyze, and offline single player games. Online, multiplayer and
competitive games are out of scope: changes there affect other people.

## Download

APKs are in [Releases](../../releases). Ferret needs root.

## Reporting a problem

When Ferret's AI hits something Ferret cannot do (an engine version it does not read, a command that fails on a game),
it saves a report in `/sdcard/Ferret/reports/`. Open a [new issue](../../issues/new/choose), pick "Limit or bug report"
and paste the file. It holds the device, Android, Ferret and game versions and nothing personal.
