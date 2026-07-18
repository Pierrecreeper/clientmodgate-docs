# CMG rules

Each `.cmg` file represents one modular client-mod rule. Rule files are managed by ClientModGate and should not be renamed or edited manually.

## Policy modes

| Mode | Result |
| --- | --- |
| `ALLOW` | Keep observations visible without enforcement |
| `MONITOR` | Save the result and alert staff without punishment |
| `BLOCK` | Apply the configured progressive punishment |

## Bundled rules

ClientModGate 1.0 includes 38 rules:

Advanced XRay, AMT Client, Aoba, Asteroid, Atomics Client, Auto Attack, Auto Clicker, Auto Totem+, Auto Totem, AutoAim, CheatUtils, ClientCommands, DeForceUtils, FDPClient, Freecam, Gamma Utils, HyperlightDrifta's Mod Menu, Inventory Profiles Next, JourneyMap, LiquidBounce, Litematica, MC BOT, Meteor, MiniHUD, OFF Client, Optix Client, SeedMapper CevAPI, Simple Auto Fishing, ThunderHack, Tutla Client, Tweakeroo, VoxelMap Updated, Wurst, Xaero's Minimap, Xaero's World Map, X-Ray Entity, XRayBX and XtoXray.

## Policy file

```yaml
schema-version: 2
plugins:
  meteor: BLOCK
  journeymap: MONITOR
  inventory-profiles-next: ALLOW
```

Use `/cmg policy <id> <mode>` instead of editing the policy file while the server is running.

