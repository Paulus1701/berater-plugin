---
description: Lässt den Berater (nur lesender Subagent) den aktuellen Stand prüfen. Optional mit Auftrag, z. B. "prüf die Tests".
argument-hint: "[optionaler Prüfauftrag]"
allowed-tools: Bash(git status *), Bash(git log *), Bash(git diff *), Bash(git rev-parse *), Bash(echo *)
context: fork
agent: berater:berater
background: false
disable-model-invocation: true
---

Prüfe den folgenden Stand der Arbeitssitzung nach deiner Rolle. Lies die betroffenen Dateien selbst nach, statt dem Diff oder Behauptungen blind zu vertrauen.

## Zusätzlicher Auftrag des Menschen

$ARGUMENTS

## git status

!`git status`

## Letzte Commits

!`git log -5 --oneline || echo "(noch keine Commits)"`

## Änderungen gegenüber HEAD (git diff HEAD)

!`git diff HEAD || echo "(kein HEAD vorhanden)"`

## Änderungen des Branches gegenüber main (git diff main...HEAD)

!`git rev-parse --verify --quiet main || echo "(kein Branch main)"`

!`git diff main...HEAD || echo "(nicht verfügbar)"`

Deine Antwort wird dem Menschen unverändert gezeigt. Beginne sie mit der Zeile "Freigaben nötig: …".
