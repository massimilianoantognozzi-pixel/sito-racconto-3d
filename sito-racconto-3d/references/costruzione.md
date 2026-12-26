# Costruzione

Si arriva qui solo con il blueprint approvato. Il blueprint dice **cosa** costruire; questo file dice **in che ordine** e con quali accorgimenti.

## Indice

1. Il piano a passi
2. Come è fatto il sito sotto il cofano
3. Mouse e tocco
4. Musica
5. Caricamento e porta d'ingresso
6. Modelli 3D e materiali
7. Leggerezza
8. Quando il 3D non parte
9. Mostrare il lavoro all'utente
10. Controlli finali

## 1. Il piano a passi

Scrivi `progetto/06-piano.md` con questi passi come lista da spuntare. Si fa un passo alla volta: alla fine di ognuno il sito funziona, lo mostri all'utente e solo dopo passi al successivo.

| Passo | Cosa si costruisce | Come si capisce che è riuscito |
|-------|--------------------|--------------------------------|
| 1. Scheletro | La pagina del racconto, generata in anticipo dai file di `contenuti/`: testi veri di tutte le tappe, bussola, chiusura, contatto, e le basi SEO di `seo.md`. Nessun 3D. | Guardando il sorgente della pagina servita si leggono titoli e testi, e si scorre fino al contatto. All'utente si mostra dicendo che è la base sotto la scena, non l'aspetto del sito |
| 2. Sagome | La scena con forme grezze (scatole, cilindri) al posto degli oggetti; il percorso della camera fino alla chiusura compresa; le azioni legate allo scorrimento | Scorrendo, il racconto si capisce già, anche con le scatole grigie |
| 3. Oggetti | Le forme grezze diventano gli oggetti veri, uno per volta | Ogni oggetto si riconosce in un secondo |
| 4. Passaggi | I collegamenti tra le tappe, particelle comprese se il blueprint le prevede | Nessun taglio dall'inizio alla fine |
| 5. Mouse | Scia e riscontro sul cursore, oggetto che punta il visitatore, parallasse | Il cursore si ritrova sempre |
| 6. Ingresso e musica | Caricamento a tema, porta d'ingresso se prevista, musica scelta all'ascolto e il suo comando | Parte col primo gesto, si spegne, e passa da una pagina all'altra senza interrompersi |
| 7. Telefono | Adattamento al tocco e agli schermi stretti | Su un telefono si arriva in fondo senza intoppi |
| 8. Tenuta | Versione senza 3D, leggerezza, controlli finali | Tutta la lista "È fatto quando" del blueprint è spuntata |

**Perché le sagome prima degli oggetti.** Il passo 2 è quello che conta di più. Con le forme grezze si vede subito se il racconto funziona, se i tempi sono giusti, se un passaggio non regge. Cambiare idea a questo punto costa pochi minuti; cambiarla dopo aver fatto i modelli costa giorni. Mostra sempre le sagome all'utente prima di proseguire.

Se a metà costruzione emerge qualcosa che il blueprint non prevede, fermati: aggiorna il blueprint, fallo confermare e poi riprendi. Il blueprint resta sempre la versione vera.

## 2. Come è fatto il sito sotto il cofano

L'impostazione che segue è il punto di partenza. Se il progetto ha già i suoi strumenti, usa quelli.

- **Strumenti di partenza:** una pagina generata in anticipo (vedi `seo.md`, "Come si costruisce"), Three.js per il 3D e una libreria che lega le animazioni allo scorrimento (per esempio GSAP con ScrollTrigger). Mai un programma che scrive i testi nel browser dopo il caricamento: è l'errore del sito di prova LITO.
- **Due strati.** Lo strato dei contenuti è la pagina con i testi veri, già scritta quando arriva. Lo strato della scena è una tela 3D fissa a tutto schermo che si accende dopo, dietro ai testi. I testi non si disegnano mai nella tela, e la scena legge dalle sezioni della pagina a che punto si è.
- **Un solo avanzamento.** La posizione di scorrimento diventa un numero da 0 a 1. Tutto il sito è funzione di quel numero: camera, oggetti, dati vivi, bussola.
- **Legato alla posizione, non al tempo.** Ogni animazione dipende da dove si è arrivati scorrendo, non da quanti secondi sono passati. Così scorrendo all'indietro tutto torna indietro da solo.
- **Una tappa, un intervallo.** Ogni tappa possiede un tratto dell'avanzamento (per esempio da 0,20 a 0,45) e riceve il suo avanzamento locale da 0 a 1. Tieni le tappe in file o blocchi separati, uno per tappa, con lo stesso schema.
- **La camera segue una linea.** Il percorso della camera è una curva che attraversa tutti i punti chiave; l'avanzamento dice in che punto della curva si trova. Anche il punto verso cui guarda si sposta in modo continuo.
- **I dati vivi** sono testo della pagina aggiornato dall'avanzamento, non parte della scena.
- **Lunghezza dello scorrimento.** Ogni tappa deve durare abbastanza da godersi l'azione ma non tanto da annoiare. Si regola guardando le sagome con l'utente.

## 3. Mouse e tocco

- **Posizione del cursore.** Tieni la posizione in un punto solo, in misura relativa allo schermo, e falla leggere a tutti gli effetti.
- **Riscontro sul cursore.** È un elemento leggero sopra la scena. Nella versione a mouse fermo: compare dopo circa un secondo di immobilità, pulsa piano, sparisce al primo movimento. Nella versione in movimento: una traccia breve che si dissolve. Controlla che si veda su ogni sfondo del sito, comprese le zone del colore del marchio.
- **Oggetto che punta il visitatore.** L'oggetto ruota verso il punto sotto il cursore con un leggero ritardo, così sembra vivo e non incollato.
- **Parallasse.** Un piccolo spostamento della vista legato al cursore. Lasciala reagire in modo naturale.
- **Sul telefono.** Non c'è il passaggio del mouse. L'oggetto che punta segue il dito mentre tocca; la scia, se c'è, segue il dito; ogni scelta fatta col passaggio del mouse deve funzionare con un tocco. Segui la tabella "Mouse e tocco" del blueprint.

## 4. Musica

**Scegliere il brano**
- Si sceglie ascoltando, non dalle descrizioni. Prepara una pagina con quattro o cinque brani pronti da avviare, a volume basso, e chiedi quale lascerebbe acceso. Non pretendere un linguaggio da musicista.
- Chiedi prima il carattere: che musica metterebbe nel suo locale o a casa, e cosa non vuole sentire.
- Solo brani con licenza che permette l'uso commerciale, verificata sulla pagina del singolo brano e annotata in `progetto/crediti.md`.
- Misura quanto dura una visita. Se il brano è più corto, usane due che si alternano, invece di uno che ricomincia sempre. Il cambio può seguire un momento forte del racconto, una volta sola.

**Costruirla**
- Parte col primo gesto: il clic sulla porta d'ingresso o, per chi entra da una pagina interna, il primo clic. Il clic dentro un modulo non conta.
- Non si interrompe fra le pagine: vive accanto alla scena, che resta accesa. Dove la scena non c'è e le pagine si ricaricano, la musica non si offre.
- Il comando è un'icona piccola, sempre visibile, che si muove quando la musica suona e sta ferma quando è spenta. Il volume si apre passandoci sopra. Volume a zero vuol dire spenta, da uno in su accesa. Sul telefono basta l'icona.
- Tace quando la pagina è nascosta e riprende quando si torna.
- Passaggio fra i brani con una dissolvenza di qualche secondo, e brani portati alla stessa intensità.
- Compressa (circa 96 kbps) e scaricata solo quando parte: non deve pesare sull'apertura della pagina.
- Sul telefono il volume si regola col nodo audio, non con la proprietà dell'elemento, che su iPhone non funziona. Va provata su un iPhone vero.

**Rumori, pochi e sotto la musica**
- Si fanno ascoltare sempre insieme alla musica, mai da soli: un rumore che da solo infastidisce, sotto il brano può andare bene. Non toglierli né aggiungerli senza chiedere.
- Niente che batta o bussi: si mischia con la cassa del brano. Meglio fruscii, soffi, campanelle.
- Mai legati agli scatti della rotella. Ogni rumore breve parte una volta per visita alla pagina, solo andando avanti; tornando su non si ripete. Anche un fruscio continuo legato allo scorrimento stanca: meglio legarlo al mouse, o al punto del racconto (comincia e finisce con la scena, e continua se ci si ferma).
- Nello stesso punto al massimo due, e distinti.
- Si accendono, si spengono e si regolano con la musica, dallo stesso comando.
- Il livello si misura rispetto al brano: troppo bassi non si sentono neanche al massimo.
- Si possono calcolare sul momento (nessun file, nessuna licenza) se sono leggeri; se uno suona finto, si cerca una registrazione vera con licenza in regola.

## 5. Caricamento e porta d'ingresso

- La percentuale è quella vera del caricamento dei materiali e muove l'animazione a tema.
- Prima si carica ciò che serve all'apertura; il resto può arrivare mentre il visitatore guarda la prima tappa.
- Se c'è la porta d'ingresso, il pulsante compare a caricamento finito.

## 6. Modelli 3D e materiali

- **Chiedi prima cosa c'è.** L'utente può preparare modelli propri: se li fa lui, concorda forma, dimensione e formato del file prima che inizi.
- **Altrimenti costruisci semplice.** Molti oggetti si fanno bene con forme elementari messe insieme.
- **Modelli presi da altri:** solo con una licenza che permette l'uso per un cliente. Tieni in `progetto/crediti.md` l'elenco di ogni modello, immagine, carattere e suono con autore, provenienza e licenza, e riporta nella chiusura i crediti che la licenza richiede.
- **Stile coerente.** Tutti gli oggetti devono sembrare dello stesso mondo: stessa luce, stesso livello di dettaglio.

## 7. Leggerezza

La priorità di norma dice che il sito deve scorrere bene anche su un telefono medio. In pratica:

- modelli con pochi dettagli e file compressi;
- immagini e superfici piccole, grandi solo dove si vedono da vicino;
- particelle in numero ridotto sul telefono;
- si disegna solo ciò che è in vista: una tappa lontana non lavora;
- quando la scheda non è in primo piano, la scena si ferma;
- se chi visita ha chiesto al proprio dispositivo meno animazioni, i movimenti si riducono.

Se un effetto previsto dal blueprint rende il sito lento, dillo all'utente con due alternative più leggere: la priorità decide.

## 8. Quando il 3D non parte

Alcuni dispositivi e browser non mostrano la grafica 3D. In quel caso il sito non deve restare vuoto.

- All'avvio controlla se il 3D è disponibile.
- Se non lo è, mostra il racconto in forma semplice: le stesse sezioni con i testi, un'immagine per tappa, la chiusura e il contatto.
- Questa forma semplice è lo scheletro del passo 1: per questo si costruisce per primo e non si butta.

## 9. Mostrare il lavoro all'utente

- Alla fine di ogni passo avvia il sito e fallo vedere: indica l'indirizzo locale e cosa guardare.
- Se hai un browser a disposizione, percorri tu stesso il sito e controlla prima di chiamare l'utente. Tieni presente che alcuni browser automatici non mostrano il 3D: se vedi una pagina vuota, verifica che sia un limite del tuo browser e non del sito, e chiedi all'utente di guardare lui.
- Chiedi un parere su una cosa per volta: "il sollevamento dura il giusto?" funziona meglio di "ti piace?".
- Quando l'utente descrive un difetto a parole, ripeti cosa hai capito prima di correggere.

## 10. Controlli finali

Prima di dire che il sito è finito:

- [ ] Tutta la lista "È fatto quando" del blueprint è spuntata.
- [ ] Le regole principali che il blueprint ha scelto ci sono tutte e si vedono provando il sito.
- [ ] Ogni regola di `regole-costruzione.md` è rispettata, oppure è tra le "regole non rispettate" del blueprint con il motivo.
- [ ] Scorrendo soltanto si va dal caricamento al contatto; scorrendo all'indietro tutto torna indietro.
- [ ] Nessun passaggio è un taglio.
- [ ] Il viaggio finisce dentro la scena: fatti, servizi e contatto compaiono lì, senza passare a una pagina classica.
- [ ] Il cursore si ritrova in ogni scena.
- [ ] La musica parte col primo gesto, si spegne e si regola, e non si interrompe passando da una pagina all'altra.
- [ ] Il comando della musica dice sempre la verità: si muove solo se si sente qualcosa.
- [ ] Il cliente ha scelto la musica ascoltandola, e ha giudicato i rumori insieme a lei.
- [ ] Facendo su e giù con la rotella nessun rumore si ripete.
- [ ] Su un telefono si arriva in fondo e il contatto si può toccare.
- [ ] Senza 3D compaiono comunque testi e contatto.
- [ ] Non resta nessun segnaposto, nessun dato inventato, nessuna ipotesi aperta.
- [ ] I crediti dei materiali sono in `progetto/crediti.md` e, dove serve, nella chiusura.
- [ ] Privacy, dati di legge e contatti sono quelli forniti dal cliente.
- [ ] Tutti i controlli di `seo.md`, "Controlli prima di pubblicare", sono superati.
