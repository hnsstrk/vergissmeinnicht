# Vergissmeinnicht

[![CI](https://github.com/hnsstrk/vergissmeinnicht/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/hnsstrk/vergissmeinnicht/actions/workflows/ci.yml)
[![Latest release](https://img.shields.io/github/v/release/hnsstrk/vergissmeinnicht?sort=semver)](https://github.com/hnsstrk/vergissmeinnicht/releases/latest)
[![License: MIT](https://img.shields.io/github/license/hnsstrk/vergissmeinnicht)](LICENSE)

Nativer macOS-Client für [Taskwarrior](https://taskwarrior.org) 3.x, basierend
auf [TaskChampion](https://github.com/GothenburgBitFactory/taskchampion).
SwiftUI-Frontend, Rust-Core via UniFFI, sandboxed, App-Store-tauglich.

🇬🇧 [English version](README.md)

![Vergissmeinnicht — Heute-Ansicht](docs/screenshots/main.png)

## Features

- **Sidebar-Perspektiven** — Eingang · Zu erledigen · Heute · Überfällig · Bald
  fällig · Wartend · Geplant · Alle · pro Projekt · pro Tag. Mit Counts und
  Drop-Targets.
- **Volltextsuche mit Operatoren** (⌘F) — durchsucht Titel, Projekt, Tags und
  Annotationen über den gesamten Bestand (pending, completed, recurring).
  Unterstützt AND, Quoted-Phrases sowie die Operatoren `projekt:`, `tag:`,
  `status:` (deutsche und englische Aliase). Bei aktiver Suche wird der
  Sidebar-Filter ignoriert.
- **Gespeicherte Suchen** (⇧⌘D) — Suchanfragen unter einem Namen sichern und
  in der Sidebar zwischen System-Filtern und Projekten pinnen. Rechtsklick zum
  Umbenennen oder Löschen. Die Sektion erscheint erst nach der ersten
  gespeicherten Suche.
- **Monatskalender** (⇧⌘K, *Ansicht ▸ Kalender*) — GUI-Gegenstück zu Taskwarriors
  `task calendar`. Monatsraster ausschließlich mit nativen Feldern: `due` als Chip
  am Tag, eine `scheduled`→`due`-Spanne als mehrtägiger Balken, Recurring-Tasks
  pro Vorkommen wiederholt. Chips mit „+N"-Überlauf; Klick auf einen Tag öffnet
  ein Agenda-Popover, Klick auf eine Aufgabe das Detail. Dazu eine konfigurierbare
  **Vorschau** über der Aufgabenliste (Einstellungen ▸ *Vorschau*): tagesgruppierte
  **Agenda** oder kompakter **Wochen-Streifen** mit Tages-Counts — beide mit
  Kalenderwochen-Trennern (KW) und wählbarem Bereich (3/7/14 Tage oder
  diese-und-nächste Woche).
- **Quick Capture** (⌘N) — fokussiertes Eingabe-Sheet mit Titel, Notizen, Projekt,
  Tags, Fälligkeit, Priorität, Wiederholung. Alternativ Token-Syntax (`+tag
  project:foo due:tomorrow`).
- **Detail-Editor** in eigenem Fenster — Titel, Projekt, Tags, Fälligkeit,
  Geplant ab, Priorität, Wiederholung, Notizen (mit Markdown-Rendering).
- **Detailspalte** (⌥⌘0, *Ansicht ▸ Detailspalte anzeigen*) — optionale
  Lesespalte im Mail-Stil rechts der Aufgabenliste, die die selektierte Aufgabe
  inline zeigt (derselbe Editor wie im Fenster). Bei Mehrfachauswahl werden
  alle selektierten Aufgaben aufgelistet, und Projekt, Tags, Fälligkeit,
  Geplant ab und Priorität lassen sich in Masse bearbeiten
  („Mehrere Werte"-Konvention: einheitliche Werte werden angezeigt, gemischte
  Felder bleiben leer und ausgegraut), dazu Bulk-Aktionen; Doppelklick öffnet
  weiterhin das separate Fenster.

  ![Vergissmeinnicht — Detailspalte](docs/screenshots/detail-column.png)
- **Multi-Selection** mit Bulk-Erledigt / Löschen / Projekt / Tag / Priorität /
  Fälligkeit über Kontextmenü, mit nativem `contextMenu(forSelectionType:)`.
- **Drag & Drop** Tasks auf Projekte, Tags oder Eingang (löscht Projekt + Tags).
- **Abhängigkeitsbaum** (*Ansicht ▸ Abhängigkeiten als Baum*, auch im
  Sortiermenü, standardmäßig aus) — ordnet Aufgaben entlang von Taskwarriors
  nativem `depends`: oben die Voraussetzung (was zuerst erledigt werden muss),
  darunter gleichmäßig eingerückt die Aufgaben, die von ihr abhängen, mit
  Aufklapp-Pfeil und einem dezenten Balken in der Akzentfarbe entlang jeder
  Gruppe. Es zählen nur offene Voraussetzungen: Erledigte blockieren nicht
  mehr (wie bei `task blocked`) und bilden deshalb keine Gruppe. Eine Aufgabe,
  die von mehreren offenen abhängt, erscheint einmal vollständig und sonst als
  kleine Verweiszeile mit einem Pfeil in Richtung der Hauptzeile;
  Abhängigkeitszyklen werden markiert. Offene Voraussetzungen, die in der
  aktuellen Ansicht nicht sichtbar sind, erscheinen als ausgegraute
  „nicht in dieser Ansicht"-Kopfzeile über ihren abhängigen Aufgaben.
  Tooltips erklären die Zeilen. Zweige
  auf-/zuklappen, mit ← / → wie im Finder. Reine Darstellung — es wird nichts
  geschrieben.
- **Abhängigkeiten per Drag & Drop** — Aufgabe B auf Aufgabe A ziehen, damit B
  von A abhängt (in der flachen Liste und im Baum; Mehrfachauswahl möglich;
  Zyklen werden abgelehnt; Hinweis während des Ziehens). In der Detailansicht
  fügt ein Such-Popover (nach #ID, Titel oder Projekt; ↑/↓/↩/Esc; nur offene
  Aufgaben, keine Zyklen) eine Abhängigkeit hinzu, und Abhängigkeiten werden mit
  ihrer `#ID` aufgelistet. Hinzufügen und Entfernen von Abhängigkeiten lässt
  sich mit ⌘Z / ⇧⌘Z rückgängig machen.
- **Dringlichkeits-Sortierung** — Sortierung nach Taskwarriors Urgency
  (höchste zuerst, wie `task next`), berechnet mit den Standard-Koeffizienten.
  Solange aktiv, zeigt jede Zeile einen Urgency-Chip, und die Detailansicht
  zeigt den Wert schreibgeschützt. Eigene `.taskrc`-Koeffizienten werden nicht
  gelesen (Sandbox).
- **Wiederkehrende Aufgaben** — daily / weekly / monthly / yearly + `Nd / Nw /
  Nm / Ny`. Erledigen einer Recurring-Task erzeugt atomar die nächste Instanz.
- **Snooze / Wait** — Aufgaben verschieben; sie erscheinen unter „Wartend"
  statt Heute zu verstopfen.
- **Tag- und Projekt-Management** — Rechtsklick in der Sidebar zum Umbenennen
  oder vollständigen Entfernen aus allen Tasks.
- **Notifications** — opt-in Zusammenfassungs-Notification beim Launch bei
  überfälligen Aufgaben.
- **Lokalisierung** — Deutsch (Quelle) und Englisch, mit Override-Schalter.
- **Sync** gegen einen beliebigen [taskchampion-sync-server](https://github.com/GothenburgBitFactory/taskchampion-sync-server).
  Credentials im macOS-Keychain.
- **Automatische Backups** — `VACUUM INTO`-Snapshot vor jedem Sync, rotierend
  die letzten 10. Manuelles Backup und Restore aus den Einstellungen. Siehe
  [`docs/backup-and-restore.md`](docs/backup-and-restore.md).

![Vergissmeinnicht — Monatskalender](docs/screenshots/calendar.png)

*(Alle Screenshots zeigen einen geseedeten Demo-Datensatz —
`cargo run --release --example seed_demo -- <replica-pfad>`.)*

## Architektur

```
┌─────────────────────────────────────────────┐
│  SwiftUI-App (Hauptfenster + MenuBarExtra)  │
│  Sidebar · TaskList · Detail · Settings     │
└──────────────────┬──────────────────────────┘
                   │  UniFFI-generierter Swift-Wrapper
┌──────────────────▼──────────────────────────┐
│  VergissmeinnichtKit (SwiftPM)              │
│  Binary-Target: VergissmeinnichtCoreFFI     │
└──────────────────┬──────────────────────────┘
                   │  C-ABI
┌──────────────────▼──────────────────────────┐
│  vergissmeinnicht-core (Rust)               │
│  taskchampion 3.0.1 · tokio · uniffi 0.29   │
│  Replica = SQLite im App-Sandbox-Container  │
└──────────────────┬──────────────────────────┘
                   │  HTTPS
┌──────────────────▼──────────────────────────┐
│  taskchampion-sync-server (selbst gehostet) │
└─────────────────────────────────────────────┘
```

Die App läuft sandboxed. Die Replica liegt unter
`~/Library/Containers/de.hnsstrk.vergissmeinnicht/Data/Library/Application Support/`.
Kein direkter Zugriff auf `~/.task/` — Datenaustausch ausschließlich über den
Sync-Server.

## Download

Vorgebaute `.app`-Bundles sind **arm64-only** verfügbar (Apple Silicon, macOS 14+):

- **Releases** — versionierte Builds unter [github.com/hnsstrk/vergissmeinnicht/releases](https://github.com/hnsstrk/vergissmeinnicht/releases).
- **Dev-Builds** — jeder CI-Lauf auf `main` lädt einen Debug-Build als Workflow-Artifact hoch
  ([letzte CI-Läufe](https://github.com/hnsstrk/vergissmeinnicht/actions/workflows/ci.yml)).
  14 Tage Aufbewahrung.

Beide Downloads sind **unsigniert**. macOS-Gatekeeper blockiert den Start, bis du
das Quarantäne-Flag entfernst:

```sh
unzip Vergissmeinnicht-*.zip
xattr -dr com.apple.quarantine Vergissmeinnicht.app
open Vergissmeinnicht.app
```

Es gibt noch keinen notarized Release — dafür wird eine Apple-Developer-ID
(99 €/Jahr) gebraucht; steht im Backlog. Wenn du signierte Builds willst, baue
selbst aus dem Quellcode.

## Voraussetzungen

- macOS 14 Sonoma oder neuer (arm64; Intel-Support steht im Backlog)
- Xcode 16 mit Swift-6-Toolchain
- Rust-Toolchain (Homebrew funktioniert; `rustup` empfohlen)
- [XcodeGen](https://github.com/yonaskolb/XcodeGen) — nur wenn das Xcode-Projekt
  aus `app/Vergissmeinnicht/project.yml` neu erzeugt werden soll. Das
  eingecheckte `Vergissmeinnicht.xcodeproj` wird inzwischen manuell gepflegt.

## Build

```sh
# 1. Rust-Core bauen, Swift-Bindings generieren, xcframework erzeugen
./scripts/build-macos.sh

# 2. App in Xcode öffnen
open app/Vergissmeinnicht/Vergissmeinnicht.xcodeproj

# 3. Oder über die CLI bauen
xcodebuild -project app/Vergissmeinnicht/Vergissmeinnicht.xcodeproj \
           -scheme Vergissmeinnicht \
           build
```

Tests ausführen:

```sh
# Rust
cargo test --manifest-path rust/Cargo.toml

# Swift-Package (FFI-Roundtrips, Metadaten, Write-Ops, Sync)
swift test --package-path swift/VergissmeinnichtKit
```

## Sync-Setup

1. Eigenen [taskchampion-sync-server](https://github.com/GothenburgBitFactory/taskchampion-sync-server)
   betreiben (oder einen bestehenden nutzen).
2. In der App **Einstellungen → Sync-Server** öffnen, URL, Client-ID und
   Encryption-Secret eintragen. Werte werden im Keychain gespeichert
   (`kSecAttrAccessibleWhenUnlockedThisDeviceOnly`).
3. **Test-Sync** klicken. Fertig.

Die App und die `task`-CLI auf anderen Maschinen gleichen sich über den
Sync-Server ab. TaskChampion löst Konflikte CRDT-artig über das Operation-Log.

## Repo-Aufbau

```
.
├── app/Vergissmeinnicht/   SwiftUI-App, xcodeproj, Resources, Entitlements
├── rust/                   Cargo-Workspace
│   └── vergissmeinnicht-core/   Rust-Core, UniFFI-Exports
├── swift/VergissmeinnichtKit/   SwiftPM-Package um das xcframework
├── scripts/build-macos.sh  cargo + uniffi-bindgen + xcframework-Build
└── docs/                   Architektur-Notizen, Backup-Recovery, Changelogs
```

## Hooks: bewusst out-of-scope

Taskwarrior-Hooks sind ein Feature der `task`-CLI, nicht der TaskChampion-Lib,
die diese App nutzt. Äquivalente (Reminder, Validierung, Auto-Tagging) sind
nativ in Swift umgesetzt — kein Subprocess-Bedarf, sandbox-konform.

## Danksagung

- [Taskwarrior](https://taskwarrior.org) und das GothenburgBitFactory-Team für
  [TaskChampion](https://github.com/GothenburgBitFactory/taskchampion) und den
  Sync-Server.

## Lizenz

[MIT](LICENSE).
