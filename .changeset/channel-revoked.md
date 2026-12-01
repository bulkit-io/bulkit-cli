---
'bulkit-cli': patch
---

`bulkit channels list` and `bulkit channels get` show a channel whose owner revoked access at the platform (YouTube today) as `revoked`, in red, instead of `needs reconnect`. Its platform data was deleted, so only the owner reconnecting it in the app restores it. Requires `bulkit` 0.2.1.
