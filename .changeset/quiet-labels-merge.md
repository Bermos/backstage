---
'@backstage/core-app-api': patch
---

Fixed missing translations showing up as raw message keys when an app contains more than one copy of a plugin's translations, for example due to duplicate package versions. Default messages from every copy are now made available.
