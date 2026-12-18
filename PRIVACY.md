# Privacy e controlli di Berry 1.0.0

## Quando è attivo il microfono?

La scorciatoia apre il notch e avvia l'ascolto. Dopo una risposta completa Berry riapre il microfono per tre secondi. Se rileva l'inizio di una frase può attendere fino a 1,3 secondi in più per riconoscere le prime parole. Quando riconosce la domanda continua ad ascoltarla. Puoi interrompere l'attesa con la scorciatoia o facendo clic sul testo. Le conferme vocali per le applicazioni hanno una finestra di ascolto dedicata.

## Dove vanno i dati?

| Dato | Destinazione | Controllo |
| --- | --- | --- |
| Audio del microfono | Vosk e Whisper lo elaborano localmente in memoria. | Seleziona il dispositivo nelle impostazioni. |
| Domanda trascritta | I comandi diretti vengono interpretati sul PC. Per le richieste affidate a Gemini viene inviato il testo, con il contesto pertinente. | Puoi disattivare separatamente le due memorie. |
| Immagini del monitor | La skill di visione mostra un'anteprima e richiede conferma prima di inviarla a Gemini. | Chiudi l'anteprima per annullare oppure disabilita la skill. |
| Testo della risposta | La voce Windows lo legge sul PC. Se scegli ElevenLabs, il testo viene inviato al servizio anche per le prove vocali. | Scegli Windows per mantenere la sintesi in locale. |
| Ricerca | Il servizio di ricerca o il browser riceve i termini cercati. | Disattiva Ricerca Internet nelle skill. |

## Cosa rimane sul PC?

- Gli ultimi otto scambi possono rimanere in RAM per 15 minuti di inattività. Per azzerarli di' «Nuova conversazione».
- La memoria personale è attiva inizialmente. Berry può scrivere preferenze e fatti durevoli in **memoria.txt**, in chiaro nella cartella dell'app. Evita di dettare segreti. Puoi aprire il file da **Impostazioni → Skill**, modificarlo o svuotarlo. Disattivare la memoria lascia intatto il contenuto esistente.
- Le chiavi salvate da Berry sono cifrate per il profilo Windows corrente tramite DPAPI. I file si chiamano **gemini.bin** ed **eleven.bin** nella cartella **%LOCALAPPDATA%\Berry**. Per rimuoverle chiudi Berry ed elimina solo il file della chiave interessata. Se hai configurato variabili d'ambiente, controlla anche quelle.
- Le preferenze e i promemoria risiedono nel profilo Windows. La cancellazione della cartella dell'app non li elimina.

Le richieste ai servizi esterni seguono le condizioni dei rispettivi fornitori. Prima di aprire una segnalazione oscura nomi, chiavi, trascrizioni e contenuti privati.
