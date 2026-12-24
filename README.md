# Gemeinsame Prüfungen

Die Prüfungen, die in mehreren meiner Repositorys gleich laufen, als wiederverwendbare Workflows für GitHub Actions. Versionen von Actions und gitleaks stehen nur hier.

| Workflow | Prüft | Eingaben |
| --- | --- | --- |
| `codeql.yml` | Quelltext mit CodeQL, ohne Build | `languages` |
| `gitleaks.yml` | die ganze Historie auf Schlüssel und Passwörter | |
| `npm-audit.yml` | `package-lock.json` auf bekannte Schwachstellen | `omit-dev`, `audit-level`, `node-version`, `working-directory` |
| `dependency-review.yml` | neue Abhängigkeiten eines Pull Requests auf Schwachstellen und Lizenzen | `allow-licenses`, `allow-dependencies-licenses`, `fail-on-severity` |

## Aufrufen

Auslöser, Rechte und Eingaben bleiben im jeweiligen Repository:

```yaml
jobs:
  secrets:
    name: gitleaks
    uses: BitShiftDev/.github/.github/workflows/gitleaks.yml@main
```

Auf GitHub heißt diese Prüfung „gitleaks / Prüfung“. Diesen Namen verlangt auch eine Branch-Regel. Wer hier einen Job umbenennt, muss deshalb die Regeln in den Repositorys anpassen.

Die Aufrufe zeigen auf `main`, damit eine neue Version nur hier gemergt werden muss. `selbsttest.yml` führt jeden Workflow im Pull Request einmal aus, bevor er für alle gilt.

Private Repositorys können alles aufrufen. CodeQL und Dependency Review sind dort aber kostenpflichtig.
