---
"@solidjs/signals": patch
---

Settle every outstanding subscription iterator pull when its source completes, errors, or closes. Deliver coalesced values to waiting pulls in order and discard unread errors when the iterator is returned.
