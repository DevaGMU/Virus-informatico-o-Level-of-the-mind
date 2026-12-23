---
tipo: capitolo
stato: In corso
responsabile: Gianluca
pitch: No
scuola: Se serve
produzione: Sì
---
# Tecnica

## Motore e strumenti

> [!guida] Obbligatoria
> Con numero di versione: cambiare a metà progetto costa.

> [!question] Da completare
> Mancano la versione di Unreal, la scelta tra Blueprint e C++ e il controllo versione.

**Motore**

- [ ] Unity
- [x] Unreal
- [ ] Godot
- [ ] GameMaker
- [ ] Proprietario
- [ ] Altro:

**Dettagli**

- **Versione:**
- **Linguaggi e plugin:** AI Perception e Behavior Tree, già presenti in Unreal
- **Controllo versione:** %%Git, Perforce…%%
- **Strumenti:** %%grafica, audio, livelli, gestione attività%%

## Requisiti e prestazioni

> [!guida] Obbligatoria
> Prova sulla macchina più debole che vuoi supportare.

> [!question] Da completare
> Non coperti dal pitch.

|   | Minimi | Consigliati |
| --- | --- | --- |
| Hardware di riferimento |   |   |
| Risoluzione |   |   |
| FPS |   |   |
| Memoria |   |   |
| Spazio su disco |   |   |
| Tempo di caricamento |   |   |

## Salvataggi

> [!guida] Obbligatoria
> Cosa si salva, quando, e cosa succede se il file si rompe.

> [!question] Da completare
> Da decidere: la firma dura tutta la partita, quindi va salvata anche lei. Per una slice di 20-40 minuti potresti non salvare affatto.

**Tipo**

- [ ] Automatico
- [ ] Checkpoint
- [ ] Manuale
- [ ] Punti fissi
- [ ] Cloud
- [ ] Nessuno

**Dettagli**

- **Dati salvati:**
- **Slot:** %%numero%%

## Architettura e dati

> [!guida] Se serve
> Solo le scelte che vincolano il design. Il resto va nel documento tecnico.

- **Sistemi principali:** vedi lo schema sotto
- **Dati modificabili dai designer:** da definire; candidati: tempi del CQB, valori della firma, munizioni %%file, tabelle, ScriptableObject…%%

```mermaid
flowchart LR
  A[AI Perception] --> B[Eventi]
  B --> C[Behavior Tree]
  C --> D[Firma virale]
  D --> E[Feedback]
```

| Blocco | Compito |
| --- | --- |
| AI Perception | Vista, udito, danno e team configurabili |
| Eventi | Ogni stimolo diventa un trigger |
| Behavior Tree | Pattugliamento, sospetto, allarme |
| Firma virale | Componente sul player che pesa le azioni |
| Feedback | UI, VFX e audio leggono lo stato |

## Rete e servizi online

%%Il pitch non prevede funzioni online: puoi eliminare questa sezione.%%

> [!guida] Se serve
> Specifica cosa funziona ancora senza connessione.

- **Modello di rete:**
- **Autorità:** %%client o server%%
- **Latenza tollerata:** %%ms%%
- **Servizi esterni:** %%account, classifiche, statistiche%%

## Rischi tecnici

> [!guida] Obbligatoria
> Le incognite vanno provate per prime con un prototipo.

> [!tip] Proposta da validare
> Sono le due incognite che proverei per prime.

| Incognita | Prototipo di verifica | Entro | Stato |
| --- | --- | --- | --- |
| La Firma virale è chiara e divertente? | Una stanza, una guardia, due azioni con indicatore |   | Da fare |
| Le guardie si passano le informazioni in modo affidabile? | Due guardie e un corpo da trovare |   | Da fare |
