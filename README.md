# Website von Daniel Gloris

## Jede Seite direkt bearbeiten

Alle Seitentexte und Listen stehen direkt in der jeweiligen Markdown-Datei (`.md`) im Ordner `_pages`.

| Seite | Datei |
| --- | --- |
| Startseite einschließlich Forschungsinteressen, Positionen und Ausbildung | [`_pages/about.md`](_pages/about.md) |
| Veröffentlichungen und eingereichte Manuskripte | [`_pages/publications.md`](_pages/publications.md) |
| Vorträge | [`_pages/talks.md`](_pages/talks.md) |
| Lehre | [`_pages/teaching.md`](_pages/teaching.md) |
| Replikationsmaterial | [`_pages/replication.md`](_pages/replication.md) |
| Web-CV einschließlich Positionen, Ausbildung und Workshops | [`_pages/cv.md`](_pages/cv.md) |
| Kontakt | [`_pages/contact.md`](_pages/contact.md) |

Öffne die Dateien in einem Texteditor und bearbeite sie als **reinen Text**. Falls du TextEdit verwendest, aktiviere „Format → In reinen Text umwandeln“. Beim Speichern die Dateiendung `.md` beibehalten.

- Überschriften beginnen mit `#`, `##` oder `###`.
- Stichpunkte beginnen mit `-`.
- `**Text**` wird fett, `*Text*` kursiv dargestellt.
- Links haben die Form `[Linktext](Adresse)`.
- Die Zeilen mit `{: ...}` bestimmen die Darstellung. Beim Bearbeiten eines Eintrags kannst du diese Zeilen beibehalten.
- Für einen neuen Vortrag oder eine neue Publikation kopiere einen vollständigen vorhandenen Eintrag und passe seinen Text und seine Links an.

Startseite und CV lassen sich unabhängig bearbeiten. Wenn eine Angabe auf mehreren Seiten vorkommt, aktualisiere sie in jeder dieser Dateien. Die PDF zum Herunterladen ersetzt du separat unter [`files/CV_DanielGloris.pdf`](files/CV_DanielGloris.pdf).

## Die linke Profilspalte

Die komplette Linkliste unter deinem Foto bearbeitest du in [`_includes/profile-links.md`](_includes/profile-links.md). Öffne sie als reinen Text. Jede Zeile ist ein Link, zum Beispiel:

```markdown
- [Google Scholar](https://scholar.google.de/citations?hl=de&user=6rN2R-oAAAAJ)
```

Ändere die Beschriftung in den eckigen Klammern und die Adresse in den runden Klammern. Die Reihenfolge der Zeilen bestimmt die Reihenfolge auf der Website. Zum Entfernen kannst du eine Zeile löschen oder auskommentieren:

```markdown
<!-- - [OSF](https://osf.io/75pga/) -->
```

OSF und ResearchGate sind bereits als auskommentierte Einträge vorbereitet. Um sie einzublenden, entferne die Kommentarzeichen `<!--` und `-->` um die betreffenden Zeilen. Die Linkliste wird auf allen Seiten verwendet. Die Symbole werden automatisch anhand der Linkadresse zugeordnet; du kannst die Beschriftungen frei ändern.

Name, Position, Universität und Foto stehen in [`_data/profile.yml`](_data/profile.yml). Die dortige E-Mail-Adresse wird für den Link in der Fußzeile verwendet. Die ausgeschriebene Adresse unter dem Foto bearbeitest du direkt in `profile-links.md`.

## Lokale Vorschau

Im Finder [`scripts/Website-Vorschau.command`](scripts/Website-Vorschau.command) doppelklicken. Die Startdatei startet die lokale Vorschau unter [127.0.0.1:4000](http://127.0.0.1:4000/). Das Terminalfenster mit dem laufenden Server offen lassen. Nach dem Speichern einer Änderung die Browserseite neu laden. Mit Ctrl+C beendest du den Server.

Alternativ im Projektordner `npm run dev` ausführen. `npm run build` baut die Website lokal. Bei Änderungen in `_config.yml` den Vorschau-Server neu starten.

## Menü und Gestaltung

- [`_data/navigation.yml`](_data/navigation.yml) enthält die Menüpunkte und ihre Reihenfolge.
- [`_layouts/academic.html`](_layouts/academic.html) bestimmt Kopfzeile, Profilspalte, Inhaltsbereich und Fußzeile.
- [`assets/css/academic.css`](assets/css/academic.css) bestimmt Farben, Schrift, Abstände und die Darstellung auf kleinen Bildschirmen.
- Die Farbwerte stehen oben unter `:root`. `--accent` bestimmt das Blau der Links, `--accent-hover` den dunkleren Ton beim Darüberfahren und `--doi-link` das Blau der DOI-Links. Die Links unter dem Foto verwenden `--ink` und bleiben auch beim Darüberfahren dunkelgrau.
- Unter `.author-profile` bestimmt `--portrait-size` die Breite des Fotos. `--portrait-ratio` legt das Seitenverhältnis fest (aktuell `4 / 5`), `--portrait-position` die Position des Bildausschnitts.
- Das Foto liegt unter [`images/daniel-gloris.jpg`](images/daniel-gloris.jpg). Alle Seiten verwenden dieselbe Tab-Icon-Datei [`favicon.ico`](favicon.ico), mit transparentem Hintergrund und DG in mehreren Größen. Die bisherige SVG-Vorlage bleibt unter [`images/favicon.svg`](images/favicon.svg) erhalten. Nach dem Ersetzen der ICO-Datei die Versionsnummer in `_layouts/academic.html` erhöhen, damit der Browser das neue Icon lädt.

## Technische Dateien

`_config.yml`, `Gemfile`, `Gemfile.lock` und `package.json` steuern den lokalen Build. `_site` ist die automatisch erzeugte Website. `.jekyll-cache` und `vendor` enthalten lokale Zwischendateien und Abhängigkeiten.

Das Projekt basiert auf [Academic Pages](https://github.com/academicpages/academicpages.github.io). Die Lizenz steht in [`LICENSE`](LICENSE).
