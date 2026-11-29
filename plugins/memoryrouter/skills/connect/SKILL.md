---
name: connect
description: Show your public sharing address or manage a private contact label on request.
metadata:
  version: "2.4.2"
---

Use `my_address` to show your public address and connect URL, or `list_connections` to list this vault’s address book. If a host still advertises only the older `my_ai_id`, it returns the same address. Call `connect` only with the recipient-chosen `name` and authenticated `target` address. This private label belongs only to this vault; naming never saves, sends, or grants the sender authority. Use `update_connection` only for an explicit rename/remove request.
