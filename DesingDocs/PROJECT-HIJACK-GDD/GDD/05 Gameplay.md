---
tipo: capitolo
stato: Da rivedere
responsabile: Gianluca
pitch: Se serve
scuola: Sì
produzione: Sì
---
# Gameplay

## Core loop

> [!guida] Obbligatoria
> Il ciclo che si ripete per tutta la partita.
> **Fatto quando:** il loop breve è divertente in un prototipo senza grafica.

| Ciclo | Azioni in sequenza | Ricompensa |
| --- | --- | --- |
| Momento (secondi) | Osserva le guardie → scegli se camuffarti, eliminare o evitare | Superi la sezione |
| Sessione (minuti) | Il sistema reagisce e si adatta → cambi strategia | Nuovo exploit o strato superato |
| Lungo termine (ore) | Scendi di strato in strato fino al Kernel | Payload installato |

```mermaid
flowchart LR
  A[Osserva] --> B[Scegli]
  B --> C[Reazione]
  C --> D[Evolvi]
  D --> A
```

Ogni scelta lascia una traccia. La traccia cambia il livello successivo.

## Obiettivi, vittoria e sconfitta

> [!guida] Obbligatoria
> Regole precise, senza “circa” o “dipende”.

> [!question] Da completare
> Manca la vittoria della vertical slice, che non arriva al Kernel, e il punto da cui si riparte.

- **Obiettivo a breve termine:** Completare la task ricevuta in videocall, per esempio raggiungere un nodo o spegnere uno switch.
- **Obiettivo finale:** Mandare in shutdown i server.
- **Condizione di vittoria:** Raggiungere il Kernel e installare il payload.
- **Condizione di sconfitta:** Salute a zero senza seconda vita, oppure timer della quarantena scaduto.
- **Dopo la sconfitta:** Game over con effetto glitch. Da dove si riparte è da definire. %%da dove si riparte e cosa si perde%%

**Struttura**

- [x] Livelli
- [ ] Missioni
- [ ] Mondo aperto
- [ ] Run
- [ ] Partite
- [ ] Infinita

## Meccaniche

> [!guida] Obbligatoria
> Una nota per meccanica nella cartella “Meccaniche”, creata con il modello “Modello Meccanica”. Qui sotto compaiono da sole.
> **Fatto quando:** un programmatore può realizzarle senza farti domande.

![[Schede.base#Meccaniche]]

### Meccaniche comuni da valutare

**Movimento**

- [ ] Corsa
- [ ] Salto
- [ ] Doppio salto
- [ ] Schivata
- [ ] Scatto
- [ ] Arrampicata
- [ ] Nuoto
- [ ] Volo
- [ ] Veicoli

**Azione**

- [x] Mischia
- [x] Tiro
- [ ] Magia
- [ ] Parata
- [ ] Combo
- [x] Furtività
- [x] Interazione
- [ ] Presa

**Sistemi**

- [ ] Inventario
- [ ] Crafting
- [ ] Costruzione
- [ ] Dialoghi
- [ ] Commercio
- [ ] Missioni
- [ ] Meteo
- [ ] Ciclo giorno/notte
- [ ] Fisica
- [ ] Distruzione

## Controlli

> [!guida] Obbligatoria
> Una riga per azione. Verifica che le azioni simultanee non usino lo stesso dito.

> [!question] Da completare
> Non coperti dal pitch. Le azioni nella tabella sono quelle del gioco: mancano solo i tasti.

| Azione | Tastiera / mouse | Gamepad | Touch |
| --- | --- | --- | --- |
| Movimento |   |   |   |
| CQB |   |   |   |
| Sparare |   |   |   |
| Interagire (switch, raccoglibili) |   |   |   |
| Usare un exploit |   |   |   |
| Pausa |   |   |   |

- [ ] Comandi rimappabili
- [ ] Cambio automatico tra tastiera e gamepad
- [ ] Sensibilità e inversione degli assi

## Camera

> [!guida] Obbligatoria
> Come si muove, cosa inquadra e cosa succede vicino a pareti e bordi.

> [!question] Da completare
> Mancano altezza, inclinazione, zoom e comportamento vicino ai muri.

**Tipo**

- [ ] Fissa
- [x] Segue il giocatore
- [ ] Libera
- [ ] Su binari
- [ ] Condivisa
- [ ] Schermo diviso

**Dettagli**

- **Comportamento:** Dall’alto e inclinata, segue il virus: coni visivi, coperture e percorsi si leggono a colpo d’occhio. %%distanza, velocità, zoom, limiti%%

## Personaggio giocante

> [!guida] Obbligatoria
> Cosa può fare e con quali numeri. La sua storia va nella Narrativa.

> [!question] Da completare
> Il pitch parla di “morte” ma non dice quanti colpi servono, né se esiste una barra della salute.

| Parametro | Valore iniziale | Note |
| --- | --- | --- |
| Vite | 2 (la seconda è recuperabile) | Si recupera con un raccoglibile |
| Durata del camuffamento | 15 s | Da tarare in playtest |
| Munizioni | 6 | Valore della demo, non deciso |
| Salute |   | Da definire |
| Velocità |   | Da definire |

**Stati**

- [x] Fermo
- [x] In movimento
- [ ] In aria
- [x] Attacco
- [x] Colpito
- [ ] Stordito
- [x] Morto
- [x] Altro: camuffato

## Nemici e antagonisti

> [!guida] Se serve
> Una nota per nemico o boss nella cartella “Nemici”. Dai a ognuno un ruolo diverso: se due fanno la stessa cosa, uno è di troppo.

> [!tip] Proposta da validare
> I ruoli li ho assegnati io: guardia base, scanner per il controllo dell’area, sentinella di supporto nello strato Antivirus, fuori dalla slice.

**Ruoli utili**

- [x] Base
- [ ] Veloce
- [ ] Corazzato
- [ ] A distanza
- [ ] Supporto
- [x] Controllo area
- [ ] Élite
- [ ] Mini-boss
- [ ] Boss

![[Schede.base#Nemici]]

## Intelligenza artificiale

> [!guida] Se serve
> Descrivi cosa percepisce, cosa decide e cosa fa.

> [!question] Da completare
> Mancano distanze, angolo del cono e tempo prima che il sospetto diventi allarme.

**Stati**

- [ ] Inattivo
- [x] Pattuglia
- [x] Sospetto
- [x] Allerta
- [ ] Inseguimento
- [ ] Attacco
- [ ] Fuga
- [ ] Ricerca
- [x] Ritorno
- [x] Sleep (dopo il CQB)

**Dettagli**

- **Percezione:** Usa l’AI Perception di Unreal. Vista: cono visibile a terra. Udito: ping di spari e brute force. Vista dei corpi: una guardia in sleep o eliminata, se trovata, aumenta le difese. %%vista, udito, distanze%%
- **Coordinamento:** Le sentinelle si scambiano la tua firma. L’allarme di un gate richiama tutte le guardie. %%come collaborano i nemici%%

| Senso in Unreal | Nel mondo di gioco | Contromossa |
| --- | --- | --- |
| Vista | Guardie e scanner con cono visivo a terra | Restare fuori dal cono o camuffarsi |
| Udito | Spari e brute force generano ping | Preferire il CQB alle armi |
| Vista (corpi) | Una guardia trovata fa aumentare le difese | Agire lontano dai percorsi delle altre |
| Team | Le sentinelle si scambiano la firma | Isolare un nodo prima di agire |
| Trigger custom | Gate di firma con laser | Cambiare strada, spegnere lo switch, combattere |

## Oggetti, armi e potenziamenti

> [!guida] Se serve
> Per ogni oggetto spiega quale scelta crea.

| Nome | Tipo | Effetto | Durata / quantità | Dove si trova |
| --- | --- | --- | --- | --- |
| Arma | Arma | Elimina una guardia, ma genera un ping | Munizioni limitate | Da definire |
| Munizioni | Risorsa | Ricaricano l’arma | Da definire | Nel livello e, poche, sui nemici eliminati |
| Seconda vita | Raccoglibile | Restituisce la quarantena in caso di morte | 1 | Da definire |
| Exploit | Dispositivo | Rende visibili vista e udito nei livelli dettagliati | Da definire | Da sbloccare |

## Multiplayer e co-op

%%Il pitch non prevede multiplayer: puoi eliminare questa sezione.%%

> [!guida] Se serve
> Anche solo locale: decidilo ora, aggiungerlo dopo costa molto.

- **Numero di giocatori:** %%min - max%%
- **Ruoli:** %%differenze tra giocatori%%
- **Scalabilità:** %%come cambia la difficoltà con più persone%%

**Rete**

- [ ] Locale
- [ ] Schermo diviso
- [ ] Online P2P
- [ ] Host
- [ ] Server dedicato
- [ ] LAN

**Matchmaking**

- [ ] Inviti
- [ ] Lobby
- [ ] Casuale
- [ ] Per abilità
- [ ] Cross-play

**Dettagli**

- [ ] **Rianimazione:** regole quando un compagno cade
- [ ] **Disconnessione:** cosa succede a chi resta
- [ ] **Ingresso a partita iniziata**
- [ ] **Fuoco amico**
- [ ] **Comunicazione:** voce, testo, emote o ping
- [ ] **Comportamenti scorretti:** segnalazioni, blocco, anti-cheat
