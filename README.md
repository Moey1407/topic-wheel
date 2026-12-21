# Mariam's Topic Wheel

A hand-painted topic wheel. Spin it, research, then speak.
Topics sync across all her devices through a free Firebase database (Spark plan, $0).

## Files
- `index.html`: the whole app (fonts and sounds built in).
- `firestore.rules`: the database security rules. Already pasted into Firebase; kept here as a record.

## Hosting (free, GitHub Pages)
1. Make a repo, e.g. `topic-wheel`, and upload `index.html`.
2. Settings, then Pages, then Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
3. The site goes live at `https://<username>.github.io/topic-wheel/`. On her phone: Share, then "Add to Home Screen".

## How sync works
Every add, edit or delete is saved to one Firestore document and shows up on her other devices within about 15 seconds, or straight away when she opens the app. Edits made offline are kept on the device and sent when it's back online. If two devices edit at the same moment, both changes are kept.

Credits: CC0 sounds from the uisfx package; Fraunces and Caveat fonts (SIL Open Font License).
