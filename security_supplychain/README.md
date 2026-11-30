# AIOps Security – Supply Chain

Überprüfung der Software Supply Chain des in Auftrag 1 entwickelten Arbeitszeit- und Lohnrechners. Ziel ist es, bekannte Sicherheitslücken in externen Python-Abhängigkeiten zu erkennen und zu beheben sowie ergänzend den eigenen Python-Code auf unsichere Programmierpraktiken zu überprüfen.

## Auswahl der Sicherheitstools

Nach einer Recherche habe ich mich für zwei sich ergänzende Sicherheitstools entschieden:

| Tool | Einsatzbereich | Vorteile | Einschränkungen |
|---|---|---|---|
| pip-audit | Python-Abhängigkeiten | Einfache Installation, kein Benutzerkonto erforderlich | Auf Python-Pakete und bekannte Sicherheitslücken beschränkt |
| Bandit | Python-Quellcode | Erkennt unsichere Programmierpraktiken | Überprüft keine Bibliotheksversionen auf bekannte Sicherheitslücken |

**pip-audit:** Da ich für meine Anwendung unter anderem FastAPI, Pydantic und Uvicorn verwende, eignet sich pip-audit zur Überprüfung meiner externen Python-Abhängigkeiten. Zudem verwenden meine lokale Anwendung und das Cloud-Deployment auf render.com dieselbe `requirements.txt`.

**Bandit:** Da ich mich beim eigenständigen Programmieren von Claude mentoren liess, wollte ich ergänzend meinen Python-Code auf typische Sicherheitsprobleme überprüfen, insbesondere die Dateien `main.py` und `classes.py`.

### Kurzes Erklärvideo

- Umsetzung Supply Chain Security: ???

## Setup

Im Projekt-Root mit aktivierter virtueller Python-Umgebung ausführen:

```bash
python -m pip install pip-audit
python -m pip install bandit
```

## Überprüfung der Python-Abhängigkeiten mit pip-audit

```bash
python -m pip_audit -r requirements.txt
```

Beim ersten Scan wurden 14 Einträge mit sieben unterschiedlichen Schwachstellen-IDs in der Bibliothek Starlette (Version 0.38.6) festgestellt. Jede Schwachstellen-ID kam zweimal vor.

| Schwachstellen-ID | Korrigierte Version |
|---|---|
| PYSEC-2026-1943 | 0.40.0 |
| PYSEC-2026-1941 | 0.47.2 |
| PYSEC-2026-161 | 1.0.1 |
| PYSEC-2026-2281 | 1.1.0 |
| PYSEC-2026-2280 | 1.1.0 |
| PYSEC-2026-249 | 1.3.1 |
| PYSEC-2026-248 | 1.3.0 |

Starlette ist ein Webframework, auf dem FastAPI aufbaut. Obwohl ich Starlette nicht direkt in meinem Python-Code verwende, ist meine Anwendung von den Sicherheitslücken dieser Abhängigkeit betroffen.

### Behebung der Sicherheitslücken

Da FastAPI nur bestimmte Starlette-Versionen unterstützt, war eine isolierte Aktualisierung von Starlette nicht möglich. Deshalb habe ich zunächst eine Kopie der `requirements.txt` erstellt und die Installation neuerer Versionen mittels Dry-Run simuliert.

```powershell
Copy-Item requirements.txt requirements-security-test.txt

python -m pip install --dry-run --ignore-installed -r requirements-security-test.txt
```

Bei einem ersten Versuch blieb Starlette aufgrund der Versionsbeschränkung von FastAPI unverändert. Deshalb habe ich die Versionsanforderungen beider Bibliotheken angepasst. Der anschliessende Dry-Run ergab folgende kompatible Kombination:

| Bibliothek | Ursprüngliche Version | Version gemäss Dry-Run |
|---|---|---|
| FastAPI | 0.115.0 | 0.165.0 |
| Starlette | 0.38.6 | 1.10.0 |
| Uvicorn | 0.30.6 | 0.30.6 |

Nach der Übernahme der aktualisierten Anforderungen in die `requirements.txt` habe ich die Bibliotheken installiert und erneut überprüft.

```bash
python -m pip install -r requirements.txt
python -m pip check
python -m pip_audit -r requirements.txt
```

**Ergebnis:**

- Keine Abhängigkeitskonflikte (`No broken requirements found`).
- Keine bekannten Sicherheitslücken (`No known vulnerabilities found`).
- Die Anwendung funktioniert nach dem Update lokal weiterhin wie erwartet.

## Statische Codeanalyse mit Bandit

```bash
python -m bandit -r arbeitsstunden_info
```

| Überprüfung | Ergebnis |
|---|---|
| Analysierte Codezeilen | 122 |
| Übersprungene Dateien | 0 |
| Erkannte Sicherheitsprobleme | 0 |

Da Bandit keine Sicherheitsprobleme festgestellt hat, waren aufgrund dieses Scans keine Anpassungen am Python-Code notwendig.

## Kontinuierliche Sicherheitsüberprüfung mit GitHub Actions

Als freiwillige Erweiterung wollte ich lernen, wie sich Sicherheitsüberprüfungen automatisieren lassen. Dafür habe ich einen GitHub-Actions-Workflow erstellt, welcher pip-audit und Bandit automatisch auf einem Linux-Runner ausführt.

| Auslöser | Zeitpunkt der Überprüfung |
|---|---|
| Push | Bei einem Push auf `dev` oder `main` |
| Pull Request | Bei einem Pull Request in Richtung `main` |
| Schedule | Jeden Montag um 07:30 Uhr UTC (08:30 Uhr Schweizer Winterzeit) auf dem Standardbranch |
| Manueller Start | Über GitHub Actions |

Dadurch können auch neu bekannt gewordene Sicherheitslücken erkannt werden, ohne dass ich Änderungen an meinem Anwendungscode vornehme.

- Workflow: [`.github/workflows/security.yml`](/.github/workflows/security.yml)

## Hilfsmittelverzeichnis

| Hilfsmittel | Verwendung | Betroffene Stellen |
|---|---|---|
| ChatGPT | Schritt-für-Schritt-Mentoring bei der Auswahl der Sicherheitstools, Interpretation der Ergebnisse und Behebung der Sicherheitslücken | `requirements.txt`, pip-audit, Bandit |
| ChatGPT | Generierung und Erläuterung des GitHub-Actions-Workflows | `.github/workflows/security.yml` |
| ChatGPT | Erstellung der README-Dokumentation basierend auf eigenen Notizen und dem Projektverlauf | `README.md` |

## Anhang 1: Meine Learnings aus Auftrag 3

Mir war vor dieser Aufgabe nicht bewusst, dass meine Anwendung auch von Sicherheitslücken in Bibliotheken betroffen sein kann, die ich nicht direkt in meinem eigenen Code verwende. Am Beispiel von FastAPI und Starlette wurde deutlich, dass Sicherheitsupdates aufgrund bestehender Abhängigkeiten nicht immer isoliert durchgeführt werden können.

**Wichtigste Erkenntnisse:**

- Auch indirekte Bibliotheksabhängigkeiten können ein Sicherheitsrisiko darstellen.
- Mittels `--dry-run` kann ich die Kompatibilität von Bibliotheken überprüfen, bevor ich diese tatsächlich installiere.
- pip-audit und Bandit ergänzen sich, da sie unterschiedliche Sicherheitsrisiken untersuchen.
- Ein erfolgreicher Sicherheitsscan garantiert keine vollständige Sicherheit der Anwendung.
- Mit GitHub Actions kann ich wiederkehrende Sicherheitsüberprüfungen automatisieren, ohne diese jedes Mal manuell ausführen zu müssen.

## Anhang 2: Aufgabenfortschritt

- [x] Sicherheitstools recherchieren und auswählen
- [x] Python-Abhängigkeiten mit pip-audit überprüfen
- [x] Erkannte Sicherheitslücken beheben
- [x] Erneuten Sicherheitsscan und lokalen Funktionstest durchführen
- [x] Python-Code mit Bandit überprüfen
- [x] Kontinuierliche Sicherheitsüberprüfung mit GitHub Actions einrichten
- [ ] SHA-256-Hash der finalen ZIP-Abgabedatei erstellen und versenden