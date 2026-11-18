# Website von Daniel Gloris

Die englische Website wird mit Jekyll aus den Dateien in diesem Repository gebaut.

## Lokale Vorschau

Auf dem Mac im Finder `scripts/Website-Vorschau.command` doppelklicken. Die Startdatei öffnet [die lokale Vorschau](http://127.0.0.1:4000/) und startet den Server, falls er noch nicht läuft. Wenn dabei ein Terminalfenster mit dem Server erscheint, offen lassen. Mit Ctrl+C lässt sich der Server dort beenden.

Alternativ im Projektordner `npm run dev` ausführen. Für eine neue lokale Installation mit Ruby und Bundler zuerst `ruby -S bundle install` ausführen. Mit `npm run build` wird die Website ohne laufenden Server gebaut. Diese Befehle veröffentlichen nichts.

Nach dem Speichern einer Datei die Browserseite neu laden. Nach Änderungen in `_config.yml` den Vorschau-Server neu starten.

## Inhalte bearbeiten

| Was du ändern möchtest | Datei oder Ordner |
| --- | --- |
| Vorstellungstext auf der Startseite | [`_pages/about.md`](_pages/about.md) |
| Ausbildung auf der Startseite und im Web-CV | [`_data/profile.yml`](_data/profile.yml), Abschnitt `education` |
| Akademische Positionen auf der Startseite und im Web-CV | [`_data/profile.yml`](_data/profile.yml), Abschnitt `positions` |
| Text der Forschungsseite | [`_pages/research.md`](_pages/research.md) |
| Veröffentlichte Arbeiten und eingereichte Manuskripte | [`_data/publications.yml`](_data/publications.yml), Abschnitte `published` und `submitted` |
| Replikationsmaterial und Platzhalter während des Reviews | [`_pages/replication.md`](_pages/replication.md) |
| Vorträge | [`_data/talks.yml`](_data/talks.yml) |
| Thematische Übersicht der Lehre | [`_pages/teaching.md`](_pages/teaching.md) |
| Name, aktuelle Position, Universität, Forschungsinteressen, Kontaktdaten und Profil-Links | [`_data/profile.yml`](_data/profile.yml) |
| Abschnittsaufbau des Web-CV | [`_pages/cv.md`](_pages/cv.md) |
| Text und Aufbau der Kontaktseite | [`_pages/contact.md`](_pages/contact.md) |
| Reihenfolge und Namen der Menüpunkte | [`_data/navigation.yml`](_data/navigation.yml) |
| Porträt | [`images/daniel-gloris.jpg`](images/daniel-gloris.jpg) |
| CV zum Download | [`files/CV_DanielGloris.pdf`](files/CV_DanielGloris.pdf) |

Die Markdown-Dateien (`.md`) in `_pages` kannst du wie Textdateien bearbeiten. In `_data` stehen die Angaben, aus denen die Website ihre Listen erzeugt. Für eine neue Veröffentlichung oder ein eingereichtes Manuskript kannst du in `_data/publications.yml` einen Eintrag aus dem passenden Abschnitt kopieren und die Angaben anpassen. Behalte dabei die Einrückung bei.

Ändere Ausbildungsdaten einmal unter `education` in `_data/profile.yml`. Die Startseite zeigt Titel, Hochschule und Zeitraum als Stichpunkte. Das Web-CV zeigt zusätzlich Angaben wie Dissertation und Betreuung. Die herunterladbare PDF ist eine separate Datei.

Alle Einträge unter `positions` erscheinen im Web-CV. Mit `homepage: true` zeigst du eine Position zusätzlich auf der Startseite an.

Sobald ein Replikationspaket verfügbar ist, ersetze den Platzhaltersatz in `_pages/replication.md` durch einen Eintrag wie diesen. Setze als Link die Projektadresse bei OSF oder Harvard Dataverse ein.

```markdown
- **Title of the publication** ([Replication materials on OSF](https://osf.io/))
```

Wenn du Porträt oder PDF ersetzt, behalte den Dateinamen bei oder passe den Eintrag `portrait` bzw. `cv` in `_data/profile.yml` an.

## Layout und Farben

- [`_layouts/academic.html`](_layouts/academic.html) bestimmt den Aufbau aller Seiten: Kopfzeile, Navigation, Profilspalte, Inhaltsbereich und Fußzeile.
- [`assets/css/academic.css`](assets/css/academic.css) bestimmt das Aussehen: Farben, Schrift, Abstände, Spaltenbreiten und mobile Darstellung.
- Die Farben stehen ganz oben in `:root`. `--paper` ist der Seitenhintergrund, `--surface` die Farbe von Kopf- und Fußzeile, `--line` die Farbe der Trennlinien, `--accent` die allgemeine Linkfarbe und `--doi-link` das Blau der DOI-Links.
- Die Kreisgröße steht unter `.author-profile` bei `--portrait-size`. Kleinere Größen für schmale Fenster stehen in den `@media`-Abschnitten. Mit einem kleineren Wert für `--portrait-zoom` zeigst du mehr vom Foto. `object-position` unter `.author-avatar-photo` verschiebt den Ausschnitt.
- In [`_includes/`](_includes/) liegen Bausteine für die Profil-Links, Veröffentlichungen und CV-Einträge.

## Technische Dateien

- [`_config.yml`](_config.yml) enthält den Website-Titel, die URL und die Build-Einstellungen.
- `Gemfile` und `Gemfile.lock` halten die Ruby-Abhängigkeiten fest. `package.json` enthält die Befehle für Build und Vorschau. `assets/fonts` und `assets/css/academicons.min.css` werden für die Profil-Icons verwendet.
- `_site` enthält die automatisch erzeugte Vorschau. Jekyll legt seinen Cache in `.jekyll-cache` ab; lokal installierte Ruby-Pakete können in `vendor` liegen. Diese Ordner werden nicht von Git verwaltet und sind nicht für manuelle Inhaltsänderungen gedacht.

Das Projekt basiert auf [Academic Pages](https://github.com/academicpages/academicpages.github.io). Die ursprüngliche Lizenz steht in [`LICENSE`](LICENSE).
