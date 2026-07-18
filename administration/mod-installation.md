# Mod installation

The Downloads menu can browse rule sources and manage local imports.

## Modrinth

Modrinth searches do not require a private API key.

* [ClientModGate on Modrinth](https://modrinth.com/plugin/clientmodgate)

## CurseForge

CurseForge access uses an environment variable:

```bash
CLIENTMODGATE_CURSEFORGE_API_KEY=your_raw_api_key
```

Restart Paper after changing the environment variable. The API key is not stored in the YAML configuration.

## Local files

Administrators can inspect local JAR or ZIP archives without executing them.

{% hint style="warning" %}
A listed mod is not automatically convertible. ClientModGate refuses archives that cannot produce a dependable rule instead of installing an ineffective profile.
{% endhint %}

Selecting an already-installed rule removes it after confirmation.

