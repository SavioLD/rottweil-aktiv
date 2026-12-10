# rottweil-aktiv.de

Website des **Gewerbe- und Handelsvereins Rottweil e.V.** (Rottweil aktiv).

- Statische Website (HTML, CSS, JavaScript). Kein CMS, keine Datenbank, kein Server-Code.
- **Hosting:** GitHub Pages direkt aus diesem Repository (Branch `main`, Root-Ordner).
  Jeder Push auf `main` ist nach ca. 1–2 Minuten live.
- **Domain:** `rottweil-aktiv.de`, registriert bei Strato (dort nur Domain/DNS).

---

## Aufbau des Repositorys

```
/                      ← wird ausgeliefert (= Live-Website)
├── *.html             ← fertig gebaute Seiten (CSS/JS eingebettet) – NICHT direkt bearbeiten
├── *.jpg/png/pdf      ← alle Bilder und PDFs liegen direkt im Root
├── CNAME              ← Custom Domain für GitHub Pages (rottweil-aktiv.de)
├── robots.txt, sitemap.xml
└── _source/           ← Quellcode (wird von GitHub Pages NICHT veröffentlicht)
    ├── *.html         ← Seiten, verweisen auf css/ und js/
    ├── css/style.css  ← gesamtes Styling, Farben/Abstände als Variablen oben in :root
    ├── js/script.js   ← Navigation (Mobil-Menü), Jahreszahl im Footer u. a.
    ├── js/jobs.js     ← Jobbörse: Daten (Array JOBS) + Darstellung
    ├── js/team.js     ← Vorstand & Ausschuss (Array TEAM)
    ├── js/vos.js      ← Pop-up „Verkaufsoffener Sonntag“ (Betriebe + Programm)
    └── tools/build.js ← Build-Skript: erzeugt die Root-HTML aus _source/
```

Ordner, die mit `_` beginnen, werden von GitHub Pages (Jekyll) nicht veröffentlicht.
Sollte jemals eine `.nojekyll`-Datei angelegt werden, wäre `_source/` öffentlich abrufbar
(nicht geheim, aber unschön) – dann den Ordner in einen eigenen Branch verschieben.

### Seiten

| Seite | Inhalt |
|---|---|
| `index.html` | Startseite: Hero, die 3 neuesten Meldungen, „Wer steckt hinter Rottweil aktiv?“ |
| `aktuelles.html` | Alle Meldungen/Veranstaltungen als Kacheln |
| `jobboerse.html` | Stellenbörse der Mitglieder (Firmen-Kacheln → Stellen je Firma) |
| `ueber-uns.html` | Verein, Vorstand & Ausschuss, „Mitglied werden“ |
| `kontakt.html` | Kontaktdaten + Kontaktformular |
| `parkzeit.html` | Kampagne „Rottweil schenkt dir Zeit“ – **URL steht auf gedruckten QR-Codes, nicht umbenennen!** |
| `impressum.html`, `datenschutz.html`, `satzung.html` | Rechtstexte |
| `404.html` | Fehlerseite |

---

## Änderungen vornehmen

**Grundregel:** Immer in `_source/` ändern, dann bauen. Die HTML-Dateien im Root werden
beim Build komplett überschrieben – direkte Änderungen dort gehen sonst verloren.

```bash
# 1. Datei(en) in _source/ bearbeiten
# 2. Bauen (aus dem Repo-Root, benötigt nur Node.js >= 14):
node _source/tools/build.js
# 3. Lokal prüfen:
node _source/tools/serve.js      # dann http://localhost:8000 öffnen (Strg + C beendet)
# 4. Veröffentlichen:
git add -A && git commit -m "…" && git push
```

**Bilder & PDFs:** Datei direkt in den Root legen. Im Quellcode wird sie als
`assets/img/<dateiname>` eingebunden – das Build-Skript macht daraus `<dateiname>`.
Bilder vorher sinnvoll verkleinern (Fotos ca. 1200–1600 px breit, JPG).

### Häufige Aufgaben

- **Neue Meldung / Veranstaltung:** In `_source/aktuelles.html` einen bestehenden
  `<article class="ncard" data-bis="JJJJ-MM-TT">…</article>`-Block kopieren und anpassen.
  `data-bis` = letzter Tag des Events (bei reinen Meldungen: deren Datum). Die Seite sortiert
  die Kacheln beim Laden automatisch in „Bevorstehende Events“ (ab heute, nächstes zuerst) und
  „Rückblick“ (neuestes zuerst) – die Position im Quelltext ist egal.
  Die Startseite (`_source/index.html`) zeigt **nur bevorstehende Events**: Kachel dort
  zusätzlich einfügen, ebenfalls mit `data-bis`. Nach diesem Datum wird sie automatisch
  ausgeblendet (gibt es keine, erscheint ein Hinweistext); alte Kacheln dort gelegentlich löschen.
  Der Button „Vergangene Events“ führt zu `aktuelles.html#rueckblick`. Optional mit Bild (`ncard__media`) und Button (`btn btn--gold ncard__btn`).
- **Stelle in der Jobbörse:** In `_source/js/jobs.js` ein Objekt im Array `JOBS` ergänzen
  (`company`, `title`, `category`, `type`, `location`, `desc`, `date`, optional `url` –
  Link zur Ausschreibung oder `mailto:`). Firmen-Kacheln entstehen automatisch.
- **Vorstand/Ausschuss:** `_source/js/team.js`, Array `TEAM`. Foto als `<vorname-nachname>.jpg`
  in den Root legen (im Quellcode als `assets/img/team/<datei>` referenziert).
- **Pop-up „Verkaufsoffener Sonntag“:** `_source/js/vos.js`. Enthält die Liste `BETRIEBE`
  (Name, optional Kennzeichnung/Website/Logo), das `PROGRAMM` und `EVENT_END`. Das Pop-up
  öffnet sich automatisch nur auf der Startseite, einmal pro Besuch und nur bis `EVENT_END`.
  Jedes Element mit `data-vos-open` öffnet es manuell (`data-vos-open="programm"` → Reiter Programm).
  Für den nächsten verkaufsoffenen Sonntag: Datum/Texte, Liste und `EVENT_END` anpassen.
- **Rechtstexte:** `_source/impressum.html`, `datenschutz.html`, `satzung.html`.

### Kontaktformular

Es gibt keinen Server: Das Formular (`_source/kontakt.html`, Skript am Seitenende) öffnet
das E-Mail-Programm des Besuchers mit einer vorausgefüllten Nachricht an
`info@rottweil-aktiv.de`. Soll es direkt versenden, braucht es einen Formular-Dienst
(z. B. Web3Forms/Formspree) – Datenschutzerklärung dann entsprechend ergänzen.

---

## Domain, DNS & GitHub Pages

DNS-Einträge bei Strato (für die Website):

| Typ | Name | Wert |
|---|---|---|
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| CNAME | `www` | `saviold.github.io` |

- In GitHub unter *Settings → Pages*: Custom domain `rottweil-aktiv.de`, „Enforce HTTPS“ an
  (das Zertifikat erstellt GitHub automatisch).
- **E-Mail (MX-Einträge) für `info@rottweil-aktiv.de` nicht verändern.**
- Wird das Repository auf einen anderen GitHub-Account/eine Organisation übertragen, muss
  der `www`-CNAME auf `<neuer-account>.github.io` zeigen und die Custom Domain in den
  Pages-Einstellungen neu eingetragen werden.

**SEO:** Jede Seite hat Title, Description, Canonical- und Open-Graph-Tags. Sitemap:
`https://rottweil-aktiv.de/sitemap.xml` (bei neuen Seiten ergänzen; in der Google Search
Console einreichen).

---

## Offene Punkte (Stand Übergabe)

1. **Datenschutzerklärung ist ein Platzhalter** – muss durch eine vollständige,
   rechtssichere Fassung ersetzt werden (`_source/datenschutz.html`).
2. **Satzung** ist ein Platzhalter – gültige Satzung einfügen oder als PDF verlinken.
3. **`GHV_Beitrittsformular.pdf`** ist die alte Fassung von 2018 (Beiträge ab 2018, BLZ/Konto statt IBAN/SEPA,
   alte E-Mail info@ghv-rottweil.de) → durch aktuelle Fassung ersetzen (gleicher Dateiname).
4. **Instagram-Links** zeigen überall nur auf `https://www.instagram.com/` → echtes Profil eintragen
   (in allen Seiten unter `_source/` per Suchen & Ersetzen, dann bauen).
5. **Google Fonts** (Poppins) werden extern von Google geladen – aus Datenschutzgründen
   (DSGVO) empfehlenswert, die Schrift lokal einzubinden.
6. **Parkzeit-Seite:** Einige FAQ-Antworten stehen noch auf „Antwort folgt“.
7. **RottweilCard-Kachel** (Aktuelles): Bild `rottweilcard.png` fehlt, die Kachel wird ohne Bild angezeigt.
8. **Ungenutzte Altdateien** im Root, können gelöscht werden: `style.css`, `script.js`,
   `jobs.js`, `team.js`, `logo.svg`, `aktuelles_ENTWURF.html`, `Logo_Homepage_200x45_V1.avif`,
   `gutscheinkarte.png`, `Polygon-shape-border.svg`, `Polygon-shape-fill.svg`,
   `hero-img-background-11.svg`, `hero-img-background-22.svg`, `pattern-left.svg`.
