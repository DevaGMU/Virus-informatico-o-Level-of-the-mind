---
tipo: capitolo
stato: In corso
responsabile: Gianluca
pitch: No
scuola: Sì
produzione: Sì
---
# Livelli e contenuti

## Struttura del mondo

> [!guida] Obbligatoria
> La mappa generale e come le aree sono collegate.

**Forma**

- [x] Lineare
- [ ] A rami
- [ ] Hub
- [ ] Aperta
- [ ] Interconnessa
- [ ] Procedurale
- [ ] Arena

```mermaid
flowchart TD
  A[Perimetro] --> B[Firewall]
  B --> C[Crittografia]
  C --> D[Antivirus]
  D --> E[Kernel]
```

| Strato | Regola di gioco |
| --- | --- |
| Perimetro | Proxy e filtri base, pochi scanner lenti. Qui si imparano le regole |
| Firewall | Un muro di fuoco, con varchi a tempo e scintille che rivelano chi passa |
| Crittografia | Passa solo chi ha la forma giusta |
| Antivirus | La firma conta di più: le sentinelle si scambiano ciò che sanno di te |
| Kernel | Tutte le difese insieme, poi il payload |

## Elenco dei livelli

> [!guida] Obbligatoria
> Una nota per livello nella cartella “Livelli”. Ogni livello introduce, sviluppa o combina qualcosa.
> **Fatto quando:** un level designer può costruirne il blockout senza chiederti altro.

![[Schede.base#Livelli]]

## Regole di costruzione

> [!guida] Se serve
> Le misure comuni che tengono coerenti tutti i livelli.

> [!question] Da completare
> Servono le misure: larghezza corridoi, altezza coperture, raggio dei coni.

- **Metriche:** da definire con chi fa il level design %%altezza salto, larghezza corridoi, distanza di tiro%%
- **Linguaggio visivo:** cono a terra per la vista, ping per il rumore, laser rossi per i gate, colore unico per l’allerta. Blocchi di memoria come copertura, flussi di dati per nascondersi. %%cosa indica “sali qui”, “pericolo”, “interagisci”%%

## Generazione procedurale

> [!guida] Se serve
> Cosa è generato, cosa è fatto a mano e come eviti livelli impossibili.

- **Elementi generati:** solo la posizione dell’uscita vera nella stanza di quarantena
- **Regole e vincoli:** una sola uscita vera tra più varchi
- **Seed:** %%condivisibile o no%%
