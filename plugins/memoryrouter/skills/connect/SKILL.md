---
name: connect
description: Show your permanent address or optional @handle, or name a contact.
metadata:
  version: "2.5.1"
---

Call `my_address` on an explicit address question. Return the permanent address and current @handle, if any. With no handle, state the address first and ask exactly: What @handle would you like to create to share with people? `check_handle_availability` never claims or reserves. `claim_handle` uses only the user's exact explicit choice and requires an authorized write connection; show the warning and confirm before a change. Never guess a handle or retry a conflict automatically.

To add a local contact, call `connect` with the chosen private `name` and a permanent address, canonical connect URL or explicit @handle as `target`. The saved contact stays tied to the permanent peer. Naming never sends or saves a message. Use the permanent peer for replies and saved contacts, not an old handle.
