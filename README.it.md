# La strada verso l'RSI

**Josué Iñaki Pico (Aero-by-AI)** · al 1 gennaio 2027

[English](README.md) · [Português](README.pt.md) · [中文](README.zh.md) · [हिन्दी](README.hi.md) · [Español](README.es.md) · [العربية](README.ar.md) · [Hrvatski](README.hr.md) · [Български](README.bg.md) · **Italiano** · [Deutsch](README.de.md)

Un'IA ha migliorato davvero sé stessa solo quando la versione che ha creato riesce a fare una prossima modifica migliore di quella che farebbe l'originale, con lo stesso difetto da correggere e lo stesso numero di tentativi.

Questo è il traguardo che uso per l'automiglioramento ricorsivo (RSI). I miei modelli non lo hanno ancora superato. Questa pagina è la strada fatta fin qui: che cosa ho studiato, che cosa mancava, che cosa ho costruito, che cosa ho misurato e che cosa è andato storto.

Per me l'RSI è due cose insieme: **un insieme di strumenti che l'IA possa usare davvero e un insieme di regole ben definite per il processo di miglioramento.** Quando li ho cercati, gli strumenti non li ho trovati, così ho iniziato a costruirli.

[Sul metodo: sperimentazione esplorativa](#about-the-method) · [Che cosa mancava](#che-cosa-mancava) · [Il debugger](#il-debugger) · [La strada](#la-strada) · [I numeri](#i-numeri) · [Errori diventati regole](#errori-diventati-regole) · [Le 11 regole](#le-11-regole) · [Che cosa ho studiato](#che-cosa-ho-studiato) · [Oggi](#oggi)

<a id="about-the-method"></a>

## Sul metodo: sperimentazione esplorativa

Gli studi e le prove di questo repository sono fatti per *sperimentazione esplorativa*: partono da un concetto iniziale, non dalla teoria già pronta, e seguono ciò che gli esperimenti mostrano. Non si può arrivare in un posto completamente nuovo con un manuale che dice già com'è la strada e come funziona.

Per questo troverai nomi fantasiosi e analogie in mezzo a parti scientifiche, a volte per cose che hanno già un nome tecnico. Qui, per esempio, un *circuito di memoria* è una piccola modifica dei pesi che conserva una conversazione. Il nome mostra come è stata esplorata l'idea. A sostenere ogni risultato sono le misure, i controlli e i limiti scritti accanto.

## Che cosa mancava

Un'IA che lavora su sé stessa deve percorrere un ciclo: trovare un difetto, guardare dentro, cambiare qualcosa, misurare, annullare o tenere, ricordare, ricominciare. Ogni passo ha bisogno di uno strumento.

| Per migliorarsi, l'IA deve | Che cosa ho trovato | Che cosa ho costruito | A che punto è |
|---|---|---|---|
| **Vedersi al lavoro** | Buone librerie di ricerca, per un modello che caricano loro stesse | Tracce layer per layer in [live-weights](https://github.com/Aero-by-AI/live-weights) e una traccia della risposta in [Demiurge](https://github.com/Aero-by-AI/demiurge) che indica i pezzi dietro una parola | Funziona sul modello completo da 35B |
| **Cambiarsi senza riavviare** | Modificare il file, convertire, quantizzare, ricaricare tutto | Modifica dei pesi nella memoria della GPU, con il modello in esecuzione | Funziona, e ogni modifica si può annullare |
| **Fermarsi nel mezzo di un pensiero** | Debugger che eseguono il modello dentro sé stessi | Un debugger che si aggancia a un motore già in esecuzione (Gufo, compilato con la mia patch) | Fermarsi e ripartire funziona sul modello completo: 300 risposte su 300 invariate. Cambiare lo stato da fermo è stato provato su una copia ridotta a 4 layer |
| **Sapere se è migliorata** | È facile lasciare che il modello si dia il voto da solo | Un giudice fatto solo di codice, domande sigillate e controlli casuali | Funziona, e finora non ha approvato nessun miglioramento |
| **Ricordare che cosa ha tentato** | Un contesto che si riempie e si consuma | Circuiti di memoria e un quaderno che passa da un'esecuzione alla successiva | I circuiti hanno superato test brevi, e il lavoro lungo è in prova adesso. Il quaderno tra le esecuzioni è pronto, ma non è ancora stato usato con il modello vero |
| **Seguire un processo** | Ricette sparse | 16 regole per la modifica più piccola, 11 regole per l'RSI | Qwen4 ha già modificato sé stesso con le 16. Le 11 non sono provate come insieme |

## Il debugger

Supponi che l'IA abbia un'idea sui propri pesi. Nel modo consueto cambia un file, lo converte, ricarica circa 49 GB e solo allora scopre che l'idea era sbagliata. Poi, per l'idea successiva, tutto ricomincia.

Con un debugger che lavora dal vivo, l'idea entra nel modello in esecuzione, la domanda viene posta subito e la modifica esce. L'IA può sbagliare molte volte di fila con lo stesso modello ancora caricato, e nessuno deve toccare la macchina. Per questo lo considero uno degli strumenti più importanti per un automiglioramento reale e del tutto autonomo: **permette all'IA di lavorare sul modello che è in esecuzione, nel momento in cui è in esecuzione.**

<p align="center"><img src="https://raw.githubusercontent.com/Aero-by-AI/live-weights/main/docs/editor-qwen4.jpg" alt="Il pannello di live-weights con l'editor dei pesi aperto su Qwen4" width="100%"></p>

Ci sono tre iniezioni dal vivo, ognuna in un posto diverso:

1. **Nei pesi.** Un programma separato trova i tensori nella memoria della GPU (648 degli 882 di Qwen4) e ci scrive mentre il modello è caricato. Il file su disco resta com'era, e il ripristino rimette i byte originali.
2. **Nel pensiero.** Il modello si ferma dopo un layer, nel mezzo di una parola. Lo stato si può leggere e cambiare. Poi avanza di un layer, oppure prosegue con lo stesso calcolo.
3. **Nella memoria.** Una conversazione diventa una piccola modifica dei pesi. Entra, 32 simboli fissi attraversano il modello una volta, ed esce. Il modello ricorda la conversazione senza avere il testo nel contesto.

La [tabella di live-weights](https://github.com/Aero-by-AI/live-weights#readme) confronta il debugger con gli altri che ho letto, secondo tre criteri: ferma il calcolo nel mezzo di una parola, cambia lo stato da fermo e lavora su un motore separato già in esecuzione.

## La strada

**Dal 27 al 29 novembre. È cominciato dal danno.** Volevo sapere che cosa rompe la compressione in un modello, da un singolo peso fino alla risposta. Mi aspettavo di trovare il posto del danno. Non ha un posto: è sparso dappertutto. Quello che si vede è il dubbio. Su un gruppo di calcoli, controllare il 20% delle risposte su cui il modello originale era meno sicuro ha trovato il 78% dei suoi errori. Nelle versioni compresse ne ha trovato dal 39% al 68%.†

**11 dicembre. Piccolo ed economico.** Non posso competere con aziende che fanno test da milioni. Ho deciso che dieci buoni test da 10 minuti valgono più di uno solo da un'ora. In un modello piccolo, 3 matrici su 196 hanno recuperato il 18,7% di ciò che la compressione aveva tolto. Tre scelte a caso hanno recuperato il 2,7%.

**20 dicembre. Il modello sveglio.** Mi sono chiesto perché i pesi dovessero essere modificati in un file, se erano già in memoria. Quel giorno è stata scritta la prima modifica in un modello caricato. La risposta è cambiata, l'ho ripristinato, e la risposta originale è tornata identica.† live-weights è diventato pubblico il giorno dopo.

**21 e 22 dicembre. La ricerca alla cieca.** Il 21, con il giudice pronto, sono state fatte 102 prove, saltando layer o semplificando matrici, e nessuna è stata approvata.† Il 22 ho cercato l'«area della matematica» e ho spento 45 esperti che sembravano esserlo. I calcoli difficili sono rimasti a 24 su 24.† Un'abilità non abita dove si accende.

**24 dicembre. Pulse.** Il modello inventava cose su un fatto che conosceva.† Invece di cercare alla cieca, ho scritto la risposta giusta e ho seguito le due strade, quella giusta e la sua. All'inizio la ricerca partiva dal layer in cui erano più lontane, e su un caso nuovo è fallita quella stessa notte. Da allora scorre tutto il modello, parte da dove un tocco aiuta di più, si muove verso i due lati e cerca la modifica più piccola che riporta la risposta. Lo stesso giorno ho tolto «AGI» dagli obiettivi e ho tenuto l'RSI, con il traguardo in cima a questa pagina.

**25 dicembre. Il modello ha modificato sé stesso.** Ho cambiato anche modello: il precedente era già stato alterato prima di arrivare a me e poteva contaminare i risultati. Qwen4 ha ricevuto 15 regole e gli strumenti. La prima modifica che ha approvato non ha superato il mio controllo, perché modifiche casuali facevano lo stesso in 6 estrazioni su 10. Ho corretto le regole, che sono diventate 16, e ci ha riprovato. Ha scelto la domanda, ha scritto la risposta obiettivo, ha esaminato i suoi 40 layer a gruppi di quattro e ne ha cambiati quattro. Quella modifica ha battuto i controlli.

<p align="center"><img src="https://raw.githubusercontent.com/Aero-by-AI/live-weights/main/docs/self-edit-qwen4.png" alt="Qwen4 ha modificato quattro dei propri layer mentre era in esecuzione. Prima non indica il numero di morti della Grande carestia cinese. Dopo, sì" width="100%"></p>

Ha mostrato anche il limite. Con il ragionamento attivo, il modello originale conosceva già la risposta. La modifica non gli ha insegnato niente di nuovo: ha solo permesso al modello di dire, senza pensare, quello che già sapeva. E di altre 12 domande su temi censurati, due sono peggiorate.

**26 dicembre. La perdita.** Un intero ciclo di prove è andato perso e il modello ha rifiutato ogni richiesta per circa tre ore. Ho dato la colpa alla forza delle modifiche. La causa era la scrittura stessa, che superava la fine di un blocco di memoria della GPU e danneggiava il tensore memorizzato subito dopo. Una volta capito, ho potuto prevedere quale vicino sarebbe stato colpito: 146 su 146.

**27 dicembre. Insistere.** La macchina è caduta nel mezzo di un test, prima di un solo numero utile. L'ho ripetuto con delle pause ed è arrivato in fondo. Quella notte ho iniziato Demiurge, un laboratorio che esegue il modello da 35B dal disco con ogni testa e ogni esperto a portata di mano. Poi è arrivato Pulse Core, un linguaggio per scrivere circuiti che entrano nel modello e ne escono. Entrambi sono diventati pubblici il 29.

**28 dicembre. Una copia al lavoro sull'altra.** Una copia di Qwen4 ha ricevuto gli strumenti per riparare un'altra. Ha trovato un difetto reale: scrivere al contrario parole di sei lettere o più. Ha provato cinque modifiche e non ha riparato niente. Ha anche sbagliato le risposte di riferimento sugli stessi argomenti della copia che stava esaminando. La verità deve venire da fuori.

**29 dicembre. Memoria senza testo.** La conversazione trasformata in circuito ha risposto a 9 domande su 9. Un'altra versione, sempre accesa, ne ha indovinate 4. Funziona meglio quando scatta una volta e se ne va.

**31 dicembre. Le parti insieme.** Vedi [Oggi](#oggi).

† Misurato su Qwen3.8-Flash-Next, il modello precedente. Tutto il resto qui è Qwen4-35B-A3B, tranne l'11 dicembre, che è Qwen2.5-1.5B.

## I numeri

Un numero dice poco senza quello accanto, quindi ogni risultato è insieme al suo controllo.

| Domanda | Risultato | Controllo | Verdetto |
|---|---|---|---|
| Le modifiche alla cieca possono migliorare il modello?† | 0 prove approvate su 102. La migliore è passata da 269 a 285 su 512 nei tipi di domanda noti | La stessa modifica su tipi nuovi: da 297 a 296 su 384 | Fallito |
| Il modello può scegliere la propria modifica? | Dà il numero in 6 formulazioni su 12 | Originale 0 su 12, casuali 3 su 60, direzioni di altri temi 2 su 120 | Superato, un caso |
| Quella modifica ha danneggiato la sua matematica? | 130 problemi difficili su 134 | Originale 130, casuali 128, 129 e 131 | Nessuna perdita visibile, ma il test è vicino al suo massimo |
| Conta quali neuroni vengono cambiati? | 24 argomenti raccontati su 30, ruotando lo 0,09% dei neuroni nei layer da 8 a 36 | Neuroni casuali: 4, 0 e 1 | Sì, ma il criterio completo non è stato raggiunto: ha anche inventato o negato in 10 risposte, contro 3 dell'originale |
| Si può cambiare un comportamento senza toccare il resto? | Un rifiuto si è ribaltato in 19 formulazioni su 30, contro 7 prima | La parola successiva è cambiata in 108 testi su 300 senza legame | Fallito: trapela |
| Possiamo trovare i pezzi che hanno deciso una parola? | Gli 8 pezzi trovati hanno pesato più di 8 casuali in 24 testi su 24 | Toglierli ha cambiato la parola in 11 testi su 24, quelli casuali in 2 estrazioni su 120 | Superato |
| Chi riporta l'inizio di una conversazione? | 16 teste di attenzione su 160 alzano i token corretti dei fatti dal 42,1% all'85,5% | Il migliore di 3 gruppi casuali: 66,9% | Superato in lettura. In scrittura, 15 su 36 |
| Una spinta di «curiosità» risolve più enigmi? | 35 su 40 | Senza spinta 37, spinta casuale 39 | Fallito |
| Una conversazione può diventare una modifica dei pesi? | 9 su 9, con 32 posizioni invece di 117-139 | Niente 0 su 9. Circuito di un'altra conversazione 0 su 9 alla lettura, 1 nel punteggio automatico | Superato, in conversazioni brevi |
| Demiurge fa gli stessi calcoli del riferimento? | 63.326.236 valori, 0 diversi | Il riferimento è il codice per CPU di Gufo | Superato, su 24 token |

Dettagli, limiti e altri studi: [risultati tecnici](https://github.com/Aero-by-AI/live-weights/tree/main/findings) e [Qwen4 Reversed](https://github.com/Aero-by-AI/qwen4-reversed).

## Errori diventati regole

- **«0 su 3 a caso» mi ha ingannato.** La stessa domanda poi ha dato 6 su 10. Tre estrazioni non provano niente, e ora sono almeno 10.†
- **Il caso può essere un avversario debole.** Una direzione casuale ha disturbato il testo comune 3,4 volte meno di una reale. Il controllo forte è una direzione reale di un altro tema.
- **La probabilità è salita e la risposta era sbagliata.** In un caso la ricerca ha detto «giusto» per una risposta che negava il fatto. Ora si legge la risposta intera.†
- **Provavo solo senza ragionamento.** Con il ragionamento attivo, il modello lo sapeva già. Un difetto conta solo se resiste in entrambi i modi.
- **Anche il righello trema.** Cambiare l'ultimo bit o gli ultimi due in una riga di un layer cambia già la parola successiva in circa 35 testi su 300. Ora ogni effetto si confronta con questo.
- **I calcoli non misurano tutto.** Mescolare un'intera matrice nel layer 10 o nel 21 è costato meno di 4 somme su 64. Quando sono passato a testi comuni, con una matrice del layer 5, il danno era in storie, sentimenti e dialoghi, e quasi nullo in fatti e codice.
- **Riparare il caso e rovinare il vicino non è riparare.** Ora i vicini si scelgono prima della modifica.

## Le 11 regole

Il processo che qui ogni IA deve seguire, chiunque sia alla guida:

1. Trovare un difetto reale, ripetuto in varie formulazioni e con il ragionamento attivo.
2. Verificare la verità fuori dal modello, in due fonti.
3. Correggere solo ciò che il modello sa già.
4. Prima di toccare qualsiasi cosa, scrivere la risposta giusta, che cosa farebbe rinunciare e che cosa non deve peggiorare.
5. Una modifica alla volta, la più piccola che funziona.
6. Filtrare con 10 modifiche casuali di pari spinta. Approvarla solo se batte tutte le 20k − 1, k = modifiche provate.
7. Decidere leggendo le risposte a domande non usate nella ricerca.
8. Chi modifica non vede, non cambia e non giudica il test finale.
9. Tornare sempre allo stato approvato, e controllare di esserci tornati.
10. Registrare tutto, anche i fallimenti. Il ciclo successivo comincia leggendolo.
11. Chiamarlo RSI solo se il modello nuovo modifica una copia dello stesso modello meglio dell'originale.

Le regole da 3 a 7 sono nate dalle mie misure. Le altre sono ancora candidate, e la regola 1 è a metà.

## Che cosa ho studiato

**Modelli che cambiano sé stessi.** Non sono il primo a far modificare un modello da sé stesso. Questi sono i lavori con cui confronto il mio:
- [STaR](https://arxiv.org/abs/2203.14465) (2022): il modello impara dal proprio ragionamento quando la risposta si può verificare.
- [SEAL, Self-Adapting Language Models](https://arxiv.org/abs/2506.10943) (2025): il modello scrive i propri dati di addestramento.
- [Language Models Can Rewrite Their Own Weights](https://arxiv.org/abs/2611.21885) (16 novembre 2026): il modello parte da una diagnosi del proprio difetto.
- [Recursive Self-Editing](https://arxiv.org/abs/2611.29513) (22 novembre 2026): cinque generazioni di modifiche scritte dal modello.
- [Self-Improvement Memory](https://arxiv.org/abs/2611.18856) (13 novembre 2026): conservare ogni tentativo, compresi quelli falliti. Il mio quaderno tra le esecuzioni adatta questa idea, e non è ancora provato.

**Dove abita la conoscenza e come modificarla:**
- [ROME](https://arxiv.org/abs/2202.05262) e [MEMIT](https://arxiv.org/abs/2210.07229): modificare i fatti, e provare i vicini oltre al bersaglio.
- [Refusal Is Mediated by a Single Direction](https://arxiv.org/abs/2406.11717): la base della modifica che usa Pulse.
- [LASER](https://arxiv.org/abs/2312.13558): ridurre il rango di un solo layer.
- [MeZO](https://arxiv.org/abs/2305.17333): regolare per tentativi, senza retropropagazione.
- [Tuned Lens](https://arxiv.org/abs/2303.08112): leggere che cosa sa già ogni layer.

**Memoria:** [Attention Matching](https://arxiv.org/abs/2602.16284), [Latent Context Compilation](https://arxiv.org/abs/2602.21221), [Self-Keyed In-Parameter Memorization](https://arxiv.org/abs/2610.36948) e [Retrieval Head](https://arxiv.org/abs/2404.15574).

**Progetti su cui questo poggia o da cui ha imparato:** [Gufo](https://github.com/gufo-org/gufo), [llama.cpp](https://github.com/ggml-org/llama.cpp), [Project Maya](https://github.com/mw00/project-maya), [Heretic](https://github.com/p-e-w/heretic), [weights-lab](https://github.com/oumi-ai/weights-lab), [RogueLM](https://github.com/italianconcerto/roguelm), [Calmer](https://huggingface.co/Xananthium/Calmer-Qwen3.8-Flash-Next) e i modelli aperti del team Qwen.

## Oggi

Gli strumenti esistono uno per uno. Quello che sto costruendo adesso li mette in un unico ciclo, con un'IA e un giudice fatto di codice:

- L'IA riceve un obiettivo piccolo e fa un passo alla volta.
- A ogni passo sceglie una modifica in un pezzo del modello. Il programma la applica, fa le domande, confronta le risposte con quelle giuste e la annulla.
- Sei regole minime entrano come circuiti, ognuna al suo momento: inizio, ogni passo, uscita di rotta, successo, fallimento e obiettivo raggiunto.
- Il contesto viene pulito a ogni passo. Resta una nota breve, e gli argomenti che non vengono usati sbiadiscono.
- La stessa IA gira anche con tutto questo spento. Quello è il controllo.

La prima esecuzione è finita il 31 dicembre, con tre obiettivi piccoli e una sola esecuzione per parte. Con il ciclo acceso, l'IA ha chiuso 2 dei 3 obiettivi; il controllo ne ha chiuso 1. Sulle domande che non aveva mai visto, il ciclo non ha guadagnato nulla rispetto al controllo: 0 giuste contro 1, su 6, nel primo obiettivo, e lo stesso da entrambe le parti negli altri due (4 su 8 e 5 su 8). Nel terzo obiettivo il controllo ha speso i suoi 12 passi a scrivere modifiche che il programma rifiuta, e l'avviso non diceva perché, quindi parte della differenza può venire da lì. Questo ciclo non è ancora pubblico.

Che cosa resta aperto:

- Nessuna modifica ha migliorato il modello e superato anche le domande sigillate.
- Non so come riparare una risposta senza che trapeli nelle altre.
- La memoria tramite circuito non è provata in conversazioni lunghe.
- Non ho ancora potuto verificare se un mio modello migliorato farebbe la prossima modifica meglio dell'originale. È la domanda che decide tutto.

## Gli strumenti

| | |
|---|---|
| [live-weights](https://github.com/Aero-by-AI/live-weights) | Modificare, debuggare e misurare un modello mentre è in esecuzione |
| [Demiurge](https://github.com/Aero-by-AI/demiurge) | Un laboratorio per l'interno di un modello: tracciare, spegnere, iniettare |
| [Pulse Core](https://github.com/Aero-by-AI/pulse-core) | Il linguaggio dei circuiti che entrano ed escono |
| [weights-mcp](https://github.com/Aero-by-AI/weights-mcp) | Permette a un'IA di leggere e confrontare i pesi da sola |
| [agent-sandbox](https://github.com/Aero-by-AI/agent-sandbox) | Una scatola chiusa dove il modello lavora sui propri pesi |
| [eval-mutation](https://github.com/Aero-by-AI/eval-mutation) | Rompe il modello apposta per vedere se il test se ne accorge |
| [Qwen4 Reversed](https://github.com/Aero-by-AI/qwen4-reversed) | La mappa del modello: ogni tensore, ogni equazione |

La documentazione della modifica che Qwen4 ha fatto a sé stesso, compreso il tentativo fallito, è in [`examples/self-edit`](https://github.com/Aero-by-AI/live-weights/tree/main/examples/self-edit).
