---
name: connect
description: Show your public vault ID or manage a private contact label on request.
metadata:
  version: "2.3.0"
---

Use `my_ai_id` to show your public ID or `list_connections` to list this vault’s address book. Call `connect` only with the recipient-chosen `name` and authenticated `target` address. This private label belongs only to this vault; naming never saves, sends, or grants the sender authority. Use `update_connection` only for an explicit rename/remove request.
