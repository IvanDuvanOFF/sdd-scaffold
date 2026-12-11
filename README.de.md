# SDD Scaffold für Codex

[English](README.md) · [Русский](README.ru.md) · **Deutsch**

Ein Grundgerüst für Spec-Driven Development: Ein Koordinator führt das Gespräch,
spezialisierte Subagenten bearbeiten schriftliche Aufträge und speichern Berichte.
Der Nutzer bestimmt, welche Phasen stattfinden, entfallen oder wiederholt werden.

## Aktueller Stand

Der Branch `codex` ist ausschließlich für Codex bestimmt. Diese README beschreibt
Installation, Aktualisierung, Rollen und Arbeitsablauf dieser Version.

Die Implementierung läuft: Native Rollendateien und Koordinatorregeln sind noch
nicht vollständig umgesetzt. Prüfen Sie vor der Anwendung im Projekt, ob die
Vorschau die unten beschriebene Codex-Struktur enthält. Den Stand dokumentiert
[CODEX-001](docs/specs/CODEX-001.md). Der [Skill](skills/sdd-scaffold/SKILL.md)
und die [Vorlagendateien](skills/sdd-scaffold/assets/scaffold/) werden in diesem Branch gepflegt.

## Ablauf: Nutzerfreigabe für jede Phase

Der Agent im Hauptgespräch ist der Koordinator. Er untersucht die Aufgabe,
erstellt eine Spezifikation und einzelne Auftragsdateien, prüft die verfügbaren
Rollen und zeigt eine Tabelle mit **Rolle, Modell, Reasoning-Effort, Auftragslink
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

## Installation

### Quellcode beziehen

Voraussetzungen sind Git, Python 3 und ein Codex-Client mit Subagenten-Unterstützung.
Sobald der Branch `codex` im Remote-Repository verfügbar ist:

```bash
git clone --branch codex --single-branch https://github.com/IvanDuvanOFF/sdd-scaffold.git
cd sdd-scaffold
```

Existiert der Branch nur lokal, verwenden Sie diesen Checkout. Zum Klonen von
GitHub muss er gesondert veröffentlicht werden. Diese Anleitung veröffentlicht
nichts. Bei privaten Repositories benötigt das Gerät Zugriff auf GitHub.

### Codex-Skill installieren

[Codex erkennt lokale Skills](https://learn.chatgpt.com/docs/build-skills) unter
`~/.agents/skills/` für den Nutzer und `.agents/skills/` im Ziel-Repository.
Aus dem Stammverzeichnis des Quell-Repositories für den aktuellen Nutzer installieren:

```bash
python -c "import shutil; from pathlib import Path; shutil.copytree('skills/sdd-scaffold', Path.home() / '.agents/skills/sdd-scaffold')"
```

Alternativ das vollständige Verzeichnis `skills/sdd-scaffold` nach
`<target-project>/.agents/skills/sdd-scaffold` kopieren. Wählen Sie eine Ebene,
um doppelte Installationen zu vermeiden. Der obige Befehl überschreibt kein
vorhandenes Zielverzeichnis. Unter Windows ist `Path.home()` das Benutzerverzeichnis.
Verwenden Sie `python3`, falls Python 3 so gestartet wird. Erscheint der Skill
nicht, starten Sie Codex neu.

Diese Installation nutzt ein lokales Codex-Skill-Verzeichnis. Native Projektrollen
liegen unter `.codex/agents/`; die Skill-Installation startet sie nicht.

### Vorschau und Verwendung

Im Quell-Checkout den Dateiplan anzeigen, ohne in das Zielprojekt zu schreiben:

```bash
python skills/sdd-scaffold/scripts/scaffold.py --target /path/to/project --dry-run
```

Das Codex-Grundgerüst muss `AGENTS.md`, `.codex/agents/` und Dokumentation enthalten.
Prüfen Sie diese Pfade vor der Anwendung. Weicht die Vorschau davon ab, stoppen
Sie: Dieser Checkout ist noch nicht zur Initialisierung eines Codex-Projekts bereit.
Nach Prüfung der Struktur `--dry-run` entfernen, um fehlende Dateien anzulegen.
Das erlaubt keinen Start von Agenten. Abweichende Inhalte gelten als Konflikt:
Der Generator stoppt vor dem Schreiben; kompatible Änderungen werden ausdrücklich
integriert. Symbolischen Links folgt er nicht.

Nach Installation des Codex-Skills `$sdd-scaffold` in Codex CLI/IDE aufrufen
oder den Skill in der Auswahl des Clients wählen. Beispiel:

```text
Erstelle das Codex-SDD-Grundgerüst in diesem Projekt. Zeige zuerst den Dateiplan.
Starte keine Subagenten.
```

Geplant sind Koordinatorregeln in `AGENTS.md`, native Rollen unter
`.codex/agents/` und `docs/{architecture,specs,tasks,tests,changelog,commits,sdd}`.
Siehe [native Codex-Rollenkonfiguration](https://learn.chatgpt.com/docs/agent-configuration/subagents).
Anweisungen regeln das Verhalten; die Umgebung setzt technische Berechtigungen durch.

## Aktualisierung und Deinstallation

1. In einem sauberen Quell-Checkout auf `codex` den Status prüfen und aktualisieren:

   ```bash
   git status
   git pull --ff-only origin codex
   ```

   Lokale Änderungen vorher sichern; nicht zurücksetzen, um das Update zu erzwingen.
   Der Remote-Branch muss vorhanden sein.
2. Änderungen lesen. Den installierten Skill **außerhalb der Skill-Suchverzeichnisse**
   sichern, eigene Anpassungen vergleichen und die alte Installation aus ihrem
   Verzeichnis verschieben. Danach die vollständige neue Version wie oben
   installieren. Keine neue Version durch Überschreiben in die alte kopieren.
3. Die installierte Version prüfen. Erkennt Codex die Änderung nicht, neu starten.
   Ein Skill-Update aktualisiert keine bereits erzeugten Projektdateien.
4. Für ein bestehendes Projekt `--dry-run` aus dem aktualisierten Quellcode starten,
   Konflikte prüfen und kompatible Änderungen an Regeln und Vorlagen integrieren.
   Projektregeln, eigene Rollen, Spezifikationen, Berichte, Freigaben und Historie
   bleiben erhalten. Ein erneuter Generatorlauf ist keine automatische Migration
   und überschreibt keine alten Dateien.

Zur Deinstallation eines manuell kopierten Skills nur dessen Installationsverzeichnis
auf der gewählten Ebene entfernen. Erzeugte Projektdateien bleiben unabhängig
bestehen. Ihre Entfernung oder Migration ist eine gesonderte Aktion.

## Externe Ausführungsagenten

Ergänzendes Repository:
[multi-provider-subagent](https://github.com/IvanDuvanOFF/multi-provider-subagent).

Es bietet einen Ansatz mit Auftragsdatei und Bericht für externe CLI-Agenten.
Installation und Updates beschreibt dessen eigene Dokumentation. Die Integration
mit einem Codex-Koordinator und die genaue DeepSeek-v4.1-/Grok-4.7-Konfiguration
müssen hier noch geprüft werden. Die Installation erlaubt keine Ausführung.

Vor einem freigegebenen externen Start den Anbieter und den übermittelten
Projektkontext benennen. Keine Geheimnisse übergeben. Geänderte Dateien mit den
Auftragsgrenzen abgleichen und den Bericht prüfen. Bei Nutzung des Skills
`.mps-runs/` aus der Versionsverwaltung ausschließen. Fehlende CLI, Anmeldung
oder Modellunterstützung werden dem Nutzer gemeldet; der Koordinator wechselt
den Ausführungsagenten nicht stillschweigend.
