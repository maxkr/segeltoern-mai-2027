# Segeltörn Mai 2027 – Charter-Übersicht (Crew-Frontend)

Statisches, wartbares Single-File-Frontend (`index.html`), das seine Daten **live aus dem Google Sheet `Calc_Mai_2027_aktuell`** lädt – ideal zum Hosten auf **GitHub Pages**.

## 1. Google Sheet mit der Seite verbinden (einmalig, 20 Sekunden)

Die `index.html` ist bereits fest mit deinem neuen Google Sheet verknüpft:
- **Sheet-Name:** `Calc_Mai_2027_aktuell` (im Drive-Ordner `2027/`)
- **Sheet-ID:** `19AsF92nqim-fwForcWXdbthIBKi9V_T97II1Itiadok`
- **Tab:** `Boote`
- **Link:** https://docs.google.com/spreadsheets/d/19AsF92nqim-fwForcWXdbthIBKi9V_T97II1Itiadok/edit

Damit die statische Webseite auf GitHub Pages die Änderungen live auslesen darf:
1. Google Sheet öffnen.
2. Rechts oben auf **Freigeben** klicken.
3. Unter *Allgemeiner Zugriff* auf **„Jeder mit dem Link“ → „Betrachter“** umstellen.
4. Fertig! Ab sofort lädt `index.html` bei jedem Aufruf (und per **„Aktualisieren“**-Button) die aktuellen Daten direkt aus dem Sheet.

> **Fallback:** Solange das Sheet noch privat ist (oder offline), zeigt `index.html` automatisch den eingebetteten Snapshot vom 30.11.2026 an.

## 2. Auf GitHub Pages hosten

1. Neues GitHub-Repository anlegen (z. B. `segeltoern-2027`).
2. `index.html` (und optional diese `README.md`) ins Repository hochladen / pushen.
3. Im Repo unter **Settings → Pages → Build and deployment**:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` / `/ (root)` → **Save**.
4. Nach ca. 1 Minute ist die Crew-Seite unter `https://<dein-github-name>.github.io/<repo-name>/` erreichbar.

## 3. Daten pflegen (nur noch im Google Sheet!)

Du musst `index.html` für laufende Updates **nicht mehr anfassen**:
- **Preise / Status / Kommentare ändern:** Einfach im Tab `Boote` editieren.
- **Neue Yacht hinzufügen:** Neue Zeile unter dem passenden Revier-Abschnitt (`1. REVIER: ...`) einfügen – Spalten A–O beibehalten.
- **Fixkosten ändern:** Zellen `B5:B8` im Sheet anpassen – das Frontend liest sie automatisch aus.
- **NauSYS-Links:** Jede Yacht hat neben „NauSYS öffnen ↗“ einen **„URL kopieren“**-Button, falls ein Browser/Netzwerk direkte NauSYS-Links blockiert.
