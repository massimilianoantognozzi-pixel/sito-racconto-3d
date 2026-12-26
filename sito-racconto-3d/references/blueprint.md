# Il blueprint

Il blueprint è il progetto scritto del sito. Chi lo legge deve poter costruire il sito senza fare altre domande, e deve arrivare allo stesso risultato di chiunque altro lo legga.

Si scrive dopo il brainstorming, in `progetto/04-blueprint.md`, copiando le decisioni dal registro. **Si costruisce solo dopo che l'utente ha scritto che lo approva.**

## Come scriverlo

- **Preciso sui movimenti.** "La camera si avvicina" non basta. "La camera parte di fronte alla scritta, si alza e arretra finché la gru è tutta in vista" sì.
- **Un verbo per ogni azione.** Che cosa fa succedere lo scorrimento, tappa per tappa.
- **Niente "eventualmente" e "magari".** Una cosa c'è o non c'è. Se è in dubbio, va tra le domande aperte.
- **Ogni scelta una volta sola.** Se un colore o un testo compare in due punti, in uno dei due si rimanda all'altro.
- **Lunghezza giusta.** Un sito semplice sta in due pagine. Non allungare per sembrare completo.

Dopo averlo scritto, rileggilo come se dovessi costruirlo senza aver partecipato al brainstorming: dove ti verrebbe da chiedere qualcosa, manca un pezzo.

## Modello

```markdown
# Blueprint — [nome del cliente]

Stato: bozza / approvato il [data]

## 1. In una frase
Chi arriva in fondo deve pensare [...] e fare [...].

## 2. Cliente e pubblico
- Chi è il cliente: …
- A chi parla il sito: …
- Cosa frena il visitatore dal contattarlo: …

## 3. Obiettivi
1. …
2. …

## 4. Cose escluse
- …

## 5. Paletti
- Scadenza: …
- Obblighi: …
- Cosa esiste già: …
- Limiti tecnici: …

## 6. Priorità
Quando due desideri si scontrano, vince quello più in alto.
1. …
2. …
3. …
4. …

## 7. Il racconto
- Modello: processo / trasformazione / luogo
- Il filo: [una frase]
- Ordine: [da dove a dove]

## 7b. Le 8 regole principali
| Regola | Si usa? | Come vive in questo sito, oppure perché no |
|--------|---------|--------------------------------------------|
| 1. Elementi 3D | sì / no | … |
| 2. Caricamento | sì / no | … |
| 3. Parallasse | sì / no | … |
| 4. Musica | sì / no | … |
| 5. Particelle interattive | sì / no | … |
| 6. Oggetto che segue il mouse | sì / no | … |
| 7. Scia del mouse | sì / no | … |
| 8. Creatività: l'idea | sì | … |

## 8. Carattere
- Tono: [tre parole] — non deve sembrare: […]
- Colori: […] — colore che fa da filo: […]
- Stile del 3D: …
- Caratteri: …
- Luce e ambiente: …

## 9. Ingresso
- Caricamento: [cosa si vede, come avanza con la percentuale, testo]
- Porta d'ingresso: sì / no — [testo del pulsante]
- Apertura: [oggetto, titolo, riga, invito a scorrere]

## 10. Le tappe

### Tappa 1 — [nome]
- Messaggio: …
- Oggetto: …
- Azione dello scorrimento: …
- Camera: [da dove parte, dove arriva]
- Dato vivo: …
- Titolo: …
- Riga: …
- Gancio: …
- Mouse: …
- Passaggio alla tappa 2: [tipo e descrizione]

### Tappa 2 — [nome]
…

## 11. Chiusura
- Come ci si arriva, restando dentro la scena: …
- Contenuto: [numeri, servizi, altro]
- Invito finale: …
- Contatto: …

## 12. Elementi fissi
- Logo: …
- Bussola: …
- Contatto sempre raggiungibile: …
- Musica: [carattere, cosa non deve sembrare, quando parte, dove sta il comando]

## 13. Mouse e tocco
| Effetto | Dove | Sul computer | Sul telefono |
|---------|------|--------------|--------------|
| Scia e riscontro sul cursore | … | … | … |
| Oggetto che punta il visitatore | … | … | … |
| Parallasse | … | … | … |

## 14. Se il 3D non parte
[Cosa vede il visitatore]

## 15. Contenuti da chiedere al cliente
| Cosa | Per quale parte | Indispensabile |
|------|-----------------|----------------|
| … | … | sì / no |

## 16. È fatto quando
- [ ] …
- [ ] …

## 17. Ipotesi da confermare e domande aperte
| Ipotesi | Se è sbagliata, cosa cambia |
|---------|-----------------------------|
| … | … |

## 18. Regole non rispettate
[Quali regole di costruzione non si applicano in questo progetto, e perché. Se nessuna: "nessuna".]

## 19. Farsi trovare
Un solo ingresso. Ricerche (ipotesi di partenza, da rivedere con la valutazione SEO):

| Ricerca | Ruolo | Dove vive nel racconto |
|---------|-------|------------------------|
| … | Principale | Titolo della pagina, titolo principale, apertura |
| … | Secondaria | … |

- Titolo della pagina: …
- Descrizione: …
- Titolo principale: …
- Zona servita: …
- Dati dell'attività (come sulla scheda Google): nome, indirizzo, telefono, orari
- Testi di legge, unica cosa fuori dal racconto: …
- Cose da fare fuori dal sito, da riferire al cliente: …
```

## Esempio compilato: LITO Costruzioni

Questo esempio è ricavato dal sito di prova già costruito. Il marchio e i numeri sono inventati. Serve a mostrare il livello di precisione atteso, soprattutto nelle tappe.

Alcune voci non vengono dal sito di prova: la musica, il riscontro sul cursore, i numeri sul container, la chiusura dentro la scena e il modo di farsi trovare. Sono scritte come andrebbero fatte, per mostrare come si compilano.

```markdown
# Blueprint — LITO Costruzioni (prova)

## 1. In una frase
Chi arriva in fondo deve pensare "questi il cantiere lo fanno tutto loro,
dall'acciaio all'arredo" e scrivere all'ufficio tecnico.

## 3. Obiettivi
1. Far capire in un minuto che l'impresa copre tutto il lavoro con mezzi e squadre proprie.
2. Portare il visitatore al contatto dell'ufficio tecnico.

## 4. Cose escluse
- Nessun ambiente da esplorare liberamente.
- Nessuna pagina separata per i singoli servizi.

## 6. Priorità
1. Il visitatore capisce e arriva al contatto.
2. Il sito scorre bene anche su un telefono medio.
3. Il sito somiglia a un'impresa di costruzioni: solido, tecnico.
4. Lo spettacolo.

## 7. Il racconto
- Modello: processo
- Il filo: si segue il materiale, dalla trave sollevata al piano arredato.
- Ordine: da lontano a dentro, dall'inizio del lavoro alla consegna.

## 8. Carattere
- Tono: solido, tecnico, diretto — non deve sembrare: un gioco.
- Colori: grigio cemento, quasi nero, giallo cantiere — colore che fa da filo: il giallo.
- Stile del 3D: realistico semplice, luce di giorno.
- Caratteri: titoli stretti e pesanti in maiuscolo; etichette a spaziatura fissa, da strumento.

## 9. Ingresso
- Caricamento: fondo scuro, percentuale gigante gialla, barra a strisce da
  cantiere che si riempie. Testo: "Cantiere in allestimento".
- Porta d'ingresso: no.
- Apertura: la scritta LITO in lettere 3D, con la I fatta da una trave gialla
  appesa al gancio della gru. Titolo principale:
  "Impresa di costruzioni a [città]: strutture fatte per restare."
  Invito: "Scorri per sollevare la trave".

## 10. Le tappe

### Tappa 1 — La trave si alza
- Messaggio: progettiamo e solleviamo noi, con precisione.
- Oggetto: gru a torre e trave gialla.
- Azione dello scorrimento: la gru solleva la trave fuori dalla scritta.
- Camera: parte di fronte alla scritta, a livello del suolo; si alza e arretra
  finché la gru è tutta in vista.
- Dato vivo: lunghezza del cavo, quota e carico, che cambiano mentre la trave sale.
- Titolo: "Ogni trave al suo posto, al millimetro."
- Gancio: l'invito a sollevare la trave.
- Passaggio alla tappa 2: oggetto-ponte. Il giallo della trave riempie lo
  schermo e diventa il fianco di un container.

### Tappa 2 — In viaggio verso il cantiere
- Messaggio: trasportiamo noi quello che costruiamo, quindi i tempi sono certi.
- Oggetto: autoarticolato con container giallo del marchio.
- Azione dello scorrimento: il camion avanza lungo la strada.
- Camera: di fianco al camion, lo segue.
- Dato vivo: metri percorsi e giri ruota.
- Nella scena: i quattro numeri della logistica compaiono uno alla volta sul
  fianco del container mentre il camion avanza.
- Gancio: dopo l'ultimo numero il container annuncia "Prossima fermata: il cantiere."
- Passaggio alla tappa 3: attraversamento. La camera gira dietro al camion,
  i portelloni si aprono ("Apriamo i portelloni."), si entra nel container
  buio e se ne esce in città.

### Tappa 3 — Il palazzo cresce
- Messaggio: dalle fondazioni al palazzo finito, tutto in casa.
- Oggetto: un lotto recintato tra i palazzi, poi il palazzo che cresce.
- Azione dello scorrimento: passano i giorni e il palazzo sale piano per
  piano: scavo, struttura, facciata, finiture.
- Camera: vista dall'alto di tre quarti, sale insieme al palazzo.
- Dato vivo: giorno di cantiere, piani completati, fase in corso evidenziata.
- Titolo: "Dalle fondazioni allo skyline."
- Passaggio alla tappa 4: cambio di scala. La camera si avvicina alla facciata.

### Tappa 4 — Si entra
- Messaggio: consegniamo anche gli interni, chiavi in mano.
- Oggetto: la facciata, poi un piano visto da dentro.
- Azione dello scorrimento: si entra in un piano; la stanza passa da grezzo a
  impianti, a finiture, ad arredo.
- Scelta: passando sulla facciata si evidenzia un piano e con un clic si entra
  in quello. Chi continua a scorrere entra comunque in un piano prestabilito.
- Dato vivo: barra delle quattro fasi.
- Titolo: "Dal grezzo al finito."
- Passaggio alla chiusura: la camera esce dalla finestra e si ferma sul palazzo finito;
  i fatti e il contatto compaiono lì. (Nel sito di prova qui c'è una pagina classica: è da correggere.)

## 11. Chiusura
- Contenuto: quattro numeri dell'impresa, tre servizi con due righe ciascuno.
- Invito finale: "Parliamo del tuo cantiere."
- Contatto: indirizzo email dell'ufficio tecnico.

## 12. Elementi fissi
- In alto: logo a sinistra, punto del viaggio al centro, "Contatti" a destra.
- In basso: barra di avanzamento gialla.

## 13. Mouse e tocco
| Effetto | Dove | Sul computer | Sul telefono |
|---------|------|--------------|--------------|
| Riscontro sul cursore | Tutto il sito | Anello giallo con bordo scuro che pulsa a mouse fermo | Non serve |
| Scelta del piano | Tappa 4 | Passaggio del mouse e clic | Tocco sul piano |

Nota: nel sito di prova il riscontro sul cursore non c'è ancora. È la prima
cosa da aggiungere. Particelle: non si usano, perché a un'impresa di
costruzioni solida e concreta non stanno bene.

## 16. È fatto quando
- [ ] Scorrendo soltanto si arriva dal caricamento al contatto.
- [ ] Scorrendo all'indietro ogni azione torna indietro.
- [ ] Ogni tappa ha la sua azione e il suo dato vivo.
- [ ] Nessun passaggio è un taglio.
- [ ] Il viaggio finisce dentro la scena, con i fatti e il contatto.
- [ ] Il cursore si ritrova sempre.
- [ ] Senza 3D il sito mostra comunque testi e contatto.
- [ ] La pagina servita contiene già titoli e testi (nel sito di prova non è così: è il primo difetto da correggere).
- [ ] Nella chiusura è scritto che il marchio è inventato.

## 19. Farsi trovare
Un solo ingresso, all'indirizzo principale del sito.
- Principale: impresa di costruzioni + [città] (titolo, apertura).
- Secondarie: trasporti di cantiere, ristrutturazione di interni (righe del
  racconto e chiusura).
- Fuori dal racconto: solo la privacy.
```
