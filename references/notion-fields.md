# Notion Database Feldvorgaben

## Datenbank-URL
https://www.notion.so/hayal/d8d80ff0d3034736970ea9a9349b405c?v=04667a18c0bc417ab72132235edd9d69

## Feldstruktur

Stand 24.12.2026. Die Datenbank hat weitere Felder; hier stehen nur die für Papers relevanten.

### 1. Title (Text)
Vollständiger Titel des Papers

### 2. Reading Status (Select)
Standardwert: "To Read"
Optionen: Inbox, To Read, Reading, Read, Archived, Completed, Reference
Das Feld "Status" (Exploring, Using, Mastered, Discontinued) gilt für Tools und bleibt leer.

### 3. Rating (Select)
Wird vom User später selbst ausgefüllt
Feld leer lassen

### 4. Typ (Select)
Optionen: Paper, Article, Study, Course, Video
Primär: Paper für wissenschaftliche Publikationen

### 5. Topics (Multi-Select)
Optionen:
- Technik: NLP, Computer Vision, Machine Learning, LLM, Transformer, Deep Learning, Reinforcement Learning, Multimodal, Agentic AI, Generative AI, Automation
- Bildung: AI in Education, Bildung, AI Literacy, Educational Policy, Student Assessment, Assessment, Automated Grading, Teacher Training & Support, Classroom Applications, Learning Analytics, Educational Data Analytics, Data Privacy in Schools
- Übergreifend: AI Ethics, Governance, Organizational AI Adoption, Research, Evaluation

Auswahl:
- Wähle alle relevanten Topics
- Berücksichtige technische und anwendungsorientierte Perspektive

### 6. UseCase (Multi-Select)
Optionen: Research, Strategy, Implementation, Education, Analysis, Communication

**Definitionen:**
- **Education**: Unterricht, Lernprozesse, Sonderpädagogik
- **Strategy**: GL-Entscheidungen, Policy-Entwicklung, Thought Leadership
- **Implementation**: Konkrete Umsetzungsmöglichkeiten in Schulamt/Verwaltung
- **Analysis**: Datenbasierte Erkenntnisse, Evaluationen
- **Research**: Grundlagenforschung, wissenschaftliche Erkenntnisse
- **Communication**: Public Relations, Support, Media Relations, Journalism, Content Creation

### 7. Zielgruppe (Multi-Select)
Optionen: Executives, Developers, Researchers, Students, Educators, General

**Auswahlkriterien (1-3 primäre Zielgruppen):**
- **Executives**: GL-relevante, strategische Inhalte
- **Developers**: Technische Umsetzung, Implementierung
- **Researchers**: Wissenschaftliche Tiefe
- **Educators**: Lehrpersonen, Schulleitungen, pädagogische Fachstellen
- **General**: Breite Anwendbarkeit, niedrige Einstiegshürde

### 8. Summary (Text - Lang)
**Format (3-4 Sätze):**
1. Satz: Kernaussage/Forschungsfrage
2. 1-2 Sätze: Haupterkenntnisse/Resultate
3. Satz: Relevanz in einem oder mehreren dieser Bereiche:
   - Bildungskontext (Unterricht, Lernprozesse, Lehrerunterstützung)
   - Sonderpädagogik (individualisierte Förderung, Inklusion, adaptive Systeme)
   - Verwaltungseffizienz (Prozessoptimierung, Automatisierung, Ressourceneinsparung)
   - Strategische Positionierung (Thought Leadership, Policy-Entwicklung)
   - Marktchancen für AI-Startups (innovative Lösungen, neue Geschäftsmodelle)

**Qualitätskriterien:**
- Präzise, professionelle Sprache (Geschäftsleitungsebene)
- Konkrete Anwendungsfälle für Schulamt/Stadtverwaltung
- Potenzial für Verwaltungsdigitalisierung
- Relevanz für Sonderpädagogik
- Chancen für innovative Lösungsanbieter/Startups
- Policy- und Governance-Implikationen

### 9. Authors (Text)
Alle Autoren, als Text (kommasepariert)

### 10. Publication (Date)
Publikationsdatum im Format DD/MM/YYYY

### 11. Primary Source Link (URL)
Originalseite bei arXiv, DOI oder Publisher
Falls im PDF ersichtlich, sonst im Internet suchen

### 12. PDF_Link (URL)
Direkter Link zur Datei: PDF-Link der Quelle oder Google Drive Link. Gibt es keinen, leer lassen

### 13. NotebookLM (URL)
Leer lassen, wird vom User später ausgefüllt

### 14. Notes (Text - Lang)
Zusätzliche Informationen im Kontext der Rolle, die in keinem anderen Feld Platz hatten
Fokus auf:
- Verwaltungs-spezifische Implikationen
- Sonderpädagogik-Potenzial
- Implementierungshürden/-chancen
- Vergleich zu ähnlichen Ansätzen

### 15. LearningItems (Relation)
Leer lassen, wird vom User später ausgefüllt

### 16. Created (Created Time)
Automatisch von Notion ausgefüllt

### 17. Last edited (Last Edited Time)
Automatisch von Notion ausgefüllt

### 18. Source Quality (Select)
Optionen: Primärquelle, Institutionell, Fachmedium, Expert/Practitioner, Social/Newsletter, Unklar
Originalpapers und -studien sind "Primärquelle".

### 19. Themen (Relation zum Themen-Hub)
1-3 Einträge nach dem Hauptbeitrag, davon mindestens einer mit Typ "Hub". Auswahlregeln: SKILL.md, Schritt 3.

### 20. Primär-Hub (Formel) und Primär-Hub (manuell) (Relation)
Nie befüllen. Die Formel rechnet sich aus "Themen", die manuelle Relation ist die Handkorrektur des Users.

## Spezielle Aufmerksamkeitsbereiche

Papers zu folgenden Themen erfordern besondere Sorgfalt bei der Analyse:

- **AI in Public Administration** → UseCase: Strategy, Implementation
- **Adaptive Learning Systems** → Education, Sonderpädagogik-Relevanz betonen
- **Process Automation** → Verwaltungseffizienz-Potenzial hervorheben
- **AI Ethics & Governance** → Policy-Entwicklung, GL-Relevanz
- **Personalization at Scale** → Sonderpädagogik, individualisierte Förderung
- **Startup/Market Opportunity-Aspekte** → Marktpositionierung identifizieren
