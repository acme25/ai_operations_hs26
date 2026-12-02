# ai_operations_hs26

Repository für die Assignments im Modul «AI Operations» (Business AI, FHNW).

## Branches

Ich arbeite wie in der Praxis üblich mit zwei festen Branches:

- `main` – stabiler, abgabebereiter Stand
- `dev` – Entwicklung und Tests

Ab Auftrag 1.2 (Cloud) erweitere ich diesen Workflow um kurzlebige Feature-Branches und orientiere mich dabei an folgendem Modell:

![Branching-Modell mit main, dev und Feature-Branches](medien/GitBranches.png)

- `autocomplete` – Feature-Branch für den CSV-/Excel-Export der Berechnungen (in `dev` gemerged)
- `automl` - Azure ML Auftrag 2 (in `dev` gemerged)

So festige ich gleichzeitig meine Git-Kenntnisse im Terminal.

## Repository-Struktur

```text
ai_operations_hs26/
├── arbeitsstunden_info/        # Auftrag 1 – DevOps
├── traffic_volume_prediction/  # Auftrag 2 – Azure ML
├── security/                   # Auftrag 3 – AIOps Security
├── medien/                     # Videos und Dokumentation
└── .github/workflows/          # Automatisierte Sicherheitsscans
```

## Auftrag 1 – DevOps

Arbeitszeit- und Lohnrechner für mehrere Arbeitgeber, bereitgestellt als REST-API mit FastAPI – lokal sowie in der Cloud auf render.com.

- Render Webseite: https://ai-operations-hs26.onrender.com
- Details: [`arbeitsstunden_info/README.md`](./arbeitsstunden_info/README.md)

## Auftrag 2 – Azure Machine Learning

Prognose des stündlichen Verkehrsaufkommens auf der Interstate 94 mit Azure AutoML (LightGBM), bereitgestellt als Online Endpoint und abgefragt über ein Jupyter Notebook.

- Demo-Video: [`medien/Traffic_Volume_Prediction_Demo_AnnaNikitaMueller.mp4`](./medien/Traffic_Volume_Prediction_Demo_AnnaNikitaMueller.mp4)
- Details: [`azure_info/README.md`](traffic_volume_prediction/README.md)

## Auftrag 3 – Umsetzung Supply Chain Vulnerability (Security)

Sicherheitsüberprüfung des Arbeitszeit- und Lohnrechners mittels
pip-audit und Bandit, Behebung erkannter Sicherheitslücken und
Automatisierung der Sicherheitsüberprüfungen mit GitHub Actions.
Ergänzend wurde ein Guardrail zur Maskierung vertraulicher
Informationen mittels Regex-Regeln umgesetzt.

- [Demo-Video: Supply Chain Security](./medien/Stundenzettel_SupplyChainVulnerability_AnnaNikitaMueller.mp4)
- [Demo-Video: Guardrail](./medien/UmsetzungGuardrail_AnnaNikitaMueller.mp4)
- [Details](./security/README.md)

## Dokumentation

- [Schriftliche Dokumentation zu den Aufträgen 1–3 (PDF)](./medien/Dokumentation.pdf)

## Hilfsmittelverzeichnis

| Hilfsmittel | Verwendung |
|---|---|
| Claude | Mentoring beim eigenständigen Programmieren: Code-Reviews, Fehleranalyse, Diskussion von Design-Entscheidungen |
| Claude | Generierung der Web-Oberfläche nach eigenen Vorgaben («Vibe Coding») |
| Claude | Überarbeitung der Notebook-Texte und sichere Auslagerung des API-Keys in eine `.env`-Datei |
| Claude | Erstellung der README-Dokumentation auf Basis eigener Notizen über alle Aufträge |
| ChatGPT | Generierung von Datenvisualisierung im Auftrag 2 nach eigenen Vorgaben («Vibe Coding») |
| ChatGPT | Schritt-für-Schritt-Mentoring bei der Sicherheitsüberprüfung, Behebung von Sicherheitslücken und Einrichtung von GitHub Actions in Auftrag 3 |
| ChatGPT | Erstellung der README-Dokumentation für Auftrag 3 auf Basis eigener Notizen |


Die betroffenen Dateien pro Auftrag sind im jeweiligen Unter-README aufgeführt.
