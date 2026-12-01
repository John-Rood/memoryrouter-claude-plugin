---
name: forget
description: This skill should be used when the user invokes /forget or explicitly requests deletion of MemoryRouter memories.
argument-hint: "<topic>"
disable-model-invocation: true
metadata:
  version: "2.6.1"
---

# Forget

MemoryRouter has no delete tool in chat. This applies to one memory, a topic, or the whole vault.

1. Say so plainly: **Nothing was deleted.**
2. Point the user to the MemoryRouter dashboard at `https://app.memoryrouter.ai`, where they can review and remove one memory or clear the vault.
3. Never claim something was deleted, never treat a store receipt as a deletion ID, and never call another tool as a substitute.

If the user wants a fact corrected rather than removed, offer to save the corrected fact with `store_memory` and say what it replaces.
