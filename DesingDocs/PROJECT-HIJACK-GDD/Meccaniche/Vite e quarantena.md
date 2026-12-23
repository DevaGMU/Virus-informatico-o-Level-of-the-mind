---
tipo: meccanica
priorita:
stato: Da rivedere
responsabile: Gianluca
---
# Vite e quarantena

**In una frase:** La prima morte ti chiude in una stanza trappola: trova l’uscita o vieni eliminato.

## Input
Movimento

## Regole e limiti
- Hai due vite
- Alla prima morte finisci in quarantena
- Ci sono più varchi ma uno solo è vero, in posizione casuale
- Se scade il timer vieni eliminato
- Se esci continui senza seconda vita
- Un raccoglibile la restituisce
- Senza seconda vita non c’è quarantena: game over

## Valori iniziali

| Parametro | Valore | Note |
| --- | --- | --- |
| Timer | 20 s | Valore di prova |
| Varchi | 6 | Valore di prova |

## Feedback
- **Visivo:** bordi rossi che si stringono; game over in glitch
- **Sonoro:** 
- **Vibrazione:** 

## Interazioni
- [[Firma virale]]

## Casi limite
- **I varchi falsi si sigillano?** Proposta del pitch, da confermare
- **Dove riappari dopo la fuga?** Da definire

## Pilastro che sostiene
Da collegare a un pilastro

> [!question] Da completare
> Il pitch la descrive, ma non la elenca nella vertical slice. Decidi se entra e assegna la priorità.

```mermaid
flowchart TD
  A[Morte] --> B{Seconda vita?}
  B -->|No| F[Game over]
  B -->|Sì| C[Quarantena]
  C -->|Timer scaduto| F
  C -->|Uscita trovata| D[Continui senza seconda vita]
  D -->|Raccoglibile| E[Seconda vita recuperata]
```
