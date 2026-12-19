# berater

## Schnellstart mit Claude

Am einfachsten: Öffne Claude Code, kopiere diesen Text hinein und schick ihn ab:

```text
Richte mir das Claude-Code-Plugin "berater" ein (https://github.com/Paulus1701/berater-plugin). Ich will so wenig wie möglich selbst machen. Geh Schritt für Schritt vor:
1. Führ selbst aus: claude plugin marketplace add Paulus1701/berater-plugin
2. Führ selbst aus: claude plugin install berater@berater-plugin
3. Führ selbst aus: claude plugin list (prüfen, dass berater aktiviert ist)
Kannst du einen Befehl nicht selbst ausführen, gib ihn mir als einzeiligen powershell-Codeblock (unter macOS/Linux bash), damit ich nur auf Run drücken muss, und erst danach den nächsten.
4. Sag mir, dass ich /reload-plugins eintippen soll.
5. Erklär mir kurz die Befehle /berater:beraten, /berater:berater und /berater:arbeit. Mehr steht im Abschnitt "Anleitung für Claude" der README.
```

Claude installiert das Plugin dann selbst. Du bestätigst nur die Rückfragen. In der Desktop-App bekommt jeder Befehl, den du selbst ausführen sollst, einen Run-Knopf: einmal draufdrücken genügt. Selbst tippen musst du höchstens `/reload-plugins`.

### Anleitung für Claude

Diese Schritte sind für Claude gedacht, wenn ein Mensch darum bittet, das Plugin einzurichten. Ziel: Der Mensch soll so wenig wie möglich selbst tun. Geh Schritt für Schritt vor und warte nach jedem Schritt auf das Ergebnis.

1. **Version prüfen.** Führe `claude --version` selbst aus. Ist sie unter 2.1.234 (Windows) bzw. 2.1.224 (macOS, Linux), funktioniert Nutzung A trotzdem; für Nutzung B empfiehl ein Update mit `claude update`.
2. **Marketplace hinzufügen.** Führe selbst aus: `claude plugin marketplace add Paulus1701/berater-plugin`
3. **Plugin installieren.** Führe selbst aus: `claude plugin install berater@berater-plugin`
4. **Prüfen.** Führe selbst aus: `claude plugin list` und bestätige, dass `berater@berater-plugin` aktiviert ist.
5. **Laden.** Slash-Befehle kannst du nicht selbst auslösen. Bitte den Menschen, genau `/reload-plugins` einzutippen (oder eine neue Sitzung zu öffnen). Danach gibt es `/berater:beraten`, `/berater:berater` und `/berater:arbeit`.
6. **Optional für Nutzung B.** Frag, ob die PowerShell-Funktion `arbeit` (siehe unten) ins PowerShell-Profil eingetragen werden soll. Trage sie nur nach einem Ja ein und prüfe vorher, ob es schon eine Funktion `arbeit` gibt.
7. **Erklären.** Erkläre kurz Nutzung A und B aus dieser README und schlage einen ersten Versuch vor: `/berater:beraten` in einem Git-Projekt.

Regeln dabei:

- Kannst du einen Befehl nicht selbst ausführen (fehlende Freigabe, kein Shell-Werkzeug), gib ihn als einzelnen Codeblock mit genau einer Zeile aus, in der Sprache der Shell markiert (`powershell` unter Windows, sonst `bash`). Die Desktop-App zeigt dann einen Run-Knopf. Immer nur einen Befehl pro Block und erst den nächsten, wenn der vorige geklappt hat.
- Befehle, die mit `/` beginnen, kann nur der Mensch eintippen. Nenne sie einzeln und genau.
- Installiert wird nur dieses Plugin. Keine weiteren Plugins, keine Änderungen an Einstellungen außer den oben genannten.

Link: https://github.com/Paulus1701/berater-plugin

## Was das Plugin macht

Der Berater prüft die Arbeit einer Claude-Code-Sitzung von außen. Er sucht Fehler, statt zuzustimmen, prüft Behauptungen im Code nach und kennzeichnet seine Aussagen mit [Sicher], [Wahrscheinlich] oder [Vermutung]. Jede Antwort beginnt mit "Freigaben nötig: …", ist in gut, blockiert und nur Hinweis gegliedert und endet mit einem konkreten nächsten Auftrag. Er verändert selbst nichts, und Freigaben für push, PR, merge oder Nachrichten gibt nur der Mensch.

## Voraussetzung

Claude Code ist installiert (im Terminal oder in der Desktop-App).

## Installation

In Claude Code eintippen:

```
/plugin marketplace add Paulus1701/berater-plugin
/plugin install berater@berater-plugin
```

Danach `/reload-plugins` eintippen oder Claude Code neu starten.

Alternativ im Terminal (PowerShell, außerhalb von Claude Code):

```powershell
claude plugin marketplace add Paulus1701/berater-plugin
claude plugin install berater@berater-plugin
```

## Die Befehle

Plugin-Befehle tragen den Namen des Plugins als Vorsatz:

| Befehl | Wofür |
|---|---|
| `/berater:beraten` | Nutzung A: ein nur lesender Subagent prüft den aktuellen Stand |
| `/berater:berater` | Nutzung B: macht diese Sitzung zum Berater |
| `/berater:arbeit` | Nutzung B: macht diese Sitzung zur Arbeitssitzung |

Im Befehlsmenü reicht es meist, `/beraten` zu tippen und den Vorschlag `/berater:beraten` auszuwählen.

## Nutzung A: eine Sitzung

In deiner Arbeitssitzung, mitten in der Arbeit:

```
/berater:beraten
```

oder mit einem Auftrag:

```
/berater:beraten prüf die Tests
```

Der Befehl sammelt den Stand mit lesenden git-Befehlen (`git status`, `git log -5 --oneline`, `git diff HEAD` und `git diff main...HEAD`, falls es einen Branch main gibt) und übergibt ihn dem Subagent `berater`. Der Subagent hat nur die Werkzeuge Read, Grep und Glob. Er kann also technisch keine Datei ändern und keinen Befehl ausführen.

Der Ordner muss ein Git-Repo sein.

## Nutzung B: zwei Fenster

Eine Sitzung ist der Berater, eine andere arbeitet. Beide laufen im selben Projektordner.

1. Desktop-App öffnen, in den Bereich **Code** wechseln, den Projektordner wählen. Dort eintippen:
   ```
   /berater:berater
   ```
   Der Berater wählt einen Kopplungscode (z. B. `K7Q2`), benennt sich in "Berater K7Q2" um (in der Desktop-App von selbst, im Terminal bittet er dich um `/rename Berater K7Q2`) und zeigt dir eine kurze Anleitung mit einer fertigen Zeile.
2. Die Anleitung befolgen: rechts oben im Seitenbereich auf **+**, dann **Terminal**, dann die Zeile einfügen, zum Beispiel:
   ```powershell
   Set-Location -LiteralPath 'C:\Pfad\zum\Projekt'; claude "/berater:arbeit code=K7Q2"
   ```
   Berater links, Arbeitssitzung rechts im Terminal, beide nebeneinander. Die Arbeitssitzung bittet dich einmal um `/rename Arbeit K7Q2`. Dann steht der Code in ihrem Namen, und sie verliert ihn auch nach einer Zusammenfassung nicht. Bis dahin und danach sendet sie nie an eine Sitzung, die nur "Berater" heißt.
3. Nach jedem Schritt schickt die Arbeitssitzung ihren Stand an genau die Sitzung "Berater K7Q2". Andere Sitzungen, die auch "Berater" heißen (alte Sitzungen, andere Projekte), werden nie getroffen. Ist "Berater K7Q2" nicht erreichbar, sendet die Arbeitssitzung nirgendwo anders hin und sagt es dir. Ohne `code=` sucht sie wie früher nach dem Namen "Berater" und fragt bei mehreren Treffern nach. Claude Code kann Nachrichten zwischen Sitzungen auf demselben Rechner schicken (ab Version 2.1.234 unter Windows, `claude --version` zeigt sie). Klappt das nicht, gibt die Arbeitssitzung einen Block "STAND FÜR DEN BERATER" aus, den du ins Berater-Fenster kopierst.

PowerShell-Funktion zum Kopieren in dein Profil (`notepad $PROFILE`):

```powershell
function arbeit {
    param([Parameter(Mandatory)][string]$Ordner, [string]$Code)
    Set-Location -LiteralPath $Ordner
    if ($Code) { claude "/berater:arbeit code=$Code" } else { claude "/berater:arbeit" }
}
```

Aufruf: `arbeit C:\Pfad\zum\Projekt K7Q2` (mit dem Code, den der Berater anzeigt). Ohne Code startet die Arbeitssitzung ungekoppelt und sucht den Berater nur über den Namen "Berater".

Hinweise:

- Die Aufteilung der Fenster richtest du einmal von Hand ein. Das kann ein Plugin nicht.
- Windows: Ist der Desktop auf OneDrive umgeleitet, prüfe im Ordner-Dialog der App genau, dass der richtige Ordner gewählt ist. Bei einem Git-Repo zeigt die App den Branch an, daran erkennst du den richtigen Ordner.
- Der Berater ändert keine Dateien und wechselt nie den Branch (kein checkout), weil beide Sitzungen denselben Ordner nutzen. Tests führt er nur nach Rückfrage aus.
- Je nach Berechtigungsmodus fragt Claude Code, ob eine Nachricht von einer anderen Sitzung angenommen werden soll.

## Updates

```
/plugin marketplace update berater-plugin
```

Danach `/reload-plugins` oder Claude Code neu starten.

## Lizenz

MIT
