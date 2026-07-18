# Compatibility

| Environment | Status | Notes |
| --- | --- | --- |
| Paper 26.1.2 | Native | Primary supported server environment |
| Vanilla clients | Accepted | No loader rule is required |
| Fabric clients | Accepted | Fabric itself is not treated as cheating |
| NeoForge clients | Accepted | The loader is context only |
| ViaVersion | Warning | Protocol translation can hide or change visible information |
| ViaBackwards | Warning | Older protocol translation can reduce coverage |
| ViaRewind | Warning | Legacy translation can reduce coverage |
| Geyser / Bedrock | Warning | Bedrock connections do not provide the same Java client evidence |

ClientModGate warns administrators after startup when known translation plugins are present. The warning is private and does not reveal detection details to players.

