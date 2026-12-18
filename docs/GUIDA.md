# Guida a Berry 1.0.0

Apri **Avvia-Berry.exe**. Il menu compare al primo avvio e ricompare se chiudi senza salvare. Per riaprirlo clicca sull'icona di Berry vicino all'orologio o fai clic destro sul notch quando è visibile. Per uscire usa Esci da Berry nel menu.

## Configurazione

Per avviare Berry al login del tuo account Windows, seleziona **Avvia Berry in background all’accesso a Windows** e premi **Salva e chiudi**. Per disattivarlo togli la spunta e salva. La voce BerryAssistant in HKCU\Software\Microsoft\Windows\CurrentVersion\Run richiama build\BerryStartup.exe. Il notch rimane nascosto fino alla scorciatoia. Se sposti il progetto, ricompilalo e riattiva l’opzione dal nuovo percorso.

- Seleziona un ingresso. Se Berry trova un TONOR lo propone al primo avvio. Il pulsante Aggiorna rilegge l'elenco. Prova voce mostra livello e testo senza inviare dati a Gemini. Un dispositivo scelto viene identificato tramite il suo ID Windows, quando disponibile. Con Predefinito di Windows segui invece le impostazioni del sistema.
- Premi una combinazione nel campo della scorciatoia. Usa Ctrl o Alt e una lettera o cifra, eventualmente anche Maiusc o Windows. La combinazione iniziale è Ctrl+Alt+B. Se Windows la rifiuta, provane un'altra. La scorciatoia è attiva solo a menu chiuso.
- Incolla la chiave di https://aistudio.google.com/apikey nel campo protetto. Berry interroga il catalogo Google e invia una breve domanda per ogni modello Gemini candidato alla generazione di testo. Le prove possono consumare quota e generare costi. La verifica si ferma se riceve HTTP 429. Sono selezionabili solo i modelli da cui è arrivata una risposta testuale. Salva e chiudi interrompe le prove residue. Per cambiare modello in seguito riapri e premi Verifica. Puoi salvare senza chiave e trascrivere localmente.
- Berry conserva la chiave cifrata con DPAPI per l'utente corrente in %LOCALAPPDATA%\Berry\gemini.bin. Per rimuoverla elimina quel file. In sua assenza vengono lette GEMINI_API_KEY e GOOGLE_API_KEY. Il modello salvato ha precedenza su BERRY_MODEL. Le preferenze sono in HKEY_CURRENT_USER\Software\Berry\Assistant.

## Uso

Berry si avvia in background. La scorciatoia globale apre il notch e avvia l'ascolto. Le barre verdi indicano che il microfono è attivo. Parla in italiano e fai una pausa per inviare la domanda, oppure premi di nuovo per finire. Il limite è 45 secondi con 10 secondi di attesa iniziale senza parole. Durante la richiesta o la risposta un clic sul testo interrompe l'operazione. Clic su Berry per l'occhiolino, pressione lunga sulla mascotte per la voce di prova.

Dopo una risposta completa Berry riapre il microfono selezionato per tre secondi. La linea verde mostra il tempo rimasto. Puoi proseguire senza premere la scorciatoia. Se inizi a parlare alla fine, Berry concede al riconoscitore fino a 1,3 secondi aggiuntivi per confermare le prime parole. In silenzio il notch si richiude. Durante l'attesa, la scorciatoia o un clic sul testo chiude l'ascolto. Le prove vocali e le risposte interrotte non riaprono il microfono.

Gemini suggerisce un tono per ogni risposta. Berry rimuove l'etichetta prima della lettura e della memorizzazione, anima il viso e modula intonazione e velocità della voce Windows o ElevenLabs. Il tono può essere neutro, felice, sorpreso, triste o confuso. Le risate hanno un'animazione dedicata.

Vosk mostra le parole provvisorie. Whisper Base rivede a intervalli la trascrizione provvisoria. Whisper Small multilingue rilegge la frase in locale alla fine, con un breve ritardo. Se non è disponibile rimane il risultato Vosk. Berry non salva l'audio. Invia via HTTPS il testo finale a Gemini con un'istruzione per rispondere in italiano. La memoria a breve termine può aggiungere gli scambi recenti. SAPI genera la voce in memoria. L'animazione segue il livello di riproduzione.

## Voce di Berry

Clic destro sul notch → Voce di Berry. Windows è la scelta iniziale. Per ElevenLabs scegli Voce online, inserisci una chiave ElevenLabs con lettura delle voci e sintesi vocale e premi Carica voci. Una chiave Gemini non funziona per questo servizio. Puoi usare anche ELEVENLABS_API_KEY se non hai una chiave locale salvata.

Ascolta genera una prova in italiano. Salva voce conferma la scelta separatamente dalle impostazioni generali. La chiave viene cifrata per il profilo Windows in %LOCALAPPDATA%\Berry\eleven.bin. Per disattivare il servizio seleziona Windows e salva. Per eliminare la chiave rimuovi il file e la variabile, se presente.

Multilingual v2 privilegia l’espressività. Flash v2.5 riduce i tempi di sintesi. Il testo delle risposte e delle prove online viene inviato a ElevenLabs e può consumare crediti. Il microfono resta locale. In caso di errore di sintesi, le risposte passano alla voce Windows e le anteprime mostrano un errore. L’audio PCM mono a 24 kHz rimane in memoria e pilota l’animazione.


## Skill

Apri Impostazioni dall’icona di Berry, scegli Skill, cambia le caselle e premi Salva skill. Le cinque skill sono abilitate inizialmente. La scelta vale subito ed è indipendente dal pulsante Salva e chiudi del menu principale.

| Skill | Esempi e funzionamento |
| --- | --- |
| Applicazioni | «Apri Spotify», «Chiudi il Blocco note». La chiusura richiede conferma, riguarda una finestra e non forza la terminazione del processo. |
| Volume e sistema | «Volume al 30%», «Abbassa il volume del 10%», «Riattiva audio», «Stato del PC», «Apri le impostazioni di Windows», «Blocca il PC». Il blocco richiede conferma. Lo stato include la RAM, il disco di sistema e la batteria se presente. |
| Timer e promemoria | «Timer di cinque minuti», «Tra dieci minuti ricordami di fare una pausa», «Timer attivi», «Annulla il timer numero 2». Gemini può interpretare anche «Ricordami alle 18 di chiamare Luca». Il primo orario utile è oggi o domani. |
| Visione dello schermo | «Spiegami l’errore che vedi sullo schermo». Berry mostra l’anteprima del monitor che contiene il puntatore. Solo dopo conferma invia a Gemini una singola immagine JPEG in memoria, inclusi eventuali dati visibili. |
| Ricerca Internet | «Cerca sul web le ultime notizie» richiede una risposta con fonti. Doppio clic sulla fonte per visitarla. «Cerca su Google ...» e «Cerca su YouTube ...» aprono direttamente il browser. Se la ricerca assistita non è supportata, non ha fonti o raggiunge la quota, Berry può aprire Google nel browser. |

Comandi locali e chiamate Gemini usano lo stesso controllo dei permessi. Le app con comandi rapidi comprendono Blocco note, Calcolatrice, Paint, Esplora file, Gestione attività, Chrome, Edge, Firefox, Visual Studio Code, Discord, Spotify, Steam, Word, Excel, PowerPoint, VLC, Telegram, WhatsApp, Blender e OBS Studio. Servono un’installazione riconoscibile o un collegamento nel menu Start. Non vengono eseguiti percorsi e comandi di shell forniti dal modello.

I comandi diretti più comuni funzionano senza Gemini. Le frasi libere richiedono un modello con chiamate di funzione. Il servizio di sintesi scelto resta attivo anche per i comandi locali. Con ElevenLabs il testo della risposta può uscire dal PC. Per tenere locale la lettura scegli Windows. Le domande sullo schermo e le ricerche assistite sono gestite separatamente dalle azioni sul computer.

I promemoria sono memorizzati nel profilo Windows, fino a 50 elementi e 30 giorni. L’avviso utilizza il suono e le notifiche di Windows. Se Berry è chiuso o la skill è disattivata, gli avvisi scaduti sono recuperati alla riapertura o riattivazione. Berry non riattiva il PC dalla sospensione.




## Ricerca app e conferma vocale

In Impostazioni → Skill, abilita Applicazioni e Ricerca app in Windows e avvio come amministratore. La seconda casella è attiva inizialmente. Le app rapide mantengono il comportamento precedente per un avvio normale.

1. Premi la scorciatoia e pronuncia «Apri Premiere» o «Apri Premiere come amministratore».
2. Berry cerca il nome nel menu Start e in AppsFolder. Se trova una corrispondenza, mostra una scheda con il nome e la destinazione. Apre anche Win+S e scrive il nome nella ricerca se riconosce la finestra di Windows in primo piano. Windows può inviare la ricerca ai suoi servizi secondo le impostazioni del sistema.
3. Controlla la scheda di Berry, che determina cosa viene avviato anche se i risultati di Windows cambiano. Alla fine della domanda, quando compare “Ti ascolto”, rispondi «sì», «confermo» o «no». Non occorre premere nuovamente la scorciatoia. Anche i pulsanti della scheda funzionano. Silenzio, risposta non riconosciuta o nuova pressione della scorciatoia annullano l’operazione.
4. Per la richiesta di privilegi elevati, conferma anche la richiesta di Windows se appare. Questa modalità usa il verbo runas per eseguibili locali identificati, senza parametri. Alcune app dello Store, collegamenti con argomenti e programmi portatili non registrati non sono gestibili in questa modalità. La ricerca estesa riguarda l’apertura. La chiusura resta limitata all’elenco delle app rapide.

La risposta breve è riconosciuta localmente con un vocabolario separato. Le correzioni parziali durante la dettatura non attivano comandi. L’app usa un filtro per il rumore a bassa frequenza e regola il guadagno prima della trascrizione.

## Il volto di Berry

«Berry, fammi vedere tutte le tue espressioni facciali» avvia una sequenza silenziosa di dieci pose nel notch. Ogni posa resta visibile per circa un secondo e mezzo, con nome e numero. Puoi anche dire «Mostrami la faccia sorpresa», «Fammi un occhiolino» o «Sbatti gli occhi». La scorciatoia o un clic sul testo interrompe la sequenza. Alla fine Berry torna in ascolto per tre secondi.

Le formule dirette vengono riconosciute localmente. Gemini può interpretare altre formulazioni e descrivere l'aspetto della mascotte.

## Memoria a breve termine

Berry mantiene in RAM fino a otto scambi recenti, anche tra attivazioni diverse della scorciatoia. Puoi chiedere «Qual è la capitale del Portogallo?» e poi «Quanti abitanti ha?». Il contesto testuale accompagna le normali domande a Gemini e può includere risposte su ricerche e schermate. La cronologia non contiene audio o immagini e non viene scritta in memoria.txt. I filtri per i dati sensibili sono parziali.

Dopo 15 minuti senza nuovi scambi memorizzati o alla chiusura di Berry, il contesto si svuota. Puoi dire «Nuova conversazione» o «Cambiamo argomento», oppure scegliere Impostazioni → Skill → Azzera adesso. Nello stesso pannello puoi disattivare la memoria a breve termine e salvare. I ricordi permanenti restano separati. Anche una richiesta di cancellazione di un ricordo svuota il contesto temporaneo.



## Memoria personale

Berry crea memoria.txt nella cartella da cui viene avviato. La memoria è attiva inizialmente. Da Impostazioni → Skill puoi aprire il file o togliere la spunta a Memoria automatica e salvare. La disattivazione sospende lettura e scrittura senza cancellare i dati.

- «Mi chiamo Andrea», «Vivo a Torino», «Preferisco risposte brevi» aggiornano le rispettive voci.
- «Ricordati che il mio colore preferito è verde» registra un fatto specifico.
- «Come mi chiamo?» o «Cosa ricordi di me?» richiamano dati locali. Il riepilogo legge al massimo gli ultimi cinque ricordi.
- «Dimentica la mia città» o «Dimentica il mio colore preferito» rimuovono una voce se la ricerca è univoca. Puoi anche modificare direttamente il file in UTF-8 mantenendo una voce per riga. Per svuotarlo elimina il contenuto e salva il file.

Berry salva il file in chiaro sul PC. Non è un archivio delle conversazioni. Le regole locali riconoscono alcuni tipi di informazione stabile. Per altre affermazioni Gemini può proporre una frase presente nella trascrizione. Berry controlla che il testo sia effettivamente contenuto nella frase corrente e applica filtri per informazioni temporanee e sensibili. Questi filtri possono sbagliare. Evita di dettare segreti.

Fino a otto ricordi selezionati per pertinenza possono accompagnare una normale richiesta a Gemini, comprese le preferenze di risposta. Se scegli ElevenLabs anche il testo letto ad alta voce viene inviato al servizio di sintesi. La memoria non viene allegata direttamente alle analisi delle schermate o alle richieste di ricerca.
