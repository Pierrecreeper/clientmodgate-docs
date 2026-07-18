# Detection limits

ClientModGate evaluates only information visible to the Paper server. This reduces loader-based false positives, but it also creates technical limits.

## Silent or spoofed clients

A modified client can hide or falsify identifying information. No Paper plugin can guarantee a complete inventory of files installed on a player's computer.

## Resource packs

Vanilla Minecraft does not reveal the names of locally selected resource packs. Use Paper Anti-Xray to reduce ore visibility through X-ray packs.

## Behavioral cheats

Movement, reach, combat, mining and automation still require behavioral server-side checks.

## Empty reports

An empty report means that no installed CMG rule matched the observed evidence. It does not prove that the client is completely unmodified.

## Recommended setup

Use:

1. ClientModGate for client-mod policy.
2. A behavioral anti-cheat for player actions.
3. Paper Anti-Xray for ore visibility.

