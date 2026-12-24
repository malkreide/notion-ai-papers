# Changelog

🌐 [English](CHANGELOG.md) | [Deutsch](CHANGELOG.de.md)

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Relation `Themen` (topic hub): 1-3 entries by main contribution, at least one hub, narrow use of the AI Evaluation hub; `Primär-Hub` is never written
- Fields `Source Quality` and `Primary Source Link`; current options for Topics and Zielgruppe

### Fixed
- `Reading Status` instead of `Status`: the old mapping wrote "To Read" into the status field meant for tools
- `Google Drive File` removed, the property no longer exists; a Drive link now goes into `PDF_Link`

## [1.1.0] - 2026-02-18

### Added
- Bilingual documentation (English + German)
- `README.md` (English), `README.de.md` (German)
- `CONTRIBUTING.md` (English), `CONTRIBUTING.de.md` (German)
- `INSTALLATION.md` (English), `INSTALLATION.de.md` (German)
- `CHANGELOG.md` (English), `CHANGELOG.de.md` (German)
- Language switcher links in all documentation files

### Changed
- Previous German `README.md` moved to `README.de.md`
- Previous German `CONTRIBUTING.md` moved to `CONTRIBUTING.de.md`
- Previous German `INSTALLATION.md` moved to `INSTALLATION.de.md`
- Previous German `CHANGELOG.md` moved to `CHANGELOG.de.md`
- Updated file structure documentation in both READMEs

### Unchanged
- `SKILL.md` remains in German (operational skill for German-speaking contexts)
- `references/` files remain in German
- `LICENSE` remains in English

## [1.0.0] - 2026-02-15

### Added
- Initial release of the Notion AI Papers Skill
- Systematic paper analysis workflow (5-step process)
- Multi-source paper retrieval (arXiv, DOI, ScienceDirect, Google Drive)
- Notion database integration with structured property mapping
- Automatic reporting with relevance assessments
- Focus area specializations (Education, Special Education, Public Administration, AI Governance)
- Reference files for user context and Notion field definitions
- Optional PDF analyzer helper script
- Comprehensive documentation with installation guides
- MIT License

### Features
- Automatic metadata extraction from research papers
- Classification system (Topics, UseCase, Target Audience)
- Quality criteria for GL-level summaries
- Error handling for inaccessible papers and API failures
- Swiss German spelling conventions

### Documentation
- Full SKILL.md with detailed workflow
- README with installation and usage instructions
- Contributing guidelines
- Installation guide with 4 integration options
- Changelog

---

## Future Versions

### [1.2.0] - Planned
- Additional domain adaptations beyond education/public administration
- Enhanced PDF analysis capabilities
- Batch processing for multiple papers
- Extended Notion field support

### [2.0.0] - Roadmap
- Multilingual SKILL.md (German, English, French)
- Automated paper discovery via RSS/API feeds
- Quality scoring and recommendation engine
- Integration with citation managers (Zotero, Mendeley)
