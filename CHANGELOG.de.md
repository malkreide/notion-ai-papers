# Änderungsprotokoll

🌐 [English](CHANGELOG.md) | [Deutsch](CHANGELOG.de.md)

Alle bemerkenswerten Änderungen an diesem Projekt werden in dieser Datei dokumentiert.

Das Format basiert auf [Keep a Changelog](https://keepachangelog.com/de/1.0.0/),
und dieses Projekt folgt [Semantic Versioning](https://semver.org/lang/de/).

## [Unreleased]

### Hinzugefügt
- Relation `Themen` (Themen-Hub): 1-3 Einträge nach dem Hauptbeitrag, mindestens ein Hub, enge Auslegung von AI Evaluation; `Primär-Hub` wird nie geschrieben
- Felder `Source Quality` und `Primary Source Link`; aktuelle Optionen für Topics und Zielgruppe

### Behoben
- `Reading Status` statt `Status`: Die alte Zuordnung schrieb "To Read" in das Statusfeld für Tools
- `Google Drive File` entfernt, das Feld gibt es nicht mehr; ein Drive-Link gehört neu in `PDF_Link`

## [1.1.0] - 2026-02-18

### Hinzugefügt
- Zweisprachige Dokumentation (Englisch + Deutsch)
- `README.md` (Englisch), `README.de.md` (Deutsch)
- `CONTRIBUTING.md` (Englisch), `CONTRIBUTING.de.md` (Deutsch)
- `INSTALLATION.md` (Englisch), `INSTALLATION.de.md` (Deutsch)
- `CHANGELOG.md` (Englisch), `CHANGELOG.de.md` (Deutsch)
- Sprachschalter-Links in allen Dokumentationsdateien

### Geändert
- Bisherige deutsche `README.md` verschoben zu `README.de.md`
- Bisherige deutsche `CONTRIBUTING.md` verschoben zu `CONTRIBUTING.de.md`
- Bisherige deutsche `INSTALLATION.md` verschoben zu `INSTALLATION.de.md`
- Bisherige deutsche `CHANGELOG.md` verschoben zu `CHANGELOG.de.md`
- Aktualisierte Dateistruktur-Dokumentation in beiden READMEs

### Unverändert
- `SKILL.md` bleibt auf Deutsch (operativer Skill für deutschsprachigen Kontext)
- `references/`-Dateien bleiben auf Deutsch
- `LICENSE` bleibt auf Englisch

## [1.0.0] - 2026-02-15

### Hinzugefügt
- Erstveröffentlichung des Notion AI Papers Skills
- Systematischer Paper-Analyse-Workflow (5-Schritte-Prozess)
- Multi-Source-Paper-Beschaffung (arXiv, DOI, ScienceDirect, Google Drive)
- Notion-Datenbankintegration mit strukturiertem Property-Mapping
- Automatisches Reporting mit Relevanzeinschätzung
- Fokusgebiet-Spezialisierungen (Bildung, Sonderpädagogik, Öffentliche Verwaltung, KI-Governance)
- Referenzdateien für User-Kontext und Notion-Felddefinitionen
- Optionales PDF-Analyzer-Hilfsskript
- Umfassende Dokumentation mit Installationsanleitungen
- MIT-Lizenz

### Features
- Automatische Metadaten-Extraktion aus Research-Papers
- Klassifikationssystem (Topics, UseCase, Zielgruppe)
- Qualitätskriterien für GL-taugliche Summaries
- Fehlerbehandlung für nicht zugängliche Papers und API-Fehler
- Schweizerische Rechtschreibung

### Dokumentation
- Vollständige SKILL.md mit detailliertem Workflow
- README mit Installations- und Nutzungsanweisungen
- Mitwirkungs-Richtlinien
- Installationsanleitung mit 4 Integrations-Optionen
- Änderungsprotokoll

---

## Zukünftige Versionen

### [1.2.0] - Geplant
- Zusätzliche Domänenanpassungen über Bildung/Verwaltung hinaus
- Erweiterte PDF-Analyse-Fähigkeiten
- Batch-Verarbeitung für mehrere Papers
- Erweiterte Notion-Feld-Unterstützung

### [2.0.0] - Roadmap
- Mehrsprachige SKILL.md (Deutsch, Englisch, Französisch)
- Automatische Paper-Entdeckung via RSS/API-Feeds
- Qualitätsbewertungs- und Empfehlungs-Engine
- Integration mit Literaturverwaltung (Zotero, Mendeley)
