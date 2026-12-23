---
tipo: capitolo
stato: In corso
responsabile: Gianluca
pitch: No
scuola: Sì
produzione: Sì
---
# Interfaccia, onboarding e accessibilità

## Flusso delle schermate

> [!guida] Obbligatoria
> Il percorso dall’avvio alla partita e ritorno.
> **Fatto quando:** dall’avvio al gioco bastano pochi passaggi e nessuna schermata è senza uscita.

> [!question] Da completare
> Dal pitch vengono videocall, quarantena e game over. Avvio e menu li ho aggiunti per completare il percorso: spunta le altre schermate che vuoi.

```mermaid
flowchart TD
  A[Avvio] --> B[Menu principale]
  B --> C[Videocall con la task]
  C --> D[Gioco]
  D --> E[Quarantena]
  E --> D
  E --> F[Game over glitch]
  D --> F
  F --> B
```

**Schermate**

- [ ] Avvio
- [ ] Menu principale
- [ ] Selezione livello
- [ ] Selezione personaggio
- [ ] Impostazioni
- [ ] Pausa
- [ ] Inventario
- [ ] Mappa
- [ ] Negozio
- [ ] Risultati
- [x] Sconfitta
- [ ] Crediti

## Interfaccia in gioco (HUD)

> [!guida] Obbligatoria
> Mostra solo ciò che serve per la prossima decisione.

> [!question] Da completare
> Il pitch chiede indicatori leggibili per firma e allerta. Gli altri elementi li ho ricavati dalle meccaniche: decidi posizione e quali tenere.

| Elemento | Posizione | Quando appare |
| --- | --- | --- |
| Firma: camuffamento |   | Da definire |
| Firma: eliminazione |   | Da definire |
| Stato di allerta |   | Quando cambia |
| Munizioni |   | Da definire |
| Timer del camuffamento |   | Durante i 15 s |
| Timer della quarantena |   | In quarantena |
| Seconda vita |   | Da definire |

## Onboarding e tutorial

> [!guida] Obbligatoria
> Insegna una cosa alla volta, facendola fare.

> [!tip] Proposta da validare
> Il pitch dice solo che nel livello facile si imparano le regole. L’ordine è una mia proposta.

**Metodo**

- [x] Livello guidato
- [ ] Suggerimenti contestuali
- [ ] Ambiente
- [ ] Area di prova
- [ ] Manuale

| Ordine | Cosa si impara | Come |
| --- | --- | --- |
| 1 | Leggere coni visivi ed evitare le guardie | Livello facile |
| 2 | CQB e camuffamento | Livello facile |
| 3 | Firma virale: la stessa azione perde efficacia | Livello facile |
| 4 | Gate di firma e switch | Livello avanzato |

- [ ] Il tutorial si può saltare e rivedere
- [ ] Chi torna dopo settimane trova un promemoria

## Impostazioni

> [!guida] Obbligatoria
> Spunta ciò che sarà disponibile al lancio.

> [!question] Da completare
> Non coperte dal pitch. Per la slice bastano poche voci: volume, risoluzione, lingua.

**Video**

- [ ] Risoluzione
- [ ] Finestra / schermo intero
- [ ] Qualità
- [ ] Limite FPS
- [ ] V-Sync
- [ ] Campo visivo
- [ ] Luminosità

**Audio**

- [ ] Volume generale
- [ ] Musica
- [ ] Effetti
- [ ] Voci
- [ ] Uscita audio

**Gioco**

- [ ] Lingua
- [ ] Difficoltà
- [ ] Sottotitoli
- [ ] Vibrazione
- [ ] Salvataggi cloud

## Accessibilità

> [!guida] Obbligatoria
> Decidila ora: molte di queste voci cambiano la UI e i controlli.

> [!question] Da completare
> Due punti da risolvere: l’allerta usa un colore unico, quindi serve anche una forma o un suono; il game over glitch lampeggia, quindi serve un avviso o un’opzione per ridurlo.

**Vista**

- [ ] Testo ridimensionabile
- [ ] Alto contrasto
- [ ] Modalità daltonismo
- [ ] Mai solo il colore
- [ ] Lettura dello schermo

**Udito**

- [ ] Sottotitoli
- [ ] Nome di chi parla
- [ ] Indicatori visivi dei suoni
- [ ] Audio mono

**Motricità**

- [ ] Comandi rimappabili
- [ ] Una mano sola
- [ ] Pressione prolungata o alternata
- [ ] Assistenza alla mira

**Cognizione**

- [ ] Velocità di gioco
- [ ] Promemoria obiettivi
- [ ] Testi semplici
- [ ] Pausa sempre disponibile

**Fotosensibilità**

- [ ] Avviso iniziale
- [ ] Riduzione lampeggi
- [ ] Riduzione scuotimento camera
- [ ] Riduzione movimento

## Localizzazione

> [!guida] Se serve
> Prevedi testi più lunghi di circa un terzo rispetto all’inglese.

> [!question] Da completare
> Il pitch è in italiano e inglese, ma non dice in quali lingue sarà il gioco.

**Lingue**

- [ ] Italiano
- [ ] Inglese
- [ ] Francese
- [ ] Tedesco
- [ ] Spagnolo
- [ ] Portoghese
- [ ] Giapponese
- [ ] Cinese
- [ ] Altro:

**Dettagli**

- [ ] Testi separati dal codice
- [ ] Font con tutti i caratteri necessari
- [ ] Nessun testo dentro le immagini
- [ ] Date, numeri e plurali adattati
