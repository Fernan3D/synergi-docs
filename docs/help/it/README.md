# Aiuto — Synergi

**Lingua:** [Español](../es/README.md) · [English](../en/README.md) · [Português](../pt/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · Italiano · [日本語](../ja/README.md) · [中文](../zh/README.md)

Synergi è una bacheca di attività per team piccoli (2–8 persone). Serve per i videogiochi e per altri tipi di lavoro, in base al modello e all’ambito del progetto. Funziona su desktop (Windows), con dati **local-first** e sincronizzazione opzionale tra PC.

[imagen]

---

## Inizio

Da **Inizio** crei progetti, apri quelli salvati o entri in un progetto condiviso.

La barra del titolo mostra il logo Synergi (torna all’Hub), gli avvisi e i pulsanti della finestra. Dentro un progetto vedi anche icona e nome del progetto, le viste, il profilo, **Team** e **Condividi**.

| Azione | Cosa fa |
|--------|---------|
| **Nuovo progetto** | Nome, ramo o ambito, cartella dati e modello di flusso |
| **Progetti salvati** | Schede locali o progetti condivisi a cui già partecipi |
| **Archiviati** | Progetti archiviati; puoi ripristinarli |
| **Unisciti** | Entri in un progetto condiviso; puoi scegliere la cartella dati |

[imagen]

Nella barra laterale: **Novità**, **Aiuto**, **Tutorial** e **Opzioni** (profilo, tema, lingua, formato data, inizio giornata, avvisi desktop e suono).

### Ramo o ambito e cartella dati

Quando crei un progetto scegli **ramo o ambito** (videogiochi, software, prodotto, marketing, design, audiovisivo, architettura, ricerca, eventi o operazioni). Questo orienta i tipi di documento e il lavoro abituale.

Puoi anche scegliere dove salvare allegati, documenti e copie. Se non scegli, Synergi usa la cartella predefinita.

Su un progetto già creato, il pannello Inizio permette di **spostare i dati in un’altra cartella**. In **Opzioni progetto** puoi cambiare icona e **densità** delle schede di quel progetto.

---

## Viste del progetto

Dentro un progetto cambi vista dal menu in alto o dalla tastiera:

| Tasto | Vista |
|-------|--------|
| `1` | Bacheca (Kanban) |
| `2` | Elenco |
| `3` | Roadmap (traguardi) |
| `4` | Calendario |
| `5` | Documentazione del progetto |

`Ctrl+K` apre la palette per cercare un’attività, cambiare vista o lanciare un’azione. `Ctrl+Z` annulla l’ultima modifica di attività sulla bacheca; `Ctrl+Shift+Z` o `Ctrl+Y` la ripristina.

[imagen]

**Bacheca:** colonne secondo il modello del progetto; trascina le schede o usa **Sposta in…**.

**Elenco:** tabella con filtri. **Colonne** mostra o nasconde i campi. Selezione multipla per spostare fase, assegnare, priorità o archiviare in blocco.

**Roadmap:** traguardi in corsie. Le barre usano **data di inizio** e **data di scadenza**. Ogni traguardo mostra l’avanzamento delle attività collegate.

**Calendario:** dipinge ogni attività sulla **data di scadenza** (o sulla data di inizio se manca la scadenza). Viste **Mese** e **Settimana**. **Vai a oggi** torna al mese o alla settimana corrente. **Agenda di oggi** apre solo le attività di oggi, senza spostare il calendario.

---

## Calendario

- Clic su un giorno: agenda delle 24 ore a fasce di 2 ore. Il giorno inizia all’ora impostata in Opzioni (predefinito 6:00).
- Clic su una fascia: crea un’attività a quell’ora.
- Clic su un’attività dell’agenda: apre il dettaglio massimizzato. Clic fuori o `Esc` torna all’agenda; `Esc` di nuovo chiude il giorno.
- Trascina un’attività su un altro giorno, un’altra ora o **Senza data**.
- Le attività senza data appaiono sotto il mese o la settimana, in elenco.
- Una linea rossa segna l’ora attuale nella vista settimana e nell’agenda del giorno.
- La **durata** dipinge un blocco nell’agenda.
- Le ripetizioni (ogni giorno, ogni settimana, ogni mese, giorni o date precise, o personalizzata) sono più tenui delle attività reali.

La data di scadenza non può precedere la data di inizio.

---

## Attività

- **Clic** su una scheda o riga: apre il dettaglio a destra.
- **Secondo clic** sulla stessa attività: massimizza il dettaglio. Sulla bacheca vale anche il doppio clic.
- Clic al centro, dove non c’è attività: chiude il dettaglio laterale. Filtri e ordinamento lo lasciano aperto.
- Nella vista massimizzata, `←` `→` cambiano fase e `↑` `↓` attività.
- **`C`**: nuova attività nella prima fase.
- **`Esc`**: chiude vista massimizzata, dettaglio o agenda.

Nel dettaglio puoi modificare titolo, descrizione, fase, assegnazione, follower, priorità, disciplina, date, durata, ripetizione, campi personalizzati, checklist, immagini, documentazione allegata, strumento/software, sottoattività, dipendenze e commenti.

La **disciplina** è un elenco (design, arte, codice…) e accetta valori propri del progetto. I **traguardi** funzionano allo stesso modo.

[imagen]

### Follower, menzioni e campi

- **Segui** un’attività: ricevi avvisi sulla sua attività.
- Nei commenti, `@nome` menziona qualcuno del team.
- L’amministratore può definire e **modificare campi personalizzati** (testo o numero). Servono in ricerca, filtri e ordinamento.

### Sottoattività ed epic

- Un’attività **epic** può avere attività figlie.
- Un’attività normale può avere **sottoattività** (`parentTaskId`).
- **×** su una sottoattività la **scollega** dal padre; la scheda resta sulla bacheca.

### Dipendenze

- **Dipende da** elenca i predecessori da risolvere prima di lavorare l’attività.
- I cicli non sono ammessi. Se elimini un predecessore, la dipendenza si pulisce sulle altre.

[imagen]

### Blocco e bug

- Segna **bloccata** con un motivo; toglilo quando è risolto.
- Tipo **bug** con gravità per il triage.

---

## Filtri e casella

- Barra laterale di filtri salvati e vista **Triage**.
- **+ Filtro** include la data: scadute, oggi, questa settimana o senza data.
- Nel riepilogo del progetto, **Scadute** elenca le attività in ritardo.
- Opzione per **includere le sottoattività** nei risultati.
- La ricerca guarda titolo e altri campi, anche quelli personalizzati.

[imagen]

---

## Team e sincronizzazione

### Progetto locale

Esiste solo sul tuo PC finché non lo condividi come **amministratore centrale**.

### Progetto condiviso

1. L’amministratore centrale attiva la condivisione e consegna percorso/codice.
2. Gli altri membri usano **Unisciti** in Inizio.
3. La sincronizzazione periodica allinea bacheca e metadati; gli allegati possono scaricarsi in background.

[imagen]

| Ruolo | Sintesi |
|-------|---------|
| **Amministratore centrale** | Invita, approva richieste, permessi, opzioni del progetto |
| **Vice** | Può subentrare se manca il centrale |
| **Membro** | Secondo i permessi: creare/modificare solo il proprio o l’assegnato |

Le richieste di accesso si accettano o rifiutano in **Condividi**. **Esci dal progetto** è nelle proprietà (pannello Inizio e ingranaggio).

In **Opzioni progetto** (ingranaggio): condivisione, campi personalizzati, densità, esporta/importa, archivia o esci dal progetto.

Stato sulla scheda Inizio: sincronizzato, in attesa, nessuna connessione al centrale, avanzamento file.

---

## Avvisi

La campana mostra assegnazioni, menzioni, attività delle attività che segui e scadenze. Il contatore dei non letti è rosso. Ogni avviso si può eliminare. L’icona nell’area di notifica mostra un punto rosso se ci sono avvisi non letti.

Se la finestra non ha il focus, Windows può mostrare un avviso desktop (icona Synergi). Arriva solo se l’attività è assegnata a te o la segui. In **Opzioni** puoi disattivare questi avvisi, scegliere i tipi o cambiare il suono; scegliendo un suono parte un’anteprima.

Un clic sull’avviso desktop apre il progetto e il dettaglio dell’attività, anche da Inizio.

Se cambi l’ora di un’attività già avvisata, il promemoria può tornare quando spetta.

[imagen]

---

## Scorciatoie da tastiera (sintesi)

| Tasto | Azione |
|-------|--------|
| `C` | Nuova attività (prima fase) |
| `Esc` | Chiudi vista massimizzata, dettaglio o agenda |
| `←` `→` | Vista massimizzata: fase precedente o successiva |
| `↑` `↓` | Vista massimizzata: attività precedente o successiva |
| `1`–`5` | Cambia vista |
| `Ctrl+K` | Cerca attività, vista o azione |
| `Ctrl+Z` | Annulla modifica di attività sulla bacheca |
| `Ctrl+Shift+Z` / `Ctrl+Y` | Ripristina |

---

## Tutorial passo passo

- [Indice dei tutorial](../../tutorials/it/README.md)
- [Crea il tuo primo progetto](../../tutorials/it/01-crear-proyecto.md)
- [Bacheca e viste](../../tutorials/it/02-tablero-y-vistas.md)
- [Dettaglio attività](../../tutorials/it/03-detalle-de-tarea.md)
- [Team e sincronizzazione](../../tutorials/it/04-equipo-y-sincronizacion.md)
- [Sottoattività e dipendenze](../../tutorials/it/05-subtareas-y-dependencias.md)

---

## Suggerimenti e supporto

Dall’app: **Aiuto → Invia suggerimento** (apre il client di posta).

Versione installata: in Inizio, in fondo al menu laterale (`Synergi x.x.x`).

---

*Documentazione utente di Synergi. Si aggiorna a ogni versione.*


## Modelli di scheda e importazione

In **Opzioni progetto → Modelli di scheda**, seleziona una scheda, assegna un nome al modello e salvalo. Scegli **Usa modello** nella colonna di destinazione. I campi vengono copiati e le voci delle liste deselezionate. I modelli restano su questo computer per progetto.

In **Opzioni progetto → Importa schede**, l’amministratore centrale può scegliere un CSV con intestazioni o un JSON di una bacheca Trello. Abbina campi e colonne, verifica l’anteprima e aggiungi le schede. Il JSON include liste di controllo ed etichette. Commenti, allegati e schede Trello archiviate sono esclusi.
