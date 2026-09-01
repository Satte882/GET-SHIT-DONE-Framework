# GSD – Anleitung zur Anwendung in neuen SaaS-Repositories

Der zentrale Punkt ist: **Du arbeitest nicht „im GSD-Repo“.** GSD wird als Tool-/Skill-Schicht in deinen Coding-Agenten installiert und dann **innerhalb deines neuen SaaS-Repos** gestartet.

## Das mentale Modell

```text
Dein Rechner
│
├── Codex
│    └── GSD Skills       ← einmal installieren
│
├── Repo: SaaS-A
│    ├── src/
│    ├── tests/
│    └── .planning/       ← GSD-Projektzustand für SaaS-A
│
├── Repo: SaaS-B
│    ├── src/
│    └── .planning/       ← eigener GSD-Zustand
│
└── GET-SHIT-DONE-Framework
     └── GSD-Quellcode    ← Framework selbst
```

GSD sitzt also **zwischen dir und Codex**, nicht als Bestandteil deiner SaaS-Anwendung.

---

# Beispiel: Du willst eine neue SaaS bauen

Nehmen wir an:

> SaaS: KI-gestützte Rechnungsprüfung für kleine Unternehmen.

Du legst zunächst ganz normal das Repo an:

```text
invoice-ai/
```

Git initialisieren bzw. von GitHub klonen und dieses Repo in Codex öffnen.

**Nicht** das GSD-Repo öffnen.

---

# Schritt 1 – GSD einmal für Codex installieren

Das aktuelle GSD sieht dafür den Installer vor:

```bash
npx @opengsd/get-shit-done-redux@latest
```

Der Installer fragt nach Runtime und Installationsart. Für Codex typischerweise:

```text
Runtime: Codex
Installation: global
```

Bei Codex landen die Skills anschließend unter:

```text
~/.codex/skills/gsd-*/
```

Danach Codex neu starten.

**Wichtig:** Das GitHub-Repo `Satte882/GET-SHIT-DONE-Framework` brauchst du dafür streng genommen gar nicht. Das ist eine Kopie des Framework-Quellcodes. Für die Nutzung ist die Installation des Packages sauberer.

---

# Schritt 2 – Neues SaaS-Repo in Codex öffnen

Dann steht Codex beispielsweise hier:

```text
C:\Users\...\GitHub\invoice-ai
```

Zu diesem Zeitpunkt könnte das Repo sogar praktisch leer sein:

```text
invoice-ai/
├── README.md
└── .git/
```

Jetzt kommt GSD erstmals ins Spiel.

---

# Schritt 3 – GSD-Projekt initialisieren

In Codex:

```text
$gsd-new-project
```

GSD fragt jetzt nicht:

> „Welche Datei soll ich schreiben?“

Sondern zunächst ungefähr:

```text
Was bauen wir?

Wer ist der Benutzer?

Welches Problem lösen wir?

Was muss das MVP können?

Was gehört ausdrücklich nicht hinein?

Welche technischen Randbedingungen gibt es?

Welche Anforderungen sind kritisch?
```

Danach erzeugt GSD im **SaaS-Repo**:

```text
invoice-ai/
│
├── .planning/
│   ├── PROJECT.md
│   ├── REQUIREMENTS.md
│   ├── ROADMAP.md
│   └── STATE.md
│
└── ...
```

Diese vier Dateien bilden die Kernartefakte:

- `PROJECT.md` – Projektdefinition und Zielbild
- `REQUIREMENTS.md` – strukturierte Anforderungen
- `ROADMAP.md` – Phasen und Umsetzungslogik
- `STATE.md` – persistenter Projektzustand

---

# Beispiel für eine SaaS

Aus:

> „Ich möchte eine SaaS bauen, in die Unternehmen Rechnungen hochladen und KI Auffälligkeiten erkennt.“

könnte GSD etwa strukturieren:

```text
PROJECT

KI-gestützte Rechnungsprüfung für KMU
```

und daraus Requirements:

```text
REQ-001 Benutzer kann PDF-Rechnung hochladen
REQ-002 System extrahiert Rechnungsdaten
REQ-003 System erkennt Duplikate
REQ-004 System erkennt ungewöhnliche Beträge
REQ-005 Benutzer sieht Begründung für Auffälligkeiten
REQ-006 Benutzer kann Prüfung bestätigen/ablehnen
REQ-007 Daten werden mandantengetrennt gespeichert
```

und anschließend eine Roadmap:

```text
Phase 1
SaaS-Grundgerüst + Auth

Phase 2
Upload + Dokumentenspeicherung

Phase 3
Rechnungsextraktion

Phase 4
AI-Prüfung

Phase 5
Review UI

Phase 6
Billing / Production Readiness
```

**Das ist der erste große Unterschied zu Vibe-Coding.**

Du sagst nicht sofort:

> „Codex, bau mir die App.“

sondern:

> „Wir definieren erst, was dieses System überhaupt ist.“

---

# Schritt 4 – Phase 1 konkretisieren

Dann beispielsweise:

```text
$gsd-discuss-phase 1
```

GSD nimmt Phase 1:

> SaaS-Grundgerüst + Auth

und klärt offene Entscheidungen.

Zum Beispiel:

```text
Frontend?
→ Next.js

Backend?
→ Next.js API / separate FastAPI?

Database?
→ PostgreSQL

Auth?
→ Clerk / Auth.js / Supabase?

Hosting?
→ Vercel?

Multi-Tenancy?
→ organization_id

UI?
→ shadcn/ui
```

Diese Entscheidungen landen in:

```text
.planning/phases/01-.../CONTEXT.md
```

Die Discuss-Phase hält deine Implementierungsentscheidungen fest, **bevor** der Planner daraus technische Arbeit macht.

---

# Schritt 5 – GSD erstellt den Umsetzungsplan

Dann:

```text
$gsd-plan-phase 1
```

Jetzt darf Codex recherchieren und planen.

Beispielsweise:

```text
01-01
Next.js Projekt initialisieren

01-02
PostgreSQL + ORM einrichten

01-03
Authentifizierung integrieren

01-04
Organization / Tenant Model

01-05
Dashboard Shell

01-06
Tests
```

Entscheidend: GSD lässt den Plan anschließend von einem **Plan-Checker** überprüfen.

Also nicht:

```text
LLM plant
↓
LLM führt blind aus
```

sondern:

```text
Planner
   ↓
Plan
   ↓
Plan Checker
   ↓
PASS?
 ├─ nein → überarbeiten
 └─ ja
      ↓
   Execute
```

---

# Schritt 6 – Codex bauen lassen

Jetzt erst:

```text
$gsd-execute-phase 1
```

GSD zerlegt unabhängige Pläne in Waves und startet dafür Executor-Agenten mit frischem Kontext. Tasks werden atomar committed.

Beispielsweise:

```text
Wave 1
├── Next.js Setup
└── DB Setup

Wave 2
├── Auth
├── Tenant Model
└── Dashboard

Wave 3
└── Integration
```

Das ist bereits deutlich mehr als:

> „Codex, mach weiter.“

---

# Schritt 7 – Ergebnis tatsächlich testen

Anschließend:

```text
$gsd-verify-work 1
```

GSD führt dich durch UAT/Acceptance Tests.

Zum Beispiel:

```text
[1] Kann ein Benutzer einen Account erstellen?
JA

[2] Kann er sich anmelden?
JA

[3] Wird ein Tenant erzeugt?
JA

[4] Kann User A Daten von User B sehen?
NEIN

[5] Funktioniert Logout?
JA
```

Wenn etwas nicht funktioniert, diagnostiziert GSD den Fehler und kann daraus einen neuen Fix-Plan erzeugen.

---

# Schritt 8 – GitHub / CI kommt danach

```text
                 GSD
                  │
       ┌──────────┴──────────┐
       │                     │
Product/Engineering      Codex Agents
       │                     │
       └──────────┬──────────┘
                  ↓
                Code
                  ↓
                 Git
                  ↓
              GitHub
                  ↓
          GitHub Actions
                  ↓
       Tests / Lint / Build
                  ↓
               Deploy
```

**GSD ersetzt GitHub Actions nicht.**

GSD kontrolliert im Wesentlichen:

> Wie kommt Codex von deiner Produktidee zu einem überprüften Code-Change?

GitHub Actions kontrolliert:

> Erfüllt der resultierende Code objektiv meine technischen Checks?

Das ergänzt sich.

---

# Schritt 9 – Ship

Nach erfolgreicher Verification:

```text
$gsd-ship 1
```

GSD kann daraus einen PR erzeugen inklusive:

- Summary
- Changes
- adressierte Requirements
- Verification
- wichtige Entscheidungen

Dann läuft die normale GitHub-CI.

---

# Danach Phase 2

Dann einfach:

```text
$gsd-discuss-phase 2

$gsd-plan-phase 2

$gsd-execute-phase 2

$gsd-verify-work 2

$gsd-ship 2
```

Dann Phase 3 usw.

Damit entwickelt sich die SaaS kontrolliert:

```text
                    PRODUCT
                       │
                $gsd-new-project
                       ↓
             REQUIREMENTS + ROADMAP
                       ↓
              ┌── PHASE 1 ──┐
              │ Discuss      │
              │ Plan         │
              │ Execute      │
              │ Verify       │
              │ Ship         │
              └──────┬───────┘
                     ↓
              ┌── PHASE 2 ──┐
              │ Discuss      │
              │ Plan         │
              │ Execute      │
              │ Verify       │
              │ Ship         │
              └──────┬───────┘
                     ↓
                    ...
```

---

# Zwei Fälle unterscheiden

## A. Neues, leeres SaaS-Repo

Direkt:

```text
$gsd-new-project
```

Das ist der normale Weg für ein neues Produkt.

## B. Es existiert bereits Code

Beispielsweise:

```bash
npx create-next-app
```

und es gibt bereits:

```text
src/
app/
package.json
prisma/
...
```

Dann zuerst:

```text
$gsd-map-codebase
```

und anschließend:

```text
$gsd-new-project
```

GSD analysiert dann zuerst Stack, Architektur und vorhandene Konventionen.

---

# Was passiert mit dem GSD-Repo?

Du musst **nicht**:

```text
SaaS-Repo
    ↓
GSD-Repo kopieren
    ↓
Framework-Dateien übernehmen
```

und auch nicht:

```text
git submodule add GSD
```

oder:

```text
SaaS/
├── gsd/
├── frontend/
└── backend/
```

Das wäre die falsche Architektur.

Stattdessen:

```text
                CODEX
                  │
            GSD installiert
                  │
       ┌──────────┼──────────┐
       ↓          ↓          ↓
     SaaS A     SaaS B     SaaS C
       │          │          │
 .planning/  .planning/  .planning/
```

**GSD ist dein Entwicklungswerkzeug. `.planning/` ist der projektspezifische Zustand. Deine SaaS selbst kennt GSD überhaupt nicht.**

---

# Für den Einstieg reichen sechs GSD-Kommandos

Von den vielen verfügbaren GSD-Kommandos reichen am Anfang diese sechs:

```text
1. $gsd-new-project

2. $gsd-discuss-phase N

3. $gsd-plan-phase N

4. $gsd-execute-phase N

5. $gsd-verify-work N

6. $gsd-ship N
```

Der Rest ist zunächst optional.

Damit wird aus:

```text
Idee
→ Codex
→ viel Code
→ nachbessern
→ CI
```

ein strukturierter Ablauf:

```text
Idee
→ Requirements
→ Roadmap
→ Entscheidungskontext
→ geprüfter Plan
→ Codex-Execution
→ Acceptance Verification
→ GitHub CI
→ PR
```

## Kurzform

**GSD ist die Orchestrierungsschicht zwischen Produktidee und GitHub-CI.**

- GSD strukturiert Anforderungen, Planung, Agentenarbeit und Verifikation.
- Codex setzt die geplanten Änderungen um.
- Git verwaltet die Änderungen.
- GitHub Actions prüft Build, Tests, Linting und weitere technische Gates.
- Die SaaS selbst bleibt unabhängig vom GSD-Framework.
