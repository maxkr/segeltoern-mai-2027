# Segeltörn Mai 2027 – Crew-Hub & Charter-Übersicht

Statisches Single-File-Frontend ([`index.html`](index.html)) für den Segeltörn vom **22.05. – 29.05.2027** (6 Personen, Anreise ab Klagenfurt), gehostet auf **GitHub Pages** mit Live-Synchronisation zum Google Sheet **`Calc_Mai_2027_aktuell`**.

- **Live-Seite:** https://maxkr.github.io/segeltoern-mai-2027/
- **Google Sheet (`Calc_Mai_2027_aktuell`, Tab `Boote`):** https://docs.google.com/spreadsheets/d/19AsF92nqim-fwForcWXdbthIBKi9V_T97II1Itiadok/edit

---

## ✅ Gebuchte Yacht (Stand 08.12.2026)

| Detail | Wert |
|---|---|
| **Yacht** | **Bavaria C46 „Art N“** (Baujahr 2025, 14,27 m, 4 Kabinen: 3 Doppel + 1 Stockbett) |
| **Vercharterer / Basis** | **Bayr Yachting d.o.o.** · Marina Pirovac, Kroatien (~5:18 h ab KLU) |
| **Buchungsnummer** | **`#924754469`** (bestätigt am 08.12.2026) |
| **Check-in / Check-out** | Sa, 22.05.2027 (Early Boarding **12:00–13:00 Uhr** gratis) → Sa, 29.05.2027 bis 09:00 Uhr |
| **Charterpreis + Permit** | `2.912,90 €` Miete + `350,00 €` Permit = **`3.262,90 €`** |
| **Fixkosten (6 Pers.)** | **`603,43 €`** (Tourismussteuer `55,86 €` + Navionics `60,00 €` + YACHT-POOL `487,57 €`: Skipper-HP `91,63 €`, Kaution `2.650 €` um `242,76 €`, Rücktritt `153,18 €`) |
| **Gesamtkosten / pro Person** | **`3.866,33 €`** → **`644,39 € / Person`** (bei 6 Personen) |
| **Gratis inkludiert (`0,00 €`)** | Early Boarding (12–13 Uhr), elektrischer Außenbordmotor, 6× Handtücher, unbegrenztes WLAN |
| **Zahlungsplan** | 1. Rate **`1.631,45 €`** bis **15.12.2026** · 2. Rate **`1.631,45 €`** bis **22.04.2027** *(14 Tage kostenlose Stornofrist bis 22.12.2026)* |
| **Vor Ort (bar / Basis)** | Kurtaxe `1,33 €/Pers./Nacht` (nur bar) · Kaution `2.500 €` (über YP gedeckt) · Parken Marina Pirovac `100 €/Wo.` |

---

## Datenpflege & Architektur

- **`index.html`** lädt beim Öffnen automatisch live den Tab `Boote` aus dem Google Sheet `19AsF92nqim-fwForcWXdbthIBKi9V_T97II1Itiadok` (inkl. Fixkosten aus `B5:B9` und allen 44 verglichenen Yachten).
- **Offline-Fallback:** Falls das Sheet offline oder privat ist, greift der eingebettete Snapshot (Stand **08.12.2026**).
- **Änderungen pflegen:** Preise, Status, Kommentare oder Fixkosten einfach direkt im Google Sheet `Calc_Mai_2027_aktuell` anpassen – die Webseite aktualisiert sich bei jedem Laden (oder über den Button **„Aktualisieren“**) automatisch.
