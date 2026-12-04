# PC-Helfer

PC-Helfer ist ein Hilfsprogramm für Windows. Es prüft den PC oder Laptop, zeigt Probleme verständlich an und hilft beim Beheben. Geändert wird nur etwas, wenn du es per Klick startest und die Rückfrage bestätigst.

## Was das Programm kann

**Prüfen**
- "Alles prüfen": System, Sicherheit, Datenträger, Netzwerk, Treiber und Akku auf einen Blick
- Jeder Befund zeigt seinen Beleg und ob er sicher, nur ein Verdacht oder nicht prüfbar ist
- Befunde als erledigt markieren oder ignorieren und jederzeit zurückholen
- Windows-Update-Fehlercodes auf Deutsch erklärt
- Übersicht bekannter Fernzugriffs-Programme, nützlich nach verdächtigen Anrufen

**Reparieren und aktualisieren**
- Windows Update und Systemdateien reparieren
- Programm-Updates suchen und installieren. Programme kommen immer zuerst, Windows zum Schluss, weil Windows oft einen Neustart will
- Apps aus dem Microsoft Store und Spiele aus Steam werden als solche gekennzeichnet, ob sie aktuell sind, zeigt der Store beziehungsweise Steam
- Änderungen aus der Reparatur lassen sich über das Journal zurücknehmen, soweit Windows das zulässt

**Aufräumen und verwalten**
- Autostart-Einträge abschalten und wieder einschalten
- Vorinstallierte Apps entfernen, Programme deinstallieren
- Browser-Cache und temporäre Dateien bereinigen
- Datenträger-Zustand ansehen, Wiederherstellungspunkt anlegen
- Windows zurücksetzen oder neu installieren, mit Vorab-Prüfung, Sicherungsordner und mehreren Rückfragen

Dazu kommen verschiedene Designs und ein einblendbares Overlay.

## Was das Programm nie tut

- Es richtet keinen Autostart ein und startet nie von selbst.
- Es sendet keine Telemetrie und verschickt nichts von selbst.

Weitere Zusagen stehen im Programm auf der Seite "Was das Programm nie tut".

## Herunterladen und starten

1. Rechts unter **Releases** die neueste Version öffnen und die ZIP-Datei herunterladen.
2. In einen Ordner entpacken, am besten `C:\PC-Helfer`.
3. `PC-Helfer.exe` starten und die Windows-Abfrage bestätigen. Das Programm braucht für Reparaturen Administratorrechte. Eine Installation ist nicht nötig.

Die Datei hat keine Herstellersignatur. Windows kann deshalb beim ersten Start warnen.

Wer nur ansehen will, setzt den Haken **Probelauf (nichts ändern)**.

## Updates

Beim ersten Start fragt PC-Helfer, ob beim Start nach neuen Versionen gesucht werden soll. Das lässt sich in den Einstellungen ändern. Vor dem Aktualisieren fragt das Programm, und ein Update wird nur übernommen, wenn seine Signatur stimmt.

**Wichtig für Version 1.0.0:** Enthält der Ordnerpfad Umlaute oder ß, schlägt das Update von 1.0.0 fehl. Dabei wird nichts beschädigt. Den Programmordner vorher zum Beispiel nach `C:\PC-Helfer` verschieben.

## Grenzen

Defekte Hardware kann keine Software reparieren. Als behoben gilt nur, was die Prüfung danach bestätigt. Vor größeren Reparaturen wichtige Dateien sichern.

## Problem melden

Etwas geht nicht? [Hier eine Meldung anlegen](https://github.com/SamBraddock449/pc-helfer/issues/new) und bitte angeben:

1. **Screenshot** vom Problem
2. **Was genau passiert ist**: was du angeklickt hast, was du erwartet hast und was stattdessen kam
3. Version von PC-Helfer und von Windows

Meldungen sind öffentlich. Mach persönliche Daten auf Screenshots vorher unkenntlich. Dafür brauchst du ein kostenloses GitHub-Konto.
