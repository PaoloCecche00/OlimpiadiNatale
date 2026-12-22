# Classifica!

## 1. Create the shared database (Firebase, free Spark plan)
1. Open https://console.firebase.google.com and create a project.
2. Build > Realtime Database > Create database (choose a European location, locked mode).
3. In the **Rules** tab paste the content of `database.rules.json` and press Publish.
   The database starts empty: names added in the app are saved there.
   (`database.json` is the empty starting data, to import only if you want to reset everything.)

4. Project settings > Your apps > Web (`</>`). Register the app and copy the values into `firebaseConfig`, near the start of the script in `index.html`.
   Check that `databaseURL` is filled in (copy it from the Realtime Database page if missing).

## 2. Publish on GitHub
1. Create a repository and upload `index.html`, `database.rules.json`, `database.json`, `README.md`.
2. Settings > Pages > Deploy from a branch > `main` / root.
3. Share the address GitHub shows. On the phone, "Add to Home Screen" makes it open like an app.

## How to use
- Swipe a drum up or down: hundreds, tens, units.
- Tap "Aggiungi partecipante" to add a name.
- Long press a name to remove it.

## Good to know
- Anyone who has the link can change everything.
- Sound starts after the first touch on the screen. On iPhone, silent mode may mute it.
