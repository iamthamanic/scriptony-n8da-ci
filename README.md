# scriptony-n8da-ci

**CI/CD Workflow für scriptonyapp**

Mit **clawcodingcheck** (deterministisch) + **shimwrappercheck** (AI Review) + Coverage Gate + Neue-Files-Regel.

---

## 🎯 Features

| Feature | Tool | Beschreibung |
|---------|------|-------------|
| **Deterministische Checks** | clawcodingcheck | ESLint, TypeScript, Tests, Security |
| **AI Code Review** | shimwrappercheck | Kimi k2.5 analysiert Architektur |
| **Coverage Gate** | Jest | Mindestens 70% Statements, 80% Lines |
| **Neue-Files-Regel** | Custom | Jede neue `.ts/.tsx` braucht Tests |
| **Security Scan** | npm audit | Bei jedem Push |
| **Auto-Fix** | clawcodingcheck | Ollama korrigiert Fehler automatisch |

---

## 📋 Workflow-Stages (9 Stages)

```
┌─────────────────────────────────────────────────────────────┐
│  STAGE 1: Install (npm ci)                                  │
│  STAGE 2: Lint (ESLint - 0 Fehler)                         │
│  STAGE 3: TypeCheck (tsc --noEmit)                          │
│  STAGE 4: Test (Jest + Coverage Report)                     │
│  STAGE 5: Coverage Gate (≥70% Statements, ≥80% Lines)      │
│  STAGE 6: Neue-Files-Check (Tests für neue Dateien)         │
│  STAGE 7: Build (Vite)                                      │
│  STAGE 8: Security Scan (npm audit)                         │
│  STAGE 9: AI Review (shimwrappercheck + Kimi k2.5)         │
└─────────────────────────────────────────────────────────────┘
```

---

## 🔧 Tools im Detail

### clawcodingcheck (Stages 1-8)
**Was:** Deterministische Qualitätsprüfung  
**Wann:** Jeder Push  
**Warum:** Schnell, zuverlässig, blockiert bei Fehlern

**Prüft:**
- ✅ ESLint (0 Fehler)
- ✅ TypeScript (keine Typfehler)
- ✅ Tests (alle müssen bestehen)
- ✅ Coverage (Thresholds)
- ✅ Security (npm audit)
- ✅ Build (Vite erfolgreich)

### shimwrappercheck (Stage 9)
**Was:** AI-basierte Code-Review  
**Wann:** Nach erfolgreichen Stages 1-8  
**Warum:** Erkennt Architektur-Probleme, Patterns, Best Practices

**Prüft:**
- 🤖 SOLID Principles
- 🤖 DRY/KISS Verletzungen
- 🤖 Code Smells
- 🤖 Architektur-Entscheidungen

**Output:** Report als PR-Kommentar (nicht blockierend)

---

## 🚨 Gates & Regeln

### Coverage Gate (Stage 5)
**Aktuelle Coverage:** 73.4% Statements, 85.52% Lines

**Thresholds:**
| Metrik | Minimum | Aktuell |
|--------|---------|---------|
| Statements | ≥70% | 73.4% ✅ |
| Branches | ≥30% | 30.76% ✅ |
| Functions | ≥30% | 30.76% ✅ |
| Lines | ≥80% | 85.52% ✅ |

**Regel:** PRs die Coverage senken werden blockiert.

### Neue-Files-Regel (Stage 6)
**Was passiert:**
- Prüft alle neuen `.ts/.tsx` Dateien im PR
- Für jede neue Datei: Muss `__tests__/*.spec.ts` haben
- Fehlt Test → PR wird blockiert

**Beispiel:**
```
Neue Datei:     src/features/upload/NewComponent.tsx
Erforderlich:   src/features/upload/__tests__/NewComponent.spec.tsx
```

---

## 🚀 Setup

### 1. Repository klonen
```bash
git clone https://github.com/iamthamanic/scriptony-n8da-ci.git
cd scriptony-n8da-ci
```

### 2. In n8n importieren
1. n8n öffnen → Workflows → Import from File
2. `templates/07-scriptony-combined.json` auswählen
3. Workflow aktivieren (Toggle oben rechts)

### 3. Credentials konfigurieren
In n8n: Settings → Credentials
- **SSH Credential:** Für Build-Server
- **HTTP Header Auth:** `GITHUB_TOKEN` für GitHub API
- **Telegram:** Bot Token für Notifications

### 4. GitHub Webhook einrichten
```bash
./scripts/setup-webhook.sh
```

Oder manuell:
- GitHub Repo → Settings → Webhooks
- Payload URL: `https://n8n-xpip.srv1492167.hstgr.cloud/webhook/scriptony-ci`
- Content type: `application/json`
- Events: `push`, `pull_request`

### 5. Testen
```bash
# Push zu scriptony
git push origin main

# Sollte CI auslösen
```

---

## 📊 Monitoring

| Kanal | Was |
|-------|-----|
| **GitHub Status** | Checks in jedem PR |
| **Telegram** | Erfolg/Fehler Benachrichtigungen |
| **n8n Executions** | Detaillierte Logs |

---

## 🆘 Troubleshooting

### Coverage Gate blockiert
```bash
# Coverage lokal prüfen
npm run test -- --coverage

# Coverage erhöhen: Neue Tests schreiben
```

### Neue-Files-Regel blockiert
```bash
# Fehlende Tests anzeigen
find src -name '*.ts' -o -name '*.tsx' | while read f; do
  testfile="${f%/*}/__tests__/$(basename $f .ts).spec.ts"
  [ ! -f "$testfile" ] && echo "Missing: $f"
done
```

### shimwrappercheck nicht verfügbar
- Wird übersprungen mit Warnung
- Optional: Auf Build-Server installieren

---

## 📁 Templates

| Template | Zweck |
|----------|-------|
| `02-node-template.json` | Basis Node.js CI |
| `05-quality-gate-template.json` | Nur shimwrappercheck |
| `07-scriptony-combined.json` | **Vollständiger Workflow** (empfohlen) |

---

## 🔗 Verwandte Repos

- **scriptony:** https://github.com/iamthamanic/scriptony
- **n8n-dev-actions-template:** https://github.com/iamthamanic/n8n-dev-actions-template

---

**Erstellt:** 2026-03-17  
**Version:** 1.0.0  
**Maintainer:** Raccoovaclaw
