# SDD Scaffold für Codex

[English](README.md) · [Русский](README.ru.md) · **Deutsch**

Ein Grundgerüst für Spec-Driven Development: Ein Koordinator führt das Gespräch,
spezialisierte Subagenten bearbeiten schriftliche Aufträge und speichern Berichte.
Der Nutzer bestimmt, welche Phasen stattfinden, entfallen oder wiederholt werden.

## Erzeugte Struktur

Der [Skill](skills/sdd-scaffold/SKILL.md) erzeugt `AGENTS.md`, vier eigenständige
native Rollen unter `.codex/agents/*.toml` und die unten beschriebene Dokumentation.
Die [Vorlagen](skills/sdd-scaffold/assets/scaffold/) enthalten acht Templates,
einen Rollen-/Komplexitätskatalog und getrennte Entwicklerbeispiele complex/medium.
Der Generator zeigt den Plan, erhält vorhandene Dateien und lehnt Konflikte ab.
Rollenerkennung und Modellverfügbarkeit müssen im Zielclient geprüft werden;
Konfigurationsprüfung belegt keine tatsächliche Agentenausführung.

## Ablauf: Nutzerfreigabe für jede Phase

Der Agent im Hauptgespräch ist der Koordinator. Er untersucht die Aufgabe,
erstellt eine Spezifikation und einzelne Auftragsdateien, prüft die verfügbaren
Rollen und zeigt eine Tabelle mit **Phase, Rolle, konkretem Modell, Reasoning-Effort, Auftragslink
und Startstatus**. Fehlt eine Spezialisierung, schlägt er eine neue Rolle vor und
wartet auf die Anweisung, sie anzulegen. Das Anlegen einer Rolle startet sie nicht.

```mermaid
flowchart TD
    Task["Nutzer beschreibt eine Aufgabe"] --> Plan["Koordinator: Spezifikation, Rollenprüfung, Aufträge und Modelltabelle"]
    Plan --> Choice{"Nutzer wählt die nächste Phase"}
    Choice -->|"Start ausdrücklich freigeben"| Run["Subagent bearbeitet den freigegebenen Auftrag"]
    Choice -->|"Ausdrücklich überspringen"| Skip["Entfallene Phase und offene Prüflücken festhalten"]
    Choice -->|"Änderungen anfordern oder pausieren"| Plan
    Run --> Report["Englischer Bericht; Zusammenfassung durch den Koordinator in der Gesprächssprache"]
    Report --> Inspect["Nutzer prüft das Ergebnis und gibt Feedback"]
    Inspect -->|"Nächste Phase oder Korrekturen"| Plan
    Skip --> Plan
    Inspect -->|"Ergebnis abnehmen"| Done["Abnahme durch den Nutzer festhalten"]
```

Die übliche Reihenfolge einer größeren Aufgabe:

| Phase | Zuständigkeit und Ergebnis | Prüfung durch den Nutzer |
| --- | --- | --- |
| Entwicklung | Spezialisierte Entwickler: Implementierung und Berichte | Implementierung prüfen und Feedback geben |
| Testentwurf | Testanalyst: Testfälle und Automatisierungsanforderungen | Testfälle vor Freigabe der Testarbeiten prüfen |
| Testerstellung | Testautor: ausführbare Tests | Bericht prüfen; Testausführung freigeben, falls noch nicht enthalten |
| Testausführung | Testanalyst: Prüfungen und Bewertung der Abdeckung | Ergebnisse vor der Entscheidung über das Review prüfen |
| Code-Review | Reviewer: Gesamtergebnis und Befunde | Über Korrekturen, Dokumentation oder ausdrückliches Überspringen entscheiden |
| Dokumentation | Dokumentationsagent: Dokumentation, Entscheidungen und Zusammenfassung | Endergebnis prüfen und abnehmen |

**Jede Phase benötigt eine ausdrückliche Startfreigabe. Der Nutzer darf jede Phase
ausdrücklich überspringen.** Dadurch startet die nächste Phase nicht automatisch.
Der Koordinator hält die Entscheidung und verbleibende Prüflücken fest und legt
die nächsten Aufträge zur Freigabe vor. Ein übersprungenes Review gilt nicht als
mängelfreies Review. Die Dokumentation darf starten, wenn der Nutzer das Review
ausdrücklich auslässt und die Dokumentation freigibt.

Eine Anweisung kann benannte Aufträge nacheinander freigeben, etwa Testerstellung
und anschließende Testausführung. Sie erlaubt keine weiteren Phasen und ersetzt
keine verlangten Zwischenprüfungen. Neue Aufträge, Änderungen des Umfangs und
erneute Ausführungen benötigen ebenfalls eine ausdrückliche Startanweisung.
Zustimmung zur Spezifikation, positives Feedback und Schweigen sind keine
Startanweisung. Der Koordinator überspringt keine Phase eigenständig und umgeht
den Ablauf nicht durch eigene Implementierung. Subagenten starten keine weiteren Agenten.

Korrekturen folgen demselben Zyklus: aktualisierte Aufträge und Modelltabelle →
Startfreigabe → zuständiger Agent → freigegebene betroffene Prüfungen und Reviews →
Prüfung durch den Nutzer. Reine Dokumentationsänderungen werden angemessen geprüft;
es werden keine künstlichen Programmtests für eine Phase erfunden.

## Standardrollen und Modelle

| Rolle | Komplexität | Modell | Reasoning-Effort |
| --- | --- | --- | --- |
| Dokumentationsagent | Beliebig | Terra 6.1 (`gpt-6.1-terra`) | high |
| Testanalyst | Beliebig | Sol 6.1 (`gpt-6.1-sol`) | medium |
| Testautor | Komplex | Sol 6.1 | medium |
| Testautor | Einfach | DeepSeek v4.1 oder Grok 4.7 | DeepSeek: nicht festgelegt; Grok: high |
| Code-Reviewer | Beliebig | Sol 6.1 | high |
| Entwickler, eigene Rolle je Spezialisierung | Komplex | Sol 6.1 | high |
| Entwickler, eigene Rolle je Spezialisierung | Mittel | Sol 6.1 | medium |
| Entwickler, eigene Rolle je Spezialisierung | Einfach oder repetitiv | DeepSeek v4.1 oder Grok 4.7 | DeepSeek: nicht festgelegt; Grok: high |

Frontend-, Backend- und weitere Entwickler sind eigenständige Rollen, die bei
Bedarf angelegt werden. Vor dem Start nennt der Koordinator ein konkretes Modell
anstelle einer offenen Wahl zwischen DeepSeek und Grok. Externe Modell-IDs,
CLI-Unterstützung und Effort-Unterstützung müssen noch geprüft werden. Versionen
und Anbieter werden nicht stillschweigend ersetzt. Für mittelschwere Aufgaben
des Testautors gibt es noch keine Regel; sie ist bei Bedarf zu klären.
Die Modellverfügbarkeit hängt von der Umgebung ab.

Der [Profilkatalog](skills/sdd-scaffold/assets/scaffold/docs/sdd/role-profiles.md)
und die [native Rollenvorlage](skills/sdd-scaffold/assets/scaffold/docs/sdd/agent-template.md)
trennen komplexe Entwicklerprofile mit Sol high von mittleren mit Sol medium.
Modell und Effort in der nativen Datei haben Vorrang vor Spawn-Parametern. Ein
festes high-Profil wird durch einen Spawn-Override nicht medium: Auf Anweisung
des Nutzers ein eigenes Profil mit eindeutigem Namen anlegen und im Auftrag
verlinken. Entwicklerbeispiele sind bis zur ausdrücklichen Erstellung inaktiv;
der mitgelieferte test-writer ist das komplexe Sol-medium-Profil.

## Sprachregeln

- Der Koordinator verwendet die Sprache, in der der Nutzer **das Gespräch begonnen
  hat**, bis dieser ausdrücklich einen Sprachwechsel verlangt.
- Spezifikationen, Architektur, Entscheidungen, Flags, Zusammenfassungen und
  Commit-Nachrichten für den Nutzer verwenden dieselbe Sprache. Jeder Auftrag
  nennt diese Sprache ausdrücklich.
- Aufträge an Subagenten, Berichte, Testfälle, Automatisierungsanforderungen,
  Review-Befunde und abschließende Übergaben der Subagenten sind **Englisch**,
  um den Sprachaufwand zwischen Agenten zu reduzieren.
- Der Koordinator fasst Berichte in der Gesprächssprache zusammen und verlinkt
  die englischen Originale, die der Nutzer selbst lesen kann.
- Bezeichner im Code, Pfade, Befehle und zitierte Quelltexte werden nicht übersetzt.
  Wiederverwendbare Vorlagen bleiben Englisch. Auf ausdrücklichen Wunsch ist die
  öffentliche Haupt-README Englisch; Übersetzungen sind Russisch und Deutsch.
- Der Generator kopiert englische Startanleitungen ohne Übersetzung. Bei der
  Initialisierung lokalisiert der Koordinator deren nutzerbezogene Texte in die
  Gesprächssprache, erhält Pfade, Befehle, native TOML-Dateien sowie englische
  Templates und Austauschformate und nennt verbleibende Lücken. Siehe das
  [Verfahren](skills/sdd-scaffold/assets/scaffold/docs/sdd/README.md#localization-after-generation).

## Installation mit npx skills

Benötigt werden Node.js mit npm/npx, Git und Codex. Python 3 wird später vom
mitgelieferten Generator benötigt; zur Skill-Installation sind keine Python-Befehle nötig.

Klonen und manuelles Kopieren sind nicht nötig.

### Für ein Projekt

Im Stammverzeichnis des Zielprojekts ausführen. Der zweite Befehl listet die
installierten Codex-Skills auf; prüfen Sie, ob `sdd-scaffold` enthalten ist:

```bash
npx skills add https://github.com/IvanDuvanOFF/sdd-scaffold/tree/codex --skill sdd-scaffold --agent codex
npx skills list --agent codex
```

### Für alle Projekte

Diese Ebene statt der Projektinstallation wählen, wenn der Skill überall verfügbar sein soll:

```bash
npx skills add https://github.com/IvanDuvanOFF/sdd-scaffold/tree/codex --skill sdd-scaffold --agent codex --global
npx skills list --agent codex --global
```

Die Projektinstallation verwendet `.agents/skills/` im Projekt, die globale
Installation `~/.agents/skills/`. Eine Ebene wählen, um doppelte Installationen
zu vermeiden. Eigene Änderungen vor einer Neuinstallation sichern. Für private
Repositories muss der GitHub-Zugriff auf dem Gerät eingerichtet sein. Erscheint
der Skill nicht in Codex, starten Sie Codex neu.
Siehe [Skills CLI](https://github.com/vercel-labs/skills).

## Verwendung

In Codex CLI/IDE `$sdd-scaffold` erwähnen oder den Skill im Client auswählen:

```text
Erstelle das Codex-SDD-Grundgerüst in diesem Projekt. Zeige zuerst den Dateiplan.
Starte keine Subagenten.
```

Der Koordinator erstellt zunächst einen Dateiplan. Erwartet werden `AGENTS.md`,
native Rollen unter `.codex/agents/` und
`docs/{architecture,specs,tasks,tests,changelog,commits,sdd}`. Registriert sind
vier Rollen: documenter, test-analyst, test-writer und reviewer. Entwicklerbeispiele
bleiben bis zur ausdrücklichen Erstellung unter `docs/sdd/profiles/` inaktiv.
Den Plan vor der Anwendung prüfen. Der Generator erhält vorhandene Dateien,
lehnt symbolische Links ab und stoppt bei Konflikten vor dem Schreiben.

Skill-Installation und Updates erzeugen keine Projektdateien und starten keine
Subagenten. Das Erstellen des Grundgerüsts ist ein eigener Auftrag; für jede
weitere Phase gelten die Freigaberegeln oben.
Siehe [native Codex-Rollen](https://learn.chatgpt.com/docs/agent-configuration/subagents).

## Aktualisierung

Eigene Änderungen am installierten Skill vorher prüfen und sichern.

Bei einer **Projektinstallation** im Stammverzeichnis dieses Projekts ausführen:

```bash
npx skills update sdd-scaffold --project
```

Bei einer **globalen Installation**:

```bash
npx skills update sdd-scaffold --global
```

Diese Befehle aktualisieren nur den benannten Skill auf der gewählten Ebene aus
der gespeicherten Quelle. Das Ergebnis mit dem passenden `npx skills list`-Befehl
aus dem Installationsabschnitt prüfen. Codex bei Bedarf neu starten.
Siehe die [CLI-Referenz](https://github.com/vercel-labs/skills/blob/main/docs/commands.md).

Ein Skill-Update überträgt Änderungen **nicht** auf bereits erzeugte Projektdateien.
Den Koordinator um einen gesonderten Aktualisierungsplan bitten: Regeln und
Vorlagen vergleichen und Konflikte vor Änderungen zeigen. Für bestehende Projekte
ist eine ausdrückliche Freigabe zur kompatiblen Zusammenführung erforderlich;
alte Zieldateien nicht automatisch löschen oder lokalisierte Anleitungen ersetzen.
Projektregeln, eigene
Rollen, Spezifikationen, Aufträge, Berichte, Freigaben und Historie erhalten.
Ein Update startet keine Ausführungsagenten.

## Deinstallation

Für die Projektebene im Projektstamm ausführen:

```bash
npx skills remove sdd-scaffold --agent codex
```

Für die globale Ebene `--global` ergänzen. Erzeugte Projektdateien bleiben
bestehen; ihre Entfernung oder Migration ist eine gesonderte Aktion.

## Externe Ausführungsagenten

Ergänzendes Repository:
[multi-provider-subagent](https://github.com/IvanDuvanOFF/multi-provider-subagent).

Es bietet einen Ansatz mit Auftragsdatei und Bericht für externe CLI-Agenten.
Installation und Updates beschreibt dessen eigene Dokumentation. Die Integration
mit einem Codex-Koordinator und die genaue DeepSeek-v4.1-/Grok-4.7-Konfiguration
müssen hier noch geprüft werden. Diese externen Wege für einfache Entwickler- und
Testaufträge bleiben bis zur Prüfung genauer IDs, CLI- und Effort-Unterstützung
sowie ausdrücklicher Konfiguration gesperrt. Es gibt keine erfundenen Startbefehle
oder stillen Ersatzmodelle. Die Installation erlaubt keine Ausführung.

Vor einem freigegebenen externen Start den Anbieter und den übermittelten
Projektkontext benennen. Keine Geheimnisse übergeben. Geänderte Dateien mit den
Auftragsgrenzen abgleichen und den Bericht prüfen. Bei Nutzung des Skills
`.mps-runs/` aus der Versionsverwaltung ausschließen. Fehlende CLI, Anmeldung
oder Modellunterstützung werden dem Nutzer gemeldet; der Koordinator wechselt
den Ausführungsagenten nicht stillschweigend.
