---
tipo: capitolo
stato: In corso
responsabile: Gianluca
pitch: Se serve
scuola: Se serve
produzione: Sì
---
# Produzione e test

## Team

> [!guida] Obbligatoria
> Ogni area ha un solo nome che decide.

> [!question] Da completare
> Rimandato finché tutti non sono invitati al progetto.

| Area | Responsabile | Ore a settimana |
| --- | --- | --- |
| Game design |   |   |
| Programmazione |   |   |
| Arte |   |   |
| Audio |   |   |
| Narrativa |   |   |
| Produzione |   |   |
| Test |   |   |

## Contenuti e priorità

> [!guida] Obbligatoria
> Usa i Could come primo taglio. I Must da soli devono formare un gioco completo.

> [!tip] Proposta da validare
> I Must sono i contenuti che il pitch mette dentro la slice. Dieci Must sono tanti: scegli almeno due che potresti sacrificare.

| Funzione o contenuto | Priorità | Stima | Dipende da |
| --- | --- | --- | --- |
| Firma virale completa | Must |   | Azioni base |
| CQB e camuffamento | Must |   | Guardia |
| Armi e munizioni | Must |   | Guardia |
| Evasione | Must |   | Guardia, scanner |
| Guardia | Must |   | AI Perception |
| Scanner | Must |   | AI Perception |
| Gate di firma e switch | Must |   | Guardia |
| Livello facile | Must |   | Azioni e minacce |
| Livello avanzato | Must |   | Livello facile |
| Indicatori di firma e allerta | Must |   | Firma virale |
| Vite e quarantena | Da decidere |   | Livello base |
| Stanze super protette | Da decidere |   | Firma virale |
| Altri strati ed exploit | Won’t (per ora) |   |   |

## Milestone

> [!guida] Obbligatoria
> Ogni tappa si chiude con qualcosa di giocabile o verificabile.

> [!question] Da completare
> La timeline va aggiunta dopo la conferma del progetto. L’unica data fissata è giugno 2027.

| Tappa | Risultato atteso | Data | Stato |
| --- | --- | --- | --- |
| Concept | Pitch approvato |   | In corso |
| Prototipo | Core loop divertente senza grafica |   | Da fare |
| Vertical slice | 2 livelli, 20-40 minuti, su PC | Giugno 2027 | Da fare |

## Budget

%%Il pitch non prevede budget perché presenta solo la vertical slice.%%

> [!guida] Se serve
> Conta anche le ore non pagate: servono a capire il costo reale.

| Voce | Costo previsto | Costo reale |
| --- | --- | --- |
| Persone |   |   |
| Software e licenze |   |   |
| Asset acquistati |   |   |
| Hardware |   |   |
| Marketing |   |   |
| Pubblicazione |   |   |
| Imprevisti |   |   |

## Rischi

> [!guida] Obbligatoria
> Un rischio senza contromisura è solo una preoccupazione.

> [!question] Da completare
> Aggiungi probabilità e impatto (Basso, Medio, Alto) per capire da quale rischio partire.

| Rischio | Probabilità | Impatto | Contromisura |
| --- | --- | --- | --- |
| La firma punisce e non perdona |   |   | Si raffredda alternando le azioni o passando non visti; le stanze super protette la abbassano di molto |
| Il giocatore resta senza opzioni |   |   | L’evasione raffredda la firma; i gate hanno uno switch o un percorso alternativo |
| Il decadimento è invisibile o arbitrario |   |   | Un indicatore a schermo per ogni azione, spiegato dalla lore |
| Stealth illeggibile in uno spazio astratto |   |   | Ogni senso ha una forma visibile |
| Scope troppo ambizioso |   |   | Slice fissa: 2 livelli, 3 azioni, 3 minacce, 1 sistema |
| Le armi spostano il gioco verso l’action puro |   |   | Munizioni limitate, ogni sparo è un ping |
| Il camuffamento risolve tutto |   |   | Dura 15 secondi e i gate lo ignorano |
| La morte è frustrante |   |   | Prima del game over c’è la quarantena |
| Progressione senza scopo |   |   | Obiettivo chiaro: Kernel e payload |

## Piano di playtest

> [!guida] Obbligatoria
> Una nota per sessione nella cartella “Playtest”. Osserva senza aiutare e scrivi cosa fanno, non solo cosa dicono.

- [ ] Si capisce l’obiettivo: tempo prima della prima azione corretta
- [ ] Il loop diverte: quanti rigiocano senza invito
- [ ] Altro:

![[Schede.base#Playtest]]

## Metriche e telemetria

> [!guida] Se serve
> Raccogli solo i dati che useresti per decidere qualcosa.

- [ ] Punti di sconfitta
- [ ] Punti di abbandono
- [ ] Durata delle sessioni
- [ ] Uso di armi, oggetti e personaggi
- [ ] Ritorno dopo 1, 7 e 30 giorni
- [ ] Errori e blocchi

## Qualità e correzioni

> [!guida] Se serve
> Definisci quando un errore blocca l’uscita.

| Gravità | Definizione | Si pubblica? |
| --- | --- | --- |
| Bloccante | Impedisce di avviare o finire il gioco, o perde i salvataggi | No |
| Grave | Una funzione importante non va | No |
| Media | Fastidiosa ma aggirabile |   |
| Minore | Estetica | Sì |
