# Dal testo alla mappa concettuale interattiva

**[Apri la mappa di esempio su GitHub Pages](https://antoniorasulo89.github.io/mappe-concettuali-interattive/)**

Qui trovi un prompt da copiare per trasformare un capitolo, un PDF o un testo in una pagina web interattiva. L’esempio mostra il risultato sul tema *I diritti e i doveri dei cittadini*. Per creare la tua mappa puoi partire da qualsiasi materia.

## Prompt da copiare

Allega il materiale a un assistente che possa leggere il documento e creare una pagina HTML. Copia il testo qui sotto e sostituisci le parti tra parentesi quadre.

```text
Ti allego [il capitolo / il PDF / il testo] su [argomento]. Crea una mappa concettuale interattiva come pagina web:
- un concetto centrale, i concetti principali collegati, e per ognuno 2 o 3 sotto-concetti;
- ogni freccia ha un'etichetta che spiega il legame ("causa", "è un tipo di", "porta a");
- cliccando un nodo si apre una spiegazione di due righe con un esempio;
- un pulsante passa a una versione semplificata per DSA: meno nodi, parole chiave, carattere ad alta leggibilità, colori distinti per livello.

Usa solo i contenuti del testo allegato. Alla fine elenca i concetti del testo che hai escluso dalla mappa e perché.
```

Se alleghi un libro intero, indica il titolo del capitolo e le pagine da usare. Per esempio, per la mappa di questa repository la prima frase diventa «Ti allego il PDF di *Partecipando, seconda edizione*. Usa soltanto l’UDA 3, *I diritti e i doveri dei cittadini*, pagine 86–123 del libro».

Per usare il risultato anche offline, puoi aggiungere al prompt «Consegnami un unico file HTML che funzioni anche senza connessione». Prima di condividere la mappa, confronta le spiegazioni e gli esempi con il testo originale.

## Come provare l’esempio

Apri [la pagina su GitHub Pages](https://antoniorasulo89.github.io/mappe-concettuali-interattive/) e prova il ramo **Diritto di voto**.

1. Premi **+** per scoprire i tre sottoconcetti. Leggi ad alta voce il percorso che unisce *Diritto di voto* a *Elezioni* attraverso l’etichetta *si esercita nelle*.
2. Seleziona **Elezioni** per leggere la spiegazione, l’esempio e il riferimento alle pagine del libro.
3. Premi **Studia solo questo ramo** per isolare il percorso, oppure **Collegamenti** per scoprire perché votare è anche un dovere civico.
4. Attiva **Modalità DSA** per passare da 31 a 15 nodi, con parole chiave e colori diversi per ciascun livello.

In fondo alla pagina, **Contenuti esclusi** distingue gli argomenti trattati nelle schede da quelli omessi e spiega le scelte. **Stampa** prepara la mappa della modalità attiva in formato A4 orizzontale.

## Uso offline e fonte

Scarica [index.html](https://github.com/antoniorasulo89/mappe-concettuali-interattive/raw/refs/heads/main/index.html) e aprilo nel browser. La pagina contiene la mappa già pronta e funziona senza installazioni. Per creare una nuova mappa, usa il prompt con il tuo materiale.

L’esempio rielabora l’UDA 3 del manuale di Maria Rita Cattani, *Partecipando*, seconda edizione, Paravia, pp. 86–123. Il PDF del manuale non è incluso nella repository.

