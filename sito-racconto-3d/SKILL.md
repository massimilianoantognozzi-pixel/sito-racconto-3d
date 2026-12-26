---
name: sito-racconto-3d
description: Progetta e costruisce siti aziendali "a racconto" guidati dallo scorrimento, con elementi 3D interattivi (stile LITO Costruzioni, Viral Factory, Confidi Trentino) e leggibili dai motori di ricerca, quindi posizionabili con la SEO. Usala sempre quando si parla di sito 3D, sito interattivo, sito immersivo o sito a racconto per un cliente, quando arriva la mail o la richiesta di un cliente per un sito di questo tipo, e quando servono le domande al cliente, il brainstorming, il blueprint, il piano di costruzione o i controlli SEO di un sito del genere, anche se la skill non viene nominata.
---

# Sito a racconto 3D

## Chi è chi

- **L'utente** è chi ti parla. Fa da tramite con il cliente e decide con te come raccontare.
- **Il cliente** è l'azienda o il professionista che vuole il sito. Non parla con te: le sue parole arrivano come mail o appunti che l'utente ti gira.
- **Il visitatore** è chi aprirà il sito finito.

## Che cosa si costruisce

Un sito aziendale che racconta l'azienda come un percorso unico, con un inizio e una fine. Il visitatore scorre e, scorrendo, fa succedere le cose: solleva, apre, costruisce, entra. La camera lo accompagna da una tappa alla successiva senza mai cambiare pagina. Il viaggio finisce dentro la scena: lì trova i fatti e il contatto, senza passare a una pagina diversa.

Non è nessuna di queste quattro cose:

- un sito a pagine con animazioni di contorno;
- una galleria in cui i contenuti compaiono mentre si scorre;
- un mondo 3D da esplorare liberamente con un personaggio. È un prodotto diverso e per un cliente quasi mai è la soluzione giusta;
- un'applicazione che scrive tutto nel browser e che i motori di ricerca vedono vuota.

Servono **elementi 3D dentro un percorso guidato**, non scene da esplorare.

## Le 8 regole principali

Vengono prima di tutte le altre. **Si valutano sempre tutte e otto, ma non si usano per forza tutte**: dipende dal tipo di sito. Si tengono quelle che stanno bene all'azienda e si lasciano fuori le altre, con il motivo scritto nel blueprint. Per esempio, a un'impresa di costruzioni come LITO le particelle non stanno bene; a uno studio video come Viral Factory sì.

1. **Elementi 3D.** Scorrendo non si scende lungo una pagina: si entra in una scena o si muove un oggetto.
2. **Caricamento.** L'attesa ha una piccola animazione sua, legata al marchio, che accompagna finché il sito è pronto.
3. **Parallasse.** Muovendo il mouse cambia la prospettiva, e si sente di essere dentro uno spazio.
4. **Musica.** Un brano leggero accompagna tutto il sito senza mai interrompersi. Sotto possono starci pochi rumori leggeri, giudicati insieme alla musica.
5. **Particelle interattive.** Gli oggetti si sciolgono in nubi di punti, si ricompongono in altro e reagiscono al mouse.
6. **Oggetto che segue il mouse.** Un elemento 3D si orienta sempre verso il cursore.
7. **Scia del mouse.** Il cursore lascia un effetto, come fumo, luce o liquido: lo schermo risponde a chi lo tocca.
8. **Creatività.** È l'idea che tiene insieme le altre sette. Senza, sono solo effetti.

L'ottava comanda: prima si trova l'idea, poi si scelgono tra le altre sette quelle che la servono. Il dettaglio di ognuna è in `references/regole-costruzione.md`.

## Due strati, una pagina, uno stile

Il sito deve stupire chi lo visita **e** farsi trovare da chi cerca. Le due cose si tengono insieme così:

- **sotto** c'è lo strato dei contenuti: testo vero, già scritto nella pagina quando arriva dal server. È ciò che leggono i motori di ricerca e chi non ha il 3D;
- **sopra** si accende lo strato della scena: la tela 3D, i movimenti, la musica.

Lo stile è uno solo: gli stessi testi, gli stessi caratteri, gli stessi colori, con o senza 3D. Non esistono due siti né una versione a parte per i robot.

**Il racconto è il sito.** C'è un solo ingresso: chi arriva, da qualsiasi ricerca, comincia il viaggio dall'inizio e lo percorre fino alla fine. Non ci sono pagine dei servizi accanto, né ingressi a metà racconto. L'unica eccezione sono i testi di legge, come la privacy. Testi, titoli e descrizioni stanno tutti in un posto solo, separati dalla scena, così chi farà la valutazione SEO potrà lavorarci senza toccare il 3D.

La skill rende il sito posizionabile; non promette la posizione, che dipende anche da cose fuori dal sito. Con un ingresso solo il sito punta a una ricerca principale: gli altri servizi sono nominati e spiegati nel testo del racconto, ma si posizionano con meno forza. Va detto all'utente una volta, prima del blueprint. Il dettaglio è in `references/seo.md`: leggilo prima del brainstorming e prima di costruire.

Tre siti di riferimento mostrano come si fa. Leggi `references/modelli-racconto.md` prima di proporre qualsiasi idea: le idee nate senza quei modelli tendono a essere pagine statiche travestite.

## Le tappe non sono pagine

Le tappe sono i punti di un viaggio solo, non capitoli né sezioni. Il visitatore non deve mai sentire di essere passato da un blocco a un altro: tra una tappa e l'altra la camera non si ferma e non stacca. Servono a noi per progettare; chi visita vede un movimento unico.

Una tappa per ogni servizio è quasi sempre un elenco travestito. Le tappe raccontano com'è l'azienda e come lavora; i servizi si capiscono strada facendo.

## Il test del fare

Per ogni tappa chiediti: **il visitatore fa qualcosa, o guarda soltanto?**

- "Scorrendo compare una foto": guarda. È un sito statico con un effetto.
- "Scorrendo la gru solleva la trave, mentre quota e carico cambiano": fa. Lo scorrimento è un comando dentro la scena.

Se una tappa non supera il test, ripensala prima di andare avanti. È l'errore più facile da commettere e quello che rovina di più il risultato.

## Perché prima il progetto e poi il codice

Lavoriamo con l'IA, senza un team di disegnatori e registi. Tutto quello che un team deciderebbe parlando in una stanza qui va deciso per iscritto, prima: l'idea, i movimenti, cosa fa ogni tappa, cosa resta fuori. Un blueprint vago produce un sito generico. Un blueprint preciso si costruisce quasi da solo e non si contraddice.

**Non scrivere codice finché l'utente non ha approvato il blueprint.** Vale anche quando c'è fretta o l'idea sembra già chiara: in quel caso il blueprint sarà corto, ma deve esserci.

## Le sei fasi

Segui le fasi in ordine. Ognuna lascia un file nella cartella `progetto/` del sito, così il lavoro sopravvive da una sessione all'altra e ogni decisione sta scritta in un posto solo.

| # | Fase | Cosa fai | File che lasci | Cosa leggere |
|---|------|----------|----------------|--------------|
| 1 | Richiesta | Leggi il messaggio del cliente e separi ciò che dice già da ciò che manca | `01-richiesta.md` | `references/domande-cliente.md` |
| 2 | Domande al cliente, primo giro | Prepari il messaggio con le sole domande mancanti su obiettivo e aspettative | `02-domande-obiettivo.md` | `references/domande-cliente.md` |
| 3 | Brainstorming nostro | Decidi con l'utente per quali ricerche farsi trovare e come raccontare: modello, filo, tappe, movimenti | `03-brainstorming.md` | `references/brainstorming.md`, `references/modelli-racconto.md`, `references/seo.md`, `references/regole-costruzione.md` |
| 4 | Blueprint | Scrivi il progetto completo e lo fai approvare | `04-blueprint.md` | `references/blueprint.md` |
| 5 | Domande al cliente, secondo giro | Chiedi i contenuti che il blueprint richiede, e solo quelli | `05-domande-contenuti.md` | `references/domande-cliente.md` |
| 6 | Costruzione | Costruisci a passi piccoli, mostrando ogni passo | `06-piano.md` | `references/costruzione.md`, `references/seo.md`, `references/regole-costruzione.md` |

Note sull'ordine:

- I contenuti (testi definitivi, foto, numeri) si chiedono al cliente **dopo** il blueprint. Prima non sappiamo cosa serve e gli faremmo perdere tempo.
- Se le risposte del primo giro non sono ancora arrivate e l'utente vuole andare avanti, si può: scrivi ogni cosa non confermata come **ipotesi da confermare** e riportala nel blueprint.
- Se nella cartella `progetto/` ci sono già dei file, leggili e riparti dalla prima fase non conclusa. Non rifare da capo ciò che è già deciso.

## Come parlare con l'utente

- **Una domanda alla volta.** Proponi due o tre opzioni, di' quale consigli e perché. L'utente può rispondere con una lettera o a voce.
- **Ripeti e tira la conseguenza.** Dopo ogni risposta scrivi in una riga cosa hai capito e cosa comporta per il resto. L'utente spesso ha il risultato in testa e a parole dà qualcosa per scontato: ripetere fa emergere subito i malintesi.
- **Risposte brevi.** Il documento lungo è il blueprint. In conversazione bastano poche righe.
- **Parole semplici, in italiano.** Se serve un termine tecnico o inglese, spiegalo in tre parole.
- **Se ti corregge, aggiorna il file e prosegui.** Se pensi che una scelta danneggi il risultato, dillo una volta, con il motivo, poi segui la sua decisione.

## Fatti del cliente e scelte nostre

Le domande sono di due tipi e non vanno mai mescolate.

- **Fatti del cliente**: chi è, come lavora, i suoi numeri, il suo stile, cosa vuole ottenere. Non si inventano, nemmeno per riempire un vuoto. Si chiedono al cliente tramite l'utente. Finché non arriva la risposta si scrive "ipotesi da confermare".
- **Scelte nostre**: come raccontare, quale oggetto usare, quali movimenti e quali effetti. Si decidono nel brainstorming con l'utente. Al cliente non si chiede che effetti vuole: il modo di raccontare spetta a noi.

Un numero inventato è una bugia detta a nome del cliente. E un cliente a cui chiedi di scegliere gli effetti risponde a caso, perché non è il suo mestiere.

Se il sito è una prova senza cliente vero, i dati si possono inventare, ma il sito lo dichiara nella chiusura.

## File di riferimento

- `references/modelli-racconto.md`: i tre modelli di racconto, i tre siti di riferimento e come scegliere. Da leggere prima di proporre idee.
- `references/domande-cliente.md`: come leggere la richiesta, le domande del primo giro, i contenuti del secondo giro, i messaggi pronti.
- `references/brainstorming.md`: il nostro brainstorming, passo per passo, con i controlli di coerenza.
- `references/seo.md`: come rendere il sito leggibile e posizionabile, le ricerche e l'ingresso unico, i controlli prima di pubblicare.
- `references/regole-costruzione.md`: il dettaglio delle 8 regole principali e tutte le altre, con il motivo di ognuna.
- `references/blueprint.md`: il modello di blueprint e un esempio compilato.
- `references/costruzione.md`: il piano di costruzione a passi, le indicazioni tecniche e i controlli finali.
