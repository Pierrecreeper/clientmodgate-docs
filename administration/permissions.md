# Permissions

| Permission | Purpose | Default |
| --- | --- | --- |
| `clientmodgate.admin` | All administration features | OP |
| `clientmodgate.self` | View the player's own report | Everyone |
| `clientmodgate.scan` | Run checks and inspect reports | OP |
| `clientmodgate.plugins` | Manage rules and policies | OP |
| `clientmodgate.sanctions` | Review and clear strikes or bans | OP |
| `clientmodgate.language` | Change the active language | OP |
| `clientmodgate.reload` | Reload configuration and rules | OP |
| `clientmodgate.alerts` | Receive private staff alerts | OP |
| `clientmodgate.marketplace` | Browse and install compatible rules | OP |
| `clientmodgate.audit` | Review the activity log | OP |
| `clientmodgate.bypass` | Skip ClientModGate checks | Nobody |

Grant only the permissions required by each staff role. Avoid assigning `clientmodgate.bypass` through broad wildcard permissions.

