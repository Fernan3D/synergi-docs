# Hilfe — Synergi

**Sprache:** [Español](../es/README.md) · [English](../en/README.md) · [Português](../pt/README.md) · [Français](../fr/README.md) · Deutsch · [Italiano](../it/README.md) · [日本語](../ja/README.md) · [中文](../zh/README.md)

Synergi ist ein Aufgabenboard für kleine Teams (2–8 Personen). Es eignet sich für Spiele und andere Arbeitsarten, je nach Vorlage und Schwerpunkt des Projekts. Es läuft auf dem Desktop (Windows), mit **Local-first**-Daten und optionaler Synchronisierung zwischen PCs.

[imagen]

---

## Start

Unter **Start** legen Sie Projekte an, öffnen gespeicherte oder treten einem geteilten Projekt bei.

Die Titelleiste zeigt das Synergi-Logo (zurück zum Hub), Benachrichtigungen und die Fensterknöpfe. In einem Projekt sehen Sie außerdem Projektsymbol und -name, Ansichten, Profil, **Team** und **Teilen**.

| Aktion | Wirkung |
|--------|---------|
| **Neues Projekt** | Name, Bereich oder Schwerpunkt, Datenordner und Ablaufvorlage |
| **Gespeicherte Projekte** | Lokale Karten oder geteilte Projekte, an denen Sie schon teilnehmen |
| **Archiviert** | Archivierte Projekte; Sie können sie wiederherstellen |
| **Beitreten** | Einem geteilten Projekt beitreten; Datenordner wählbar |

[imagen]

In der Seitenleiste: **Neuigkeiten**, **Hilfe**, **Tutorials** und **Optionen** (Profil, Design, Sprache, Datumsformat, Tagesbeginn, Desktop-Hinweise und Ton).

### Bereich oder Schwerpunkt und Datenordner

Beim Anlegen wählen Sie **Bereich oder Schwerpunkt** (Videospiele, Software, Produkt, Marketing, Design, Audiovisuell, Architektur, Forschung, Events oder Betrieb). Das steuert Dokumenttypen und die übliche Arbeit.

Sie können auch festlegen, wo Anhänge, Dokumente und Kopien liegen. Ohne Wahl gilt der Standardordner von Synergi.

Bei einem bestehenden Projekt kann das Start-Panel die **Daten in einen anderen Ordner verschieben**. Unter **Projektoptionen** ändern Sie Symbol und **Kartendichte** dieses Projekts.

---

## Projektansichten

Im Projekt wechseln Sie die Ansicht über das obere Menü oder die Tastatur:

| Taste | Ansicht |
|-------|---------|
| `1` | Board (Kanban) |
| `2` | Liste |
| `3` | Roadmap (Meilensteine) |
| `4` | Kalender |
| `5` | Projektdokumentation |

`Ctrl+K` öffnet die Palette, um eine Aufgabe zu suchen, die Ansicht zu wechseln oder eine Aktion zu starten. `Ctrl+Z` macht die letzte Aufgabenänderung auf dem Board rückgängig; `Ctrl+Shift+Z` oder `Ctrl+Y` stellt sie wieder her.

[imagen]

**Board:** Spalten folgen der Projektvorlage; Karten ziehen oder **Verschieben nach…** nutzen.

**Liste:** Tabelle mit Filtern. **Spalten** blendet Felder ein oder aus. Mehrfachauswahl zum Verschieben, Zuweisen, Priorität oder Archivieren im Stapel.

**Roadmap:** Meilensteine in Bahnen. Balken nutzen **Startdatum** und **Fälligkeitsdatum**. Jeder Meilenstein zeigt den Fortschritt verknüpfter Aufgaben.

**Kalender:** setzt jede Aufgabe auf ihr **Fälligkeitsdatum** (oder Startdatum, wenn keine Fälligkeit da ist). Ansichten **Monat** und **Woche**. **Zu heute** kehrt zum aktuellen Monat oder zur aktuellen Woche zurück. **Agenda heute** öffnet nur die heutigen Aufgaben, ohne den Kalender zu verschieben.

---

## Kalender

- Klick auf einen Tag: Agenda mit 24 Stunden in 2-Stunden-Blöcken. Der Tag beginnt zur in Optionen gesetzten Stunde (Standard 6:00).
- Klick auf einen Zeitblock: neue Aufgabe zu dieser Stunde.
- Klick auf eine Aufgabe in der Agenda: öffnet das maximierte Detail. Klick außerhalb oder `Esc` kehrt zur Agenda zurück; `Esc` erneut schließt den Tag.
- Aufgabe auf einen anderen Tag, eine andere Stunde oder **Ohne Datum** ziehen.
- Aufgaben ohne Datum erscheinen unter Monat oder Woche als Liste.
- Eine rote Linie markiert die aktuelle Uhrzeit in der Wochenansicht und in der Tagesagenda.
- Die **Dauer** zeichnet einen Block in der Agenda.
- Wiederholungen (täglich, wöchentlich, monatlich, bestimmte Wochentage oder Daten, oder eigen) wirken blasser als echte Aufgaben.

Das Fälligkeitsdatum darf nicht vor dem Startdatum liegen.

---

## Aufgaben

- **Klick** auf eine Karte oder Zeile: Detail rechts öffnen.
- **Zweiter Klick** auf dieselbe Aufgabe: Detail maximieren. Auf dem Board gilt auch der Doppelklick.
- Klick in die Mitte, wo keine Aufgabe liegt: schließt das Seitendetail. Filter und Sortierung lassen es offen.
- In der maximierten Ansicht wechseln `←` `→` die Stufe und `↑` `↓` die Aufgabe.
- **`C`**: neue Aufgabe in der ersten Stufe.
- **`Esc`**: maximierte Ansicht, Detail oder Agenda schließen.

Im Detail bearbeiten Sie Titel, Beschreibung, Stufe, Zuweisung, Beobachter, Priorität, Disziplin, Daten, Dauer, Wiederholung, eigene Felder, Checkliste, Bilder, angehängte Dokumentation, Werkzeug/Software, Unteraufgaben, Abhängigkeiten und Kommentare.

**Disziplin** ist eine Liste (Design, Art, Code…) und erlaubt projekt eigene Werte. **Meilensteine** funktionieren gleich.

[imagen]

### Beobachter, Erwähnungen und Felder

- Eine Aufgabe **beobachten**: Sie erhalten Hinweise zu ihrer Aktivität.
- In Kommentaren erwähnt `@Name` ein Teammitglied.
- Die Administration kann **eigene Felder** (Text oder Zahl) festlegen und bearbeiten. Sie gelten in Suche, Filtern und Sortierung.

### Unteraufgaben und Epics

- Ein **Epic** kann Kindaufgaben haben.
- Eine normale Aufgabe kann **Unteraufgaben** haben (`parentTaskId`).
- **×** an einer Unteraufgabe **löst** sie vom Elternteil; die Board-Karte bleibt.

### Abhängigkeiten

- **Hängt ab von** listet Vorgänger, die vor der Arbeit an der Aufgabe erledigt sein sollen.
- Zyklen sind nicht erlaubt. Löschen Sie einen Vorgänger, wird die Abhängigkeit bei den anderen bereinigt.

[imagen]

### Blockade und Bugs

- **Blockiert** mit Grund markieren; entfernen, wenn es gelöst ist.
- Typ **Bug** mit Schweregrad fürs Triage.

---

## Filter und Posteingang

- Seitenleiste mit gespeicherten Filtern und Ansicht **Triage**.
- **+ Filter** umfasst Datum: überfällig, heute, diese Woche oder ohne Datum.
- In der Projektübersicht listet **Überfällig** verspätete Aufgaben.
- Option **Unteraufgaben einbeziehen** in den Ergebnissen.
- Die Suche prüft Titel und übrige Felder, auch eigene.

[imagen]

---

## Team und Synchronisierung

### Lokales Projekt

Es existiert nur auf Ihrem PC, bis Sie es als **zentrale Administration** teilen.

### Geteiltes Projekt

1. Die zentrale Administration schaltet Teilen ein und gibt Pfad/Code weiter.
2. Andere Mitglieder nutzen **Beitreten** unter Start.
3. Periodische Sync hält Board und Metadaten gleich; Anhänge können im Hintergrund laden.

[imagen]

| Rolle | Kurz |
|-------|------|
| **Zentrale Administration** | Einladen, Anfragen freigeben, Rechte, Projektoptionen |
| **Stellvertretung** | Kann übernehmen, wenn die zentrale Person fehlt |
| **Mitglied** | Je nach Rechten: nur Eigenes oder Zugewiesenes anlegen/bearbeiten |

Zugriffsanfragen werden unter **Teilen** angenommen oder abgelehnt. **Projekt verlassen** steht in den Eigenschaften (Startpanel und Zahnrad).

Unter **Projektoptionen** (Zahnrad): Teilen, eigene Felder, Dichte, Export/Import, Projekt archivieren oder verlassen.

Status auf der Startkarte: synchronisiert, ausstehend, keine Verbindung zur zentralen Administration, Dateifortschritt.

---

## Hinweise

Die Glocke zeigt Zuweisungen, Erwähnungen, Aktivität beobachteter Aufgaben und Fälligkeiten. Der Ungelesen-Zähler ist rot. Jeder Hinweis lässt sich löschen. Das Infobereich-Symbol zeigt einen roten Punkt bei ungelesenen Hinweisen.

Hat das Fenster keinen Fokus, kann Windows einen Desktop-Hinweis zeigen (Synergi-Symbol). Er kommt nur, wenn die Aufgabe Ihnen zugewiesen ist oder Sie sie beobachten. Unter **Optionen** schalten Sie diese Hinweise aus, wählen die Typen oder ändern den Ton; bei der Wahl spielt eine Probe.

Ein Klick auf den Desktop-Hinweis öffnet Projekt und Aufgabendetail, auch von Start aus.

Ändern Sie die Uhrzeit einer bereits gemeldeten Aufgabe, kann die Erinnerung erneut kommen, wenn sie fällig ist.

[imagen]

---

## Tastenkürzel (Kurz)

| Taste | Aktion |
|-------|--------|
| `C` | Neue Aufgabe (erste Stufe) |
| `Esc` | Maximierte Ansicht, Detail oder Agenda schließen |
| `←` `→` | Maximierte Ansicht: vorherige oder nächste Stufe |
| `↑` `↓` | Maximierte Ansicht: vorherige oder nächste Aufgabe |
| `1`–`5` | Ansicht wechseln |
| `Ctrl+K` | Aufgabe, Ansicht oder Aktion suchen |
| `Ctrl+Z` | Aufgabenänderung auf dem Board rückgängig |
| `Ctrl+Shift+Z` / `Ctrl+Y` | Wiederherstellen |

---

## Schritt-für-Schritt-Tutorials

- [Tutorial-Index](../../tutorials/de/README.md)
- [Erstes Projekt anlegen](../../tutorials/de/01-crear-proyecto.md)
- [Board und Ansichten](../../tutorials/de/02-tablero-y-vistas.md)
- [Aufgabendetail](../../tutorials/de/03-detalle-de-tarea.md)
- [Team und Synchronisation](../../tutorials/de/04-equipo-y-sincronizacion.md)
- [Unteraufgaben und Abhängigkeiten](../../tutorials/de/05-subtareas-y-dependencias.md)

---

## Vorschläge und Support

In der App: **Hilfe → Vorschlag senden** (öffnet Ihr Mailprogramm).

Installierte Version: unter Start, unten in der Seitenleiste (`Synergi x.x.x`).

---

*Nutzerdokumentation von Synergi. Wird mit jeder Version aktualisiert.*


## Kartenvorlagen und Import

Wählen Sie unter **Projektoptionen → Kartenvorlagen** eine Karte aus, benennen Sie die Vorlage und speichern Sie sie. Wählen Sie **Vorlage verwenden** in der Zielspalte. Felder werden übernommen und Checklisten zurückgesetzt. Vorlagen bleiben je Projekt auf diesem Computer.

Die zentrale Administration kann über **Projektoptionen → Karten importieren** CSV-Dateien mit Kopfzeile oder Trello-Board-JSON auswählen. Ordnen Sie Felder und Spalten zu, prüfen Sie die Vorschau und fügen Sie die Karten hinzu. Trello-JSON übernimmt Checklisten und Labels. Kommentare, Anhänge und archivierte Trello-Karten sind ausgeschlossen.
