# scriptony-n8da-ci

**CI/CD Workflow für scriptonyapp**

Mit Coverage Gate (70%) und Neue-Files-Regel (Tests erforderlich).

---

## 🎯 Features

| Feature | Beschreibung |
|---------|-------------|
| **Coverage Gate** | Mindestens 70% Statements, 80% Lines |
| **Neue-Files-Regel** | Jede neue `.ts/.tsx` Datei braucht Tests |
| **Security Scan** | npm audit bei jedem Push |
| **Quality Gate** | ClawCodingCheck (95% Score) |
| **Bundle Size** | Überwachung der Build-Größe |

---

## 📋 Workflow-Stages

```
1. Install (npm ci)
2. Lint (ESLint)
3. TypeCheck (tsc --noEmit)
4. Test (Jest + Coverage)
5. Coverage Gate (70% Threshold)
6. Neue-Files-Check (Tests erforderlich)
7. Build (Vite)
8. Quality Gate (ClawCodingCheck)
9. Security Scan (npm audit)
```

---

## 🚨 Coverage Gate

**Aktuelle Coverage:** 73.4% Statements, 85.52% Lines

**Thresholds:**
- Statements: ≥70%
- Branches: ≥30%
- Functions: ≥30%
- Lines: ≥80%

**Regel:** PRs die Coverage senken werden blockiert.

---

## 📝 Neue-Files-Regel

**Was passiert:**
- Bei jedem PR: Prüfung auf neue `.ts/.tsx` Dateien
- Für jede neue Datei: Muss `__tests__/*.spec.ts` haben
- Fehlt Test → PR wird blockiert mit Kommentar

**Beispiel:**
```
Neue Datei: src/features/upload/NewComponent.tsx
Erforderlich: src/features/upload/__tests__/NewComponent.spec.tsx
```

---

## 🔧 Konfiguration

Siehe `workflow-config.json` für Details.

**Wichtige Einstellungen:**
- `coverage_gate.threshold` — Coverage Mindestwerte
- `new_files_check.pattern` — Welche Dateien prüfen
- `quality_gate.min_score` — ClawCodingCheck Score (95%)

---

## 🚀 Setup

### 1. In n8n importieren

1. n8n öffnen → Workflows → Import from File
2. `templates/02-node-template.json` auswählen
3. Anpassen: Webhook URL, Secrets

### 2. GitHub Webhook einrichten

```bash
./scripts/setup-webhook.sh iamthamanic/scriptony
```

### 3. Secrets in n8n

- `GITHUB_TOKEN` → Für Status API
- `TELEGRAM_BOT_TOKEN` → Für Notifications (optional)

---

## 📊 Monitoring

- **GitHub Status Checks** → In jedem PR sichtbar
- **Telegram** → Bei Fehlern (optional)
- **n8n Executions** → Detaillierte Logs

---

## 🆘 Troubleshooting

**Problem:** Coverage Gate blockiert trotz guter Tests  
**Lösung:** Prüfe `coverage/` Ordner, ggf. Threshold in `workflow-config.json` anpassen

**Problem:** Neue-Files-Regel blockiert zu streng  
**Lösung:** `exclude` Pattern in `new_files_check` erweitern

---

**Erstellt:** 2026-03-17  
**Für:** scriptonyapp  
**Maintainer:** Raccoovaclaw
