# 🛡️ Deployment Guard Action

[![Deployment Guard](https://api.pantevosystems.com/badge/2Yg2FpGsCnQ60zKgsURzH5fk3myKtoX5.svg)](https://deployment-guard.com/de)

Freigabe-Gate für Pull Requests von Menschen und KI-Agenten (Copilot, Claude, Cursor und andere). Regeln im Repo entscheiden, was automatisch rein darf, wer prüfen muss und was blockiert wird, mit Begründung am PR. Dazu ein deterministischer Risk Score von 0 bis 100. Kein Sprachmodell entscheidet, kein Quellcode verlässt die Pipeline.

**Von [PantevoSystems](https://pantevosystems.com)** · [English](README.md)

---

## Schnellstart

```yaml
- uses: actions/checkout@v4
  with:
    fetch-depth: 0

- name: Deployment Guard
  uses: PantevoSystems/deployment-guard-action@v1
  with:
    api-key: ${{ secrets.GUARD_API_KEY }}
```

> ⚠️ **Vollständige Historie nötig.** `fetch-depth: 0` verwenden (empfohlen). `fetch-depth: 2` reicht nur für Pushes mit einem einzigen Commit — bei Pushes mit mehreren Commits oder bei Pull Requests fehlt sonst der Basis-Commit. Die Action vergleicht gegen `github.event.before` (Push), `pull_request.base.sha` (Pull Request) oder `HEAD~1` (Fallback); über die Env-Variable `GUARD_DIFF_BASE` lässt sich die Basis überschreiben. Fehlt der Basis-Commit in einem flachen Clone, **schlägt der Schritt fehl**, statt still einen leeren Diff zu bewerten.

> 🏷️ **Tag-, Release- und `workflow_dispatch`-Deploys:** Diese Events liefern keinen brauchbaren „before“-Commit. Die Action fällt dann auf `HEAD~1` zurück und bewertet nur den letzten Commit. Im Log steht dann `[guard] WARNING: diff base fell back to HEAD~1` plus eine Workflow-Warnung. Für solche Deploys `GUARD_DIFF_BASE` setzen (z. B. auf den zuletzt deployten Tag oder SHA):
>
> ```yaml
> env:
>   GUARD_DIFF_BASE: ${{ steps.last-deploy.outputs.sha }}   # z. B. der vorherige Release-Tag
> ```

> 📌 **Pinning:** `@v1` (Major-Tag) referenzieren oder — für maximale Supply-Chain-Sicherheit — einen vollständigen Commit-SHA (`PantevoSystems/deployment-guard-action@<sha> # v1.x.y`). Niemals `@main`.

---

## Welche Daten die Action sendet

Pro Lauf geht eine JSON-Anfrage an `<api-url>/analyze`. Sie enthält:

- Repository-Name (`owner/repo`), Branch-Name und Commit-SHA
- die **Pfade** der geänderten Dateien (max. 500 Pfade, je max. 300 Zeichen) — **keine Dateiinhalte**
- Zeilen- und Dateizahlen des Diffs (Zeilen hinzugefügt / entfernt, geänderte Dateien)
- Kubernetes-/Helm-Flags: Anzahl geänderter Manifeste, single replica, missing PDB, Helm-Values geändert, Chart gebumpt
- Änderungen an Dependency-Dateien und Anzahl der Major-Version-Bumps
- Trefferzahlen aus Trivy, Semgrep und Checkov (sofern übergeben)
- Anzahl der Produktionsvorfälle der letzten 7 / 30 Tage (sofern übergeben)
- Repo-Typ-Indikatoren (Dockerfile, Python-/Node-Dependencies, Terraform, `setup.py` vorhanden: ja/nein)
- ab v1.9.0 Git-Kennzahlen als reine Zahlen: Anzahl betroffener Verzeichnisse, Streuung der Änderung, Anzahl der Personen und Commits, die diese Dateien im letzten Jahr geändert haben, bisherige Commits des Autors, Reverts und Hotfixes der letzten 7 / 30 Tage
- ab v1.9.0 die SHAs der Commits, die dieser Push per `git revert` rückgängig macht, und ob der Push ein Hotfix ist (Commit-Betreff beginnt mit `hotfix`). Damit wird gemessen, wie treffsicher frühere Scores waren.

- ab v1.10.0 die Policy-Datei `.github/deployment-guard.yml` (vom Basis-Commit) und die Namen erkannter KI-Agenten aus einer festen Liste

Nicht übertragen werden Quellcode, Diff-Inhalte, Dateiinhalte, Commit-Messages, Namen und E-Mail-Adressen. Die Git-Kennzahlen werden auf dem Runner berechnet; bei einem flachen Clone werden sie nicht gesendet.

Der Risk Score ist eine **deterministische Formel** — gleiche Eingabe, gleiches Ergebnis. Kein Sprachmodell ist an der Berechnung beteiligt. Den Erklärungstext erzeugt anschließend ein Sprachmodell von OpenAI aus den berechneten Faktoren und den geänderten Dateipfaden; auf den Score hat er keinen Einfluss.

---

## Freigabe-Gate für KI-generierte Änderungen

KI-Agenten öffnen inzwischen einen großen Teil der Pull Requests. Das Gate entscheidet **nach festen Regeln**, was automatisch rein darf, wer prüfen muss und was blockiert wird. Kein Sprachmodell entscheidet mit, kein Quellcode verlässt die Pipeline.

| Entscheidung | Label | Bedeutung |
|---|---|---|
| `auto_ok` | `dg:auto-ok` | Keine Regel ausgelöst |
| `review` | `dg:review` | Eine Person prüft |
| `two_reviewers` | `dg:two-reviewers` | Zwei Personen prüfen (Migrationen, Auth, CI, Infrastruktur, …) |
| `blocked` | `dg:blocked` | Der Schritt schlägt fehl (bei `fail-on-blocked: 'true'`) |

Jede Entscheidung steht mit Begründung im Log und in der Job-Zusammenfassung. Änderungen, die als Arbeit eines KI-Agenten erkannt werden (Copilot, Claude, Cursor, Devin, Codex, Jules, OpenHands, Aider, Amazon Q; anhand von Commit-Autoren, Co-Author-Zeilen und PR-Autor), brauchen standardmäßig mindestens ein Review. Die Erkennung ist eine Heuristik: Sie macht Regeln für Agenten strenger, sie ist keine Sicherheitsgrenze.

```yaml
on:
  pull_request:
  pull_request_review:
    types: [submitted, dismissed]
permissions:
  contents: read
  pull-requests: write   # Label + Reviews lesen
concurrency:
  group: dg-${{ github.event.pull_request.number }}
  cancel-in-progress: true
jobs:
  gate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - uses: PantevoSystems/deployment-guard-action@v1
        with:
          api-key: ${{ secrets.GUARD_API_KEY }}
          github-token: ${{ secrets.GITHUB_TOKEN }}
          enforce-reviews: 'true'
```

Mit `enforce-reviews: 'true'` schlägt der Check fehl, bis die nötigen Freigaben (1 bei `review`, 2 bei `two_reviewers`) **für den aktuellen Commit** vorliegen. Es zählen nur Personen mit Schreibrecht, nicht der PR-Autor, nicht die Commit-Autoren des PRs und keine Bots. `blocked` schlägt immer fehl. Der Check läuft bei jedem Review neu, API-Ausfälle lassen ihn scheitern (kein fail-open bei Pull Requests). Den Check im Branch-Schutz als **Pflicht** markieren.

Grenzen, die du kennen solltest:
- Ohne Pflicht-Check im Branch-Schutz ist das Gate nur eine Anzeige: Der Merge-Button bleibt trotz rotem Check aktiv. In **privaten** Repos gibt es Branch-Schutz und Rulesets bei GitHub erst ab einem bezahlten Plan (Pro, Team, Enterprise), in öffentlichen Repos auch im Free-Plan.
- Ein Pull Request kann den Workflow ändern, der das Gate ausführt. `.github/workflows/**` per CODEOWNERS mit „Require review from Code Owners“ schützen oder das Gate über Repository- bzw. Organisations-Rulesets als Pflicht-Workflow einbinden. Ohne das ist das Gate eine starke Voreinstellung, keine harte Grenze.
- Bei direkten Pushes stoppt nur `blocked`. Per Branch-Schutz sicherstellen, dass Änderungen über Pull Requests in den Default-Branch kommen.
- Pull Requests aus Forks bekommen keine Secrets, der Schritt scheitert dann am fehlenden API Key.

Ohne `enforce-reviews` sind Labels und Outputs nur Information: Branch-Schutz kann Reviews nicht abhängig von Labels verlangen.

Optionale Policy-Datei `.github/deployment-guard.yml` (alle Angaben optional, unbekannte Schlüssel werden abgelehnt):

```yaml
version: 1
max_lines_auto: 400          # größere Änderungen brauchen ein Review
major_bump: review           # auto_ok | review | two_reviewers | blocked
paths:
  blocked: ["secrets/**"]
  two_reviewers: ["**/migrations/**", ".github/workflows/**", "**/*.tf"]
  review: ["**/package.json"]
  auto_ok_only: ["docs/**"]  # nur hier geändert: kein Zeilenlimit
agent:
  auto_ok: false             # erkannte Agent-Änderungen brauchen ein Review
  max_lines_auto: 200
score:
  review_at: 30
  two_reviewers_at: 50
```

Die Policy wird vom **Basis-Commit** gelesen (bei Tag-, Release- und manuellen Läufen vom Default-Branch). Eine Änderung an der Policy kann ihre eigenen Regeln nicht lockern, das Gate verlangt dafür zwei Prüfer. Eine ungültige Policy fällt auf die Standardregeln zurück, die Entscheidung ist dann mindestens `two_reviewers`. Umbenennungen zählen als Löschen plus Anlegen, das Verschieben aus geschützten Pfaden wird also erkannt.

`gate-reasons` enthält Dateinamen aus dem Pull Request. Nur über `env:` verwenden, nie direkt in `run:`.

## Vollständiges Beispiel

```yaml
name: Deploy

on:
  push:
    branches: [ main, master ]

jobs:
  risk-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Deployment Guard
        id: guard
        uses: PantevoSystems/deployment-guard-action@v1
        with:
          api-key: ${{ secrets.GUARD_API_KEY }}
          fail-on-blocked: 'true'
          incidents-last-7d: '0'
          incidents-last-30d: '0'

      - name: Score anzeigen
        # Outputs über env übergeben — nie ${{ }} direkt in run: einsetzen
        env:
          SCORE: ${{ steps.guard.outputs.score }}
          STATUS: ${{ steps.guard.outputs.status }}
          VERDICT: ${{ steps.guard.outputs.verdict }}
        run: |
          echo "Score:   $SCORE"
          echo "Status:  $STATUS"
          echo "Verdict: $VERDICT"

  deploy:
    needs: risk-check
    runs-on: ubuntu-latest
    steps:
      - name: Deploy
        run: echo "Dein Deploy-Schritt hier"
```

---

## Mit Pipeline Security Stack (Team Plan)

Für vollständigen DevSecOps-Stack — Trivy + Semgrep + Checkov werden ausgeführt und Findings automatisch in den Risk Score gespeist:

```yaml
jobs:
  security:
    uses: PantevoSystems/pipeline-security-templates/.github/workflows/full-stack-with-guard.yml@v1.2.5
    permissions:
      contents: read
      security-events: write
      actions: read
    with:
      trivy-dockerfile: 'Dockerfile'
      semgrep-config: 'p/default'
      checkov-directory: '.'
    secrets:
      guard-api-key: ${{ secrets.GUARD_API_KEY }}
```

Templates: [PantevoSystems/pipeline-security-templates](https://github.com/PantevoSystems/pipeline-security-templates) (MIT-Lizenz)

---

## Inputs

| Input | Beschreibung | Pflicht | Standard |
|---|---|---|---|
| `api-key` | Deployment Guard API Key (leer → Schritt schlägt fehl) | ✅ | — |
| `fail-on-blocked` | Pipeline bei BLOCKED fehlschlagen lassen (nur `true`/`false` — jeder andere Wert lässt den Schritt fehlschlagen) | ❌ | `true` |
| `fail-open` | `true`: nur Ausfälle — API nicht erreichbar/Timeout, HTTP 429, HTTP 5xx oder ungültiger Body bei HTTP 200 — erzeugen eine Warnung, das Deployment läuft weiter. `false`: diese Fälle lassen den Schritt fehlschlagen. Alle anderen HTTP-Status schlagen immer fehl | ❌ | `true` |
| `api-url` | Basis-URL der API (muss `https://` sein) | ❌ | `https://api.pantevosystems.com` |
| `incidents-last-7d` | Produktionsvorfälle letzte 7 Tage (manuell angeben) | ❌ | `0` |
| `incidents-last-30d` | Produktionsvorfälle letzte 30 Tage (manuell angeben) | ❌ | `0` |
| `trivy-critical-cves` | Anzahl CRITICAL CVEs aus Trivy (CVSS ≥ 9.0) | ❌ | `0` |
| `trivy-high-cves` | Anzahl HIGH CVEs aus Trivy (CVSS 7.0-8.9) | ❌ | `0` |
| `semgrep-findings` | Gesamtanzahl Semgrep-Findings | ❌ | `0` |
| `semgrep-high-severity` | HIGH-Severity Semgrep-Findings (level=error) | ❌ | `0` |
| `checkov-failed-checks` | Fehlgeschlagene Checkov-Checks | ❌ | `0` |
| `checkov-critical-failures` | CRITICAL Checkov-Failures | ❌ | `0` |
| `diff-changed-paths` | Komma-separierte Liste geänderter Pfade (überschreibt die automatische Erkennung) | ❌ | — |
| `policy-file` | Gate-Policy, wird vom Basis-Commit gelesen | ❌ | `.github/deployment-guard.yml` |
| `github-token` | Token, um das `dg:*`-Label am Pull Request zu setzen (`pull-requests: write`) | ❌ | — |
| `label-pr` | Label setzen, wenn ein Token übergeben wird | ❌ | `true` |
| `enforce-reviews` | Check scheitert, bis die nötigen Freigaben für den aktuellen Commit vorliegen (braucht `github-token`) | ❌ | `false` |

Alle Zahlen-Inputs müssen nicht-negative ganze Zahlen sein — alles andere lässt den Schritt fehlschlagen.

---

## Fehlerverhalten (standardmäßig Advisory Gate)

| Situation | `fail-open: 'true'` (Standard) | `fail-open: 'false'` |
|---|---|---|
| API nicht erreichbar / Timeout | ⚠️ Warnung, Deployment läuft weiter | ❌ Schritt schlägt fehl |
| HTTP 429 (Analyse-Limit) | ⚠️ Warnung, Deployment läuft weiter | ❌ Schritt schlägt fehl |
| HTTP 5xx | ⚠️ Warnung, Deployment läuft weiter | ❌ Schritt schlägt fehl |
| HTTP 200 mit ungültigem Body (kein JSON, Status nicht PASS/WARN/BLOCKED, ungültiger Score) | ⚠️ Warnung, Deployment läuft weiter | ❌ Schritt schlägt fehl |
| `api-key` leer | ❌ immer Fehler | ❌ immer Fehler |
| HTTP 401/403 (ungültiger API Key) | ❌ immer Fehler | ❌ immer Fehler |
| HTTP 400/422 (Anfrage abgelehnt) | ❌ immer Fehler | ❌ immer Fehler |
| Jeder andere Status: 3xx-Redirect (wird nie verfolgt — der Key geht nicht weiter), 402, 404, 405, 407, 413, … | ❌ immer Fehler | ❌ immer Fehler |
| `fail-open` / `fail-on-blocked` nicht exakt `true` oder `false` | ❌ immer Fehler | ❌ immer Fehler |
| Basis-Commit fehlt (flacher Clone) | ❌ immer Fehler | ❌ immer Fehler |

Deployment Guard ist ein Advisory Gate: Ein Ausfall unserer API (Netzwerk, Timeout, 429, 5xx, kaputter 200-Body) stoppt nie eure Deployments. Alles andere — Fehlkonfiguration (fehlender oder falscher Key, ungültige Eingaben, falsche `api-url`, Proxy oder Redirect) — schlägt immer fehl, damit das Gate nicht versehentlich umgangen wird. Wer ohne Score nie deployen will, setzt `fail-open: 'false'`.

---

## Outputs

| Output | Beschreibung |
|---|---|
| `score` | Risk Score (0–100) |
| `verdict` | LOW RISK / MEDIUM RISK / HIGH RISK / CRITICAL RISK |
| `status` | PASS / WARN / BLOCKED |
| `explanation` | Erklärung des Scores in verständlicher Sprache |
| `gate-decision` | `auto_ok` / `review` / `two_reviewers` / `blocked` |
| `gate-reasons` | Gründe der Entscheidung, eine pro Zeile |

---

## Was wird automatisch erkannt?

Die Action erkennt folgende Faktoren automatisch aus dem Git-Diff:

### Diff-Komplexität
- Anzahl geänderter Zeilen (hinzugefügt + entfernt)
- Anzahl geänderter Dateien (Binärdateien zählen als geänderte Datei ohne Zeilenzahl)

> 🔒 **`.gitattributes` kann keine Änderungen verstecken.** Alle Diffs laufen mit deaktivierten Repo-Attributen (`attr.tree` = leerer Baum, git ≥ 2.40). Ein `* -diff` oder `binary` in `.gitattributes` drückt die Zeilenzahlen also nicht auf 0. Eine geänderte `.gitattributes` wird im Log markiert.

### Kubernetes-Risiko
Erkennt echte K8s-Manifeste anhand des `kind:` Feldes. Ausgeschlossen werden:
- GitHub Actions Workflows (`.github/`)
- `action.yml` / `action.yaml`
- Helm Templates (`templates/`)

Erkannte Risiken:
- Anzahl geänderter K8s-Manifeste
- `replicas: 1` in einem Deployment → Single Replica Flag
- Deployment vorhanden aber kein `PodDisruptionBudget` → Missing PDB Flag

### Helm-Parameter
- `helm_values_changed` — YAML-Dateien mit `image:`, `tag:`, `replicaCount:` oder `resources:`
- `helm_chart_bumped` — `Chart.yaml` oder `Chart.yml` geändert

### Dependency-Änderungen
Erkennt Änderungen an:
`package.json`, `requirements.txt`, `go.mod`, `pom.xml`, `Gemfile`, `Cargo.toml`, `yarn.lock`, `package-lock.json`

> Dieser Faktor misst, **wie stark** sich die Dependencies bewegt haben — nicht, ob die neuen Versionen sicher sind. Bekannte Schwachstellen deckt der Pipeline-Findings-Teil weiter unten ab.

### Major Version Bumps
Erkennt Major-Upgrades automatisch in:
- `package.json` — Hauptversionsnummern verglichen
- `requirements.txt` — `==X.y.z` Versionsnummern verglichen
- `go.mod` — `/vX` Module-Pfade verglichen

### Fehlerhistorie
Für den aktuellen Score (1.0) **nicht** automatisch erkannt — manuell übergeben. Ab v1.9.0 zählt die Action zusätzlich Reverts und Hotfixes der letzten 7 / 30 Tage aus der Git-Historie; die kommende Score-Version 2.0 nutzt davon den höheren Wert:

```yaml
- name: Deployment Guard
  uses: PantevoSystems/deployment-guard-action@v1
  with:
    api-key: ${{ secrets.GUARD_API_KEY }}
    incidents-last-7d: '2'
    incidents-last-30d: '5'
```

### Pipeline-Findings (optional)
Werden **nicht** automatisch erkannt — werden über die [Pipeline Security Templates](https://github.com/PantevoSystems/pipeline-security-templates) durchgereicht. Im Standalone-Setup einfach weglassen, dann sind alle Felder 0.

Felder: `trivy-critical-cves`, `trivy-high-cves`, `semgrep-findings`, `semgrep-high-severity`, `checkov-failed-checks`, `checkov-critical-failures`

---

## Score-Logik

| Score | Verdict | Status |
|---|---|---|
| 0–49 | LOW RISK | ✅ PASS |
| 50–74 | MEDIUM RISK | ⚠️ WARN |
| 75–84 | HIGH RISK | ❌ BLOCKED |
| 85–100 | CRITICAL RISK | ❌ BLOCKED |

### Gewichtung der Faktoren

Jeder Faktor wird für sich auf einer Skala von 0 bis 100 berechnet. Wie stark er in den Gesamtscore einfließt, hängt vom Kontext des Repositories ab:

| Modus | Diff | K8s | Dependencies | Fehlerhistorie | Findings |
|---|---|---|---|---|---|
| ohne K8s, ohne Findings | 42% | — | 32% | 26% | — |
| mit K8s, ohne Findings | 30% | 30% | 20% | 20% | — |
| ohne K8s, mit Findings | 36% | — | 27% | 22% | 15% |
| mit K8s, mit Findings | 26% | 26% | 17% | 16% | 15% |

Das sind die Standardwerte. Wird der Repo-Typ erkannt, überschreiben typspezifische Gewichtungen diese Tabelle — in einem Infrastructure-Repo zählt Kubernetes bis zu 55 Prozent, in einer Library zählen Dependencies bis zu 50 Prozent.

Die Gewichte passen sich dem Kontext an. Ein Frontend-Repo ohne Kubernetes bekommt damit einen genauso fairen Score wie ein Full-Stack-Repo mit Helm und Pipeline-Scans.

> Diese Werte beschreiben **Scoring-Formel v1.0**. Jede Analyse hält fest, welche Formelversion sie erzeugt hat — ein Score von vor Monaten bleibt damit nachvollziehbar, auch wenn sich die Formel später ändert.

**Repo-Historie als Kontext:** Bei jeder Analyse wird der aktuelle Score mit dem Median und Trend früherer Analysen desselben Repositories abgeglichen. Liegt der Score deutlich über dem Median, geht er leicht nach oben (max. +5). Folgt er dem üblichen Muster, kann er sich um wenige Punkte abmildern (max. -3). Ab 5 historischen Analysen aktiv.

### Adjustment-Layer

Auf den Basis-Score werden vier zusätzliche Layer angewendet:

| Layer | Auswirkung | Beschreibung |
|---|---|---|
| Repo-Historie | -3 bis +5 | Vergleich mit Median/Trend früherer Analysen |
| Time-Awareness | bis +25 | Friday-PM, Wochenende und Late-Night-Deploys = höheres Risiko |
| Pfad-Klassifizierung | -5 bis +20 | High-Risk-Pfade (`auth/`, `migrations/`) riskanter als `docs/`, `tests/` |
| Repo-Typ | überschreibt Gewichtung | Frontend / Backend-API / Infra / Library — automatisch erkannt |

**Repo-Typ wird automatisch erkannt:**
- `Dockerfile` + Python-Deps → Backend-API
- `package.json` ohne Dockerfile → Frontend
- Terraform-Files (`.tf`) → Infrastructure
- `setup.py` ohne Dockerfile → Library
- Sonst → Unknown (Standard-Gewichtung)

Die Action sendet diese Indikatoren automatisch ans Backend — keine manuelle Konfiguration nötig.

---

## Häufige Probleme

### K8s-Score ist 0 obwohl Manifeste geändert wurden

Die Action erkennt K8s-Manifeste anhand des `kind:` Feldes. Prüfe:
- Enthält deine YAML-Datei `kind: Deployment` / `kind: Service` etc.?
- Liegt die Datei nicht in `.github/` oder `templates/`?
- Ist `fetch-depth: 0` bei `actions/checkout` gesetzt?

### Score ist immer LOW obwohl viel geändert wurde

Fehlerhistorie (`incidents-last-7d`, `incidents-last-30d`) ist standardmäßig 0. Wenn dein Team Produktionsvorfälle hat, übergib diese manuell.

### Pipeline schlägt nicht fehl bei BLOCKED

Stelle sicher, dass `fail-on-blocked: 'true'` gesetzt ist (Standardwert). Und `continue-on-error: true` darf nicht gesetzt sein, wenn der Gate greifen soll.

---

## Debug-Output

Die Action gibt alle erkannten Werte vor dem API-Call aus:

```
  [guard] diff_lines_added:     245
  [guard] diff_lines_removed:   88
  [guard] diff_files_changed:   12
  [guard] k8s_manifests:        3
  [guard] single_replica:       true
  [guard] missing_pdb:          true
  [guard] helm_values_changed:  1
  [guard] helm_chart_bumped:    false
  [guard] dependency_updates:   2
  [guard] major_version_bumps:  1
  [guard] incidents_7d:         0
  [guard] incidents_30d:        0
  [guard] trivy_critical:       0
  [guard] trivy_high:           0
  [guard] semgrep_findings:     0
  [guard] semgrep_high:         0
  [guard] checkov_failed:       0
  [guard] checkov_critical:     0
  [guard] changed_paths:        app/auth/login.py,docs/readme.md
  [guard] has_dockerfile:       true
  [guard] has_python_deps:      true
  [guard] has_node_deps:        false
  [guard] has_terraform:        false
  [guard] has_setup_py:         false
```

Nach der Analyse folgt die Score-Aufschlüsselung — jeder Faktor mit Wert, Gewicht und Beitrag, dazu der Modus und die angewendeten Adjustments.

---

## API Key holen

1. [deployment-guard.com/signup](https://deployment-guard.com/de/signup) → Free Plan (kostenlos, keine Kreditkarte)
2. API Key als GitHub Secret anlegen: **Settings → Secrets and variables → Actions → New repository secret → `GUARD_API_KEY`**
3. Action einbinden — fertig

---

## Score-Badge

Zeig den letzten Risk Score deines Repositories direkt in der README — so wie oben auf dieser Seite:

```markdown
[![Deployment Guard](https://api.pantevosystems.com/badge/DEIN-TOKEN.svg)](https://deployment-guard.com/de)
```

Den Badge legst du im [Dashboard](https://deployment-guard.com/de/dashboard) unter **Einstellungen → Integrationen → Score-Badge** an und kopierst das fertige Markdown. Die Farbe folgt deinen eigenen Schwellenwerten — grün unterhalb von WARN, orange dazwischen, rot ab BLOCKED.

Die URL enthält einen zufälligen Token. Weder Repository-Name noch Account lassen sich daraus ableiten, sichtbar ist ausschließlich der aktuelle Score. Über das Dashboard lässt sich ein Badge jederzeit widerrufen.

---

## Links

- 🌐 [deployment-guard.com](https://deployment-guard.com/de)
- 📊 [Dashboard](https://deployment-guard.com/de/dashboard)
- 🚀 [API Key holen](https://deployment-guard.com/de/signup)
- 📧 [support@pantevosystems.com](mailto:support@pantevosystems.com)