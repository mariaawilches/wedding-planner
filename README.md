# Wedding planner

Our planner for two weddings: a civil wedding in London and a Catholic wedding in Colombia (August 2028).

It's a single web page (`index.html`). The data is kept in a private Firebase database, and only the Google accounts listed in `firestore.rules` can open it. The site is hosted on Netlify, which redeploys it automatically every time this repository changes.

## Files

- `index.html`: the planner
- `firebase-config.js`: the Firebase project's web settings (not secret)
- `firestore.rules`: who may read and write the data; paste into Firebase > Firestore > Rules
- the wedding website, later

## Backups

At the bottom of the planner, **Download a backup** saves everything as a JSON file, and **Import a backup** loads one back.
