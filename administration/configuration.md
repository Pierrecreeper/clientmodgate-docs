# Configuration

## Directory structure

```text
plugins/ClientModGate/
├── config/
│   ├── settings.yml
│   └── marketplaces.yml
├── messages/
│   ├── en.yml
│   └── fr.yml
├── plugins/
│   ├── plugins.yml
│   └── *.cmg
├── scans/
├── imports/
├── strikes.yml
└── audit.yml
```

## Files

| Path | Purpose |
| --- | --- |
| `config/settings.yml` | Timings, notifications, language, failure behavior and sanctions |
| `config/marketplaces.yml` | Sources, target version, network timeouts and archive limits |
| `messages/en.yml` | Editable English messages |
| `messages/fr.yml` | Editable French messages |
| `plugins/plugins.yml` | Active policy for each installed rule |
| `plugins/*.cmg` | Managed modular rule files |
| `scans/` | Latest stored report for known player UUIDs |
| `strikes.yml` | Strike and sanction state |
| `audit.yml` | Recent administrative and enforcement events |

## Core settings

```yaml
language: en

settings:
  quiet-check: true
  response-timeout-ticks: 40
  max-retries: 1
  fail-closed: true

admin-notifications:
  enabled: true
  clean-joins: true
  detections: true
  show-loader: true
```

Message updates preserve customized values and add only missing default keys.

