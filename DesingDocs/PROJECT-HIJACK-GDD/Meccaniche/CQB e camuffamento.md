---
tipo: meccanica
priorita: Must
stato: Da rivedere
responsabile: Gianluca
---
# CQB e camuffamento

**In una frase:** Metti una guardia in sleep e per qualche secondo il sistema ti crede quella guardia.

## Input
Da definire

## Regole e limiti
- Ti avvicini alle spalle senza farti vedere e colpisci
- La guardia va in sleep, tu assumi la sua firma
- Scaduta la firma torni virus
- La guardia si risveglia, fa un rapido controllo e torna alla sua mansione
- Non aumenta le guardie dello strato successivo, a meno che un’altra trovi quella in sleep
- Ogni uso riduce l’efficacia: se è bassa, alcune guardie ti riconoscono

## Valori iniziali

| Parametro | Valore | Note |
| --- | --- | --- |
| Durata dello sleep | 20 s | Da tarare in playtest |
| Durata della firma | 15 s | Da tarare in playtest |
| Costo sulla firma | -25% | Demo del pitch, da tarare |
| Soglia di riconoscimento | 40% | Demo del pitch, da tarare |

## Feedback
- **Visivo:** prendi l’aspetto della guardia; “?!” al risveglio
- **Sonoro:** quasi silenzioso
- **Vibrazione:** 

## Interazioni
- [[Firma virale]]
- [[Gate di firma]]: non inganna i gate
- [[Guardia]]

## Casi limite
- **Il CQB fallisce se la guardia ti vede?** Da definire
- **Puoi usarlo mentre sei già camuffato?** Da definire

## Pilastro che sostiene
Cambia strategia
