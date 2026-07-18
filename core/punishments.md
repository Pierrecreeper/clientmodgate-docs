# Punishments

Blocked detections use a progressive strike system. By default, repeated detections increase the duration of the sanction.

| Strike | Default result |
| --- | --- |
| 1 | Kick |
| 2 | 1-hour ban |
| 3 | 1-day ban |
| 4 | 7-day ban |
| 5 | 1-month ban |
| 6 | Permanent ban |

Temporary-ban messages display the remaining time, including seconds.

## Administrative actions

```text
/cmg sanction <player|uuid>
/cmg unban <player|uuid>
/cmg reset <player|uuid>
/cmg clear <player|uuid>
```

* `unban` removes the active ClientModGate ban.
* `reset` clears the strike level.
* `clear` removes both the ban and stored strike history.

