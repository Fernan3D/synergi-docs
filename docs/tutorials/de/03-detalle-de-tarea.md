# Tutorial 3 — Aufgabendetail

**Sprache:** [Español](../es/03-detalle-de-tarea.md) · [English](../en/03-detalle-de-tarea.md) · [Português](../pt/03-detalle-de-tarea.md) · [Français](../fr/03-detalle-de-tarea.md) · Deutsch · [Italiano](../it/03-detalle-de-tarea.md) · [日本語](../ja/03-detalle-de-tarea.md) · [中文](../zh/03-detalle-de-tarea.md)

**Geschätzte Zeit:** 12 Minuten  

---

## Detail öffnen

- **Ein Klick** auf eine Karte: Detailpanel rechts.
- **Zweiter Klick** auf dieselbe Aufgabe: Detail maximieren. Auf dem Board gilt auch der Doppelklick.
- In der **Liste**: ein Klick öffnet das Detail; ein weiterer maximiert es.
- In der **Tagesagenda**: ein Klick maximiert die Aufgabe.
- Klick außerhalb oder `Esc` schließt die maximierte Ansicht. Klick in die Mitte ohne Aufgabe, oder `Esc` erneut, schließt das Seitendetail.
- In der maximierten Ansicht wechseln `←` `→` die Stufe und `↑` `↓` die Aufgabe.
- Ein Hinweis der Glocke oder von Windows öffnet das vergrößerte Detail.

[imagen]

---

## Grundfelder

| Feld | Nutzen |
|------|--------|
| Titel | Name auf der Karte |
| Beschreibung | Freitext; Formatierung je nach Editor |
| Stufe | Aktuelle Kanban-Spalte |
| Zuweisung | Verantwortliche Person |
| Beobachter | Wer Hinweise zu dieser Aufgabe erhält |
| Priorität | Keine / niedrig / mittel / hoch / dringend |
| Disziplin | Projektliste; eigener Wert möglich |
| Startdatum | Beginn; die Roadmap nutzt es für den Balken |
| Fälligkeitsdatum | Frist; der Kalender setzt diesen Tag |
| Lieferuhrzeit | Erinnerung zu dieser Stunde, nicht nur am Tag |
| Dauer | Arbeitsblock in der Tagesagenda |
| Wiederholen | Täglich, wöchentlich, monatlich, bestimmte Wochentage oder Daten, oder eigen |
| Meilenstein | Planung auf der Roadmap |

Das Fälligkeitsdatum darf nicht vor dem Startdatum liegen.

[imagen]

---

## Checkliste und Bilder

- **Checklisten**-Punkte hinzufügen und beim Erledigen abhaken.
- **Bild hinzufügen** in der Beschreibung oder bei Anhängen, je nach Detail-UI.

[imagen]

---

## Werkzeug / Software

Feld mit Suche: Werkzeuge aus dem Projektkatalog wählen oder eines für dieses Projekt anlegen (etwa Engine, DCC, Asset-Manager).

[imagen]

---

## Eigene Felder

Hat das Projekt eigene Felder (Text oder Zahl), erscheinen sie im Detail. Diese Werte gehen in Suche, Filter und Listensortierung ein.

[imagen]

---

## Kommentare und Dateien

- **Kommentare** in der Aufgabenaktivität schreiben.
- `@Name` erwähnt ein Teammitglied.
- **Datei anhängen** kopiert die Datei in den Projektspeicher (bei geteilten Projekten kann sie später synchronisieren).

[imagen]

---

## Archivieren, duplizieren, löschen

Unten im Detail (je nach Rechten):

- **Archivieren** — blendet vom aktiven Board aus; wiederherstellbar.
- **Duplizieren** — Kopie mit leerem Verlauf.
- **Löschen** — Entfernen mit Bestätigung.

Wenn Sie eine wiederkehrende Aufgabe abschließen, entsteht die nächste mit verschobenem Datum.

[imagen]

---

## Nächster Schritt

→ [Tutorial 4 — Team und Synchronisation](./04-equipo-y-sincronizacion.md)


## Kartenvorlagen und Import

1. Wählen Sie unter **Projektoptionen → Kartenvorlagen** eine Karte aus, benennen Sie die Vorlage und speichern Sie sie. Wählen Sie **Vorlage verwenden** in der Zielspalte. Felder werden übernommen und Checklisten zurückgesetzt. Vorlagen bleiben je Projekt auf diesem Computer.
2. Die zentrale Administration kann über **Projektoptionen → Karten importieren** CSV-Dateien mit Kopfzeile oder Trello-Board-JSON auswählen. Ordnen Sie Felder und Spalten zu, prüfen Sie die Vorschau und fügen Sie die Karten hinzu. Trello-JSON übernimmt Checklisten und Labels. Kommentare, Anhänge und archivierte Trello-Karten sind ausgeschlossen.
