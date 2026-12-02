# AIOps Security

Überprüfung der Software Supply Chain und Umsetzung eines Guardrails für den in Auftrag 1 entwickelten Arbeitszeit- und Lohnrechner.

## Erklärvideos

- [Umsetzung Supply Chain Security](../medien/Stundenzettel_SupplyChainVulnerability_AnnaNikitaMueller.mp4)
- [Umsetzung Guardrail](./medien/UmsetzungGuardrail_AnnaNikitaMueller.mp4)

## 1. Supply Chain Security

### Auswahl der Sicherheitstools

| Tool | Einsatzbereich |
|---|---|
| pip-audit | Erkennung bekannter Sicherheitslücken in Python-Abhängigkeiten |
| Bandit | Erkennung unsicherer Programmierpraktiken im Python-Code |

Die beiden Tools ergänzen sich, da sie unterschiedliche Sicherheitsrisiken überprüfen.

### Setup

Im Projekt-Root mit aktivierter virtueller Python-Umgebung ausführen:

```bash
python -m pip install pip-audit bandit
```

### Überprüfung mit pip-audit

```bash
python -m pip_audit -r requirements.txt
```

Beim ersten Scan wurden 14 Einträge mit sieben unterschiedlichen Schwachstellen-IDs in Starlette festgestellt. Da FastAPI auf Starlette aufbaut, ist meine Anwendung indirekt betroffen.

Mittels Dry-Run wurde eine kompatible Versionenkombination ermittelt:

| Bibliothek | Vorher | Nachher |
|---|---|---|
| FastAPI | 0.115.0 | 0.165.0 |
| Starlette | 0.38.6 | 1.10.0 |

Nach der Anpassung der `requirements.txt` wurden die Abhängigkeiten installiert und erneut überprüft:

```bash
python -m pip install -r requirements.txt
python -m pip check
python -m pip_audit -r requirements.txt
```

**Ergebnis:**
- Keine Abhängigkeitskonflikte
- Keine bekannten Sicherheitslücken
- Lokaler Funktionstest erfolgreich

### Überprüfung mit Bandit

```bash
python -m bandit -r arbeitsstunden_info
```

**Ergebnis:** In 122 analysierten Codezeilen wurden keine Sicherheitsprobleme festgestellt.

### Automatisierung mit GitHub Actions

Als freiwillige Erweiterung habe ich die Sicherheitsüberprüfung mit GitHub Actions automatisiert.

Der Workflow führt pip-audit und Bandit bei folgenden Ereignissen aus:

- Push auf `dev` oder `main`
- Pull Request in Richtung `main`
- Jeden Montag um 07:30 Uhr UTC
- Manueller Start

Workflow: [security.yml](/.github/workflows/security.yml)

## 2. Umsetzung Guardrail

Zum Schutz vertraulicher Informationen bei der Kommunikation mit einem LLM habe ich im bereitgestellten Anonymizer zwei Regex-Regeln erstellt:

| Inputwert | Regex-Regel |
|---|---|
| Arbeitgeber | `(?i)(?<=arbeitgeber: )[^\r\n]+` |
| Stundenlohn | `(?i)(?<=Stundenlohn: )\d+(?:[.,]\d+)?` |

Zusätzlich wurde die bestehende Erkennung von E-Mail-Adressen, Telefonnummern, AHV-Nummern und IBAN aktiviert.

### Überprüfung

JanAI wurde mittels API-Key mit dem AI-Gateway verbunden und ein Test-Prompt mit den Eingabewerten meines Lohnrechners übermittelt.

**Ergebnis:** Die Maskierung war erfolgreich. JanAI löste jedoch eine Websuche nach einem Platzhalter aus, anstatt den Lohn zu berechnen.

### Grenzen

Regex-Regeln erkennen nur vordefinierte Zeichenmuster. Abweichende Schreibweisen oder Angaben im Fliesstext werden möglicherweise nicht erkannt. Eine mögliche Erweiterung wäre Named Entity Recognition (NER).

## Hilfsmittelverzeichnis

| Hilfsmittel | Verwendung | Betroffene Stellen |
|---|---|---|
| ChatGPT | Mentoring bei der Toolauswahl, Fehlerbehebung und Interpretation der Ergebnisse | Supply Chain Security |
| ChatGPT | Generierung und Erläuterung des Workflows | `security.yml` |
| ChatGPT | Strukturierung und sprachliche Überarbeitung | `README.md` |

## Anhang 1: Aufgabenfortschritt

- [x] Sicherheitstools recherchieren und auswählen
- [x] Python-Abhängigkeiten überprüfen
- [x] Erkannte Sicherheitslücken beheben
- [x] Erneuten Sicherheitsscan und Funktionstest durchführen
- [x] Python-Code mit Bandit überprüfen
- [x] Sicherheitsüberprüfung automatisieren
- [x] Guardrail umsetzen und testen
- [x] Grenzen des Guardrails analysieren
- [x] SHA-256-Hash der finalen ZIP-Abgabedatei erstellen und versenden