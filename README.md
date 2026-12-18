# Berry

Berry è un **assistente vocale in italiano per Windows 11 x64**. Premi **Ctrl + Alt + B** e una piccola mascotte appare al centro del bordo superiore dello schermo. Mentre parli, leggi la trascrizione accanto al suo volto. Quando hai finito, Berry risponde e si ritira dal desktop.

**[Scarica Berry 1.0.0 per Windows x64](https://github.com/Ema10ber/Berry/releases/download/v1.0.0/Berry-1.0.0-Windows-x64.zip)** · [Note di rilascio](https://github.com/Ema10ber/Berry/releases/tag/v1.0.0) · [SHA-256](https://github.com/Ema10ber/Berry/releases/download/v1.0.0/SHA256SUMS.txt)

**Primo avvio.** Estrai lo ZIP completo in una cartella personale e apri **Avvia-Berry.exe**. L'avviatore scarica e verifica circa 400 MB di librerie e modelli vocali. Seleziona il microfono, scegli la scorciatoia e inserisci una [chiave Gemini](https://aistudio.google.com/apikey) per le domande libere.

<p align="center"><img src="docs/images/berry.gif" width="508" alt="Berry scende nel notch e ride alla domanda Ti è piaciuta la battuta?"></p>

**Distribuzione gratuita.** La [licenza](LICENSE) richiede l'attribuzione a Ema10ber e vieta vendita e pacchetti a pagamento. Questo repository ospita guide, immagini e note di rilascio. Gli archivi automatici “Source code” di GitHub contengono solo questi materiali. Per installare Berry usa lo ZIP **Windows x64**.

[Guida completa](docs/GUIDA.md) · [Dati e privacy](PRIVACY.md) · [Risoluzione dei problemi](docs/ASSISTENZA.md) · [Novità](CHANGELOG.md)

## Una conversazione senza cambiare finestra

Prova con «Qual è la capitale del Portogallo?» e poi chiedi «E quanti abitanti ha?». Berry usa gli ultimi scambi per capire a quale città ti riferisci. Dopo la risposta, la linea verde indica per quanto tempo puoi riprendere la conversazione senza premere di nuovo i tasti.

<p align="center"><img src="docs/images/waiting.png" width="508" alt="Berry in ascolto e barra verde con il tempo rimasto"></p>

| Momento | Cosa vedi | Cosa puoi fare |
| --- | --- | --- |
| In attesa | Solo l'icona accanto all'orologio | Usa la scorciatoia configurata per aprire il notch. |
| Ascolto | Barre verdi e testo in aggiornamento | Parla e fai una pausa. Premi di nuovo la scorciatoia per terminare la frase. |
| Risposta | Occhi animati e barre azzurre | Ascolta oppure premi sul testo per interrompere. |
| Dopo la risposta | «Ti ascolto ancora…» per **3 secondi** | Inizia un'altra domanda o lascia che il notch si richiuda. |

## Cinque skill per il PC

Ogni skill si può disattivare da **Impostazioni → Skill**. I comandi diretti più comuni funzionano sul PC anche senza una chiave Gemini.

| Skill | Esempio | Come funziona |
| --- | --- | --- |
| Applicazioni | «Apri Premiere» | Cerca le app conosciute. Se usa la ricerca di Windows, mostra il risultato e attende un sì o un no. |
| Volume e sistema | «Abbassa il volume del 10%» | Regola l'audio, legge lo stato del PC o apre le impostazioni. Il blocco del PC richiede conferma. |
| Timer e promemoria | «Tra dieci minuti ricordami di fare una pausa» | Crea un promemoria locale. Chiedi «Timer attivi» per controllarlo. |
| Visione dello schermo | «Spiegami l'errore sullo schermo» | Mostra l'anteprima del monitor selezionato. Solo con il tuo consenso invia l'immagine a Gemini. |
| Ricerca Internet | «Cerca sul web le ultime notizie» | Mostra le fonti quando disponibili. Può aprire la ricerca nel browser. |

## Il volto di Berry

«Berry, fammi vedere tutte le tue espressioni» avvia **dieci pose in quindici secondi**. Puoi anche chiedere un solo gesto, per esempio «Fammi un occhiolino».

| Felice | Sorpreso |
| :---: | :---: |
| ![Berry felice](docs/images/pose-felice.png) | ![Berry sorpreso](docs/images/pose-sorpreso.png) |
| **Confuso** | **Occhiolino** |
| ![Berry confuso](docs/images/pose-confuso.png) | ![Berry fa l'occhiolino](docs/images/pose-occhiolino.png) |

Gli occhi e l'inclinazione della testa cambiano con il tono della risposta. Il movimento del guscio segue il volume della voce. Durante una risata Berry chiude gli occhi a mezzaluna.

## Configurazione e requisiti

| Componente | Scelta iniziale | Alternative e controlli |
| --- | --- | --- |
| Sistema | Windows 11 x64 | Estrai la cartella in un percorso scrivibile. Mantieni la sottocartella **build** accanto all'avviatore. |
| Microfono | Ingresso selezionato nella configurazione | Usa **Prova voce** per distinguere il microfono USB da quello della webcam. |
| Scorciatoia | **Ctrl + Alt + B** | Scegli una combinazione libera se un altro programma la usa già. |
| Trascrizione | Vosk e Whisper sul PC | Vosk produce le prime parole. Whisper rivede la frase prima dell'invio. |
| Risposte | Gemini con chiave personale | Verifica i modelli disponibili nelle impostazioni. La disponibilità dipende dal tuo account e dalla quota. |
| Sintesi vocale | Voce di Windows | ElevenLabs è facoltativo e richiede una chiave separata. |
| Avvio automatico | Configurabile | Attiva l'avvio all'accesso a Windows per tenere Berry in background. |

## Cosa ricorda e cosa invia

- **Memoria breve.** Fino a otto scambi in RAM per 15 minuti di inattività. Di' «Nuova conversazione» per ricominciare.
- **Memoria personale.** Preferenze e fatti durevoli possono essere salvati in chiaro in `memoria.txt`. Da **Impostazioni → Skill** puoi aprire il file o disattivare la memoria.
- **Servizi online.** Gemini riceve il testo delle richieste che gestisce e il contesto pertinente. Se scegli ElevenLabs, il servizio riceve il testo da leggere. Entrambi possono consumare crediti.

Leggi [come vengono trattati i dati](PRIVACY.md) prima di usare Berry con documenti riservati.

## Installazione e assistenza

1. Scarica lo ZIP dalla [release ufficiale](https://github.com/Ema10ber/Berry/releases/tag/v1.0.0) e confronta l'hash con **SHA256SUMS.txt**.
2. Estrai tutta la cartella. Avvia **Avvia-Berry.exe** e attendi la preparazione iniziale. Gli eseguibili della versione 1.0.0 non sono firmati.
3. Salva le impostazioni e prova «Fammi un occhiolino». Questo comando locale permette di verificare insieme microfono e animazione.
4. Per riaprire il menu, usa l'icona vicino all'orologio o fai clic destro sul notch.

Se il microfono non risponde o il download si interrompe, consulta la [guida ai problemi frequenti](docs/ASSISTENZA.md). Per segnalare un problema [apri una issue](https://github.com/Ema10ber/Berry/issues/new) indicando versione, passaggi e risultato atteso. Evita di allegare chiavi API, ricordi o dati personali.

## Documentazione

| Documento | Contenuto |
| --- | --- |
| [Guida a Berry](docs/GUIDA.md) | Impostazioni, comandi vocali, conferme e memoria |
| [Registro delle versioni](CHANGELOG.md) | Novità e limiti della versione 1.0.0 |
| [Privacy](PRIVACY.md) | Microfono, dati locali e servizi esterni |
| [Componenti e licenze](docs/TERZE-PARTI.md) | Qt, Vosk, Whisper e dipendenze scaricate |
| [Licenza](LICENSE) | Condizioni di attribuzione e distribuzione gratuita |

**Berry by Ema10ber** · https://github.com/Ema10ber/Berry
