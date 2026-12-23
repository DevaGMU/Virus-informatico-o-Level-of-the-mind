---
tipo: capitolo
stato: In corso
responsabile: Gianluca
pitch: No
scuola: Se serve
produzione: Sì
---
# Progressione e bilanciamento

## Progressione

> [!guida] Obbligatoria
> Cosa cresce: il personaggio, l’abilità di chi gioca o le opzioni disponibili.

> [!tip] Proposta da validare
> Il pitch parla di exploit sbloccabili ma non dice quando arriva il primo: l’ho messo nel livello avanzato.

**Tipo**

- [ ] Livelli ed esperienza
- [ ] Albero abilità
- [ ] Equipaggiamento
- [ ] Sblocco aree
- [x] Sblocco contenuti
- [x] Abilità del giocatore
- [ ] Tra una run e l’altra

| Momento | Cosa si sblocca | Cosa si impara |
| --- | --- | --- |
| Livello facile |   | Le regole base, negli strati esterni |
| Livello avanzato | Primo exploit | Firma, camuffamento e gate insieme |
| Dopo la slice | Altri exploit e strati | Crittografia, Antivirus, Kernel |

## Difficoltà

> [!guida] Obbligatoria
> Definisci i parametri che cambiano, non solo i nomi dei livelli.

> [!question] Da completare
> Decidi se servono comunque opzioni facile e difficile. Se no, elimina la prima tabella.

Non ci sono livelli di difficoltà a scelta: la sfida cresce con gli strati e si adatta con la Firma virale.

**Modello**

- [ ] Fissa
- [ ] A scelta
- [x] Crescente
- [x] Adattiva
- [ ] Opzioni di assistenza

| Parametro | Facile | Normale | Difficile |
| --- | --- | --- | --- |
| Salute nemici |   |   |   |
| Danno subito |   |   |   |
| Risorse disponibili |   |   |   |
| Checkpoint |   |   |   |

| Strato | Difesa indicativa |
| --- | --- |
| Perimetro | 20% |
| Firewall | 40% |
| Crittografia | 60% |
| Antivirus | 80% |
| Kernel | 100% |

## Economia di gioco

> [!guida] Se serve
> Per ogni risorsa scrivi entrate e uscite. I calcoli stanno nel foglio di bilanciamento.
> **Fatto quando:** le entrate per ora e le uscite per ora sono stimate.

| Risorsa | Come si ottiene | Come si spende | Limite |
| --- | --- | --- | --- |
| Efficacia del camuffamento | Evasione, usare le armi, stanza super protetta | Ogni CQB | 100% |
| Efficacia dell’eliminazione | Evasione, usare il CQB, stanza super protetta | Ogni eliminazione con arma | 100% |
| Munizioni | Nel livello, poche sui nemici eliminati | Ogni sparo | Da definire |
| Seconda vita | Raccoglibile | Prima morte | 1 |

## Ricompense

> [!guida] Se serve
> Alterna premi certi e sorprese, piccoli e grandi.

> [!question] Da completare
> L’unica ricompensa descritta è l’exploit. Valuta cosa premia chi esplora o supera una stanza super protetta.

**Tipi**

- [x] Potere
- [ ] Contenuto
- [ ] Estetica
- [ ] Storia
- [ ] Moneta
- [ ] Punteggio
- [ ] Status
- [ ] Obiettivi / trofei

## Punteggio e classifiche

%%Il pitch non prevede punteggio: puoi eliminare questa sezione.%%

> [!guida] Se serve
> Solo se il punteggio cambia davvero il modo di giocare.

- **Formula:**
- **Moltiplicatori:**
- **Classifiche:** %%locale, amici, globale%%

## Criteri di bilanciamento

> [!guida] Obbligatoria
> Scrivi il numero che vuoi ottenere, poi provalo.

| Misura | Obiettivo | Valore misurato |
| --- | --- | --- |
| Durata della slice | 20-40 minuti |   |
| Margine tra fine camuffamento e risveglio | 5 s |   |
| Azioni diverse usate per livello |   |   |
| Percentuale che completa il livello facile |   |   |

**Valori usati nella demo del pitch.** Sono indicativi e servono solo come punto di partenza.

| Parametro | Valore |
| --- | --- |
| Costo di un CQB sul camuffamento | -25% |
| Costo di uno sparo sull’eliminazione | -20% |
| Recupero alternando azione o con l’evasione | +8% |
| Recupero in una stanza super protetta | +60% |
| Soglia sotto cui l’azione viene riconosciuta | 40% |
| Efficacia minima | 5% |
| Guardie iniziali | 3 |
| Guardie in più per ogni eliminazione | +1 |
| Munizioni iniziali | 6 |
