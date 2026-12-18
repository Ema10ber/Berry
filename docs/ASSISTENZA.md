# Installazione e risoluzione dei problemi

## Verificare il download

Scarica [Berry per Windows x64](https://github.com/Ema10ber/Berry/releases/download/v1.0.0/Berry-1.0.0-Windows-x64.zip) e [SHA256SUMS.txt](https://github.com/Ema10ber/Berry/releases/download/v1.0.0/SHA256SUMS.txt) dalla stessa release. In PowerShell, nella cartella di download, esegui `Get-FileHash .\Berry-1.0.0-Windows-x64.zip`. Confronta il valore Hash con quello nel file di controllo. Se differiscono, scarica nuovamente lo ZIP prima di avviarlo.

## Primo avvio

Estrai tutta la cartella in un percorso scrivibile. Apri **Avvia-Berry.exe** dalla radice. L'avviatore prepara le dipendenze in **.sdk**. Le versioni dei pacchetti e gli hash sono fissati per questa release. Servono Internet, spazio per gli archivi e per i file estratti, e le utilità curl e tar di Windows 11.

| Problema | Cosa verificare |
| --- | --- |
| Lo ZIP contiene solo documenti | Hai scaricato un archivio automatico di GitHub. Scegli il file con **Windows-x64** nel nome. |
| Download interrotto | Riapri Avvia-Berry.exe. Gli archivi già scaricati che superano il controllo SHA-256 vengono riutilizzati. |
| Il notch è scomparso | È il funzionamento normale in attesa. Prova **Ctrl + Alt + B** o la combinazione scelta. Per le impostazioni usa l'icona accanto all'orologio. |
| La voce è trascritta male | Seleziona il microfono corretto, controlla i permessi di Windows e prova **Prova voce**. Attendi la revisione finale della frase. |
| Gemini non risponde | Controlla la rete, ripeti la verifica dei modelli e controlla la quota della chiave. Prova un comando locale come «Fammi un occhiolino». |
| Non senti Berry | Controlla uscita audio, volume e voce italiana di Windows. Se usi ElevenLabs, verifica la chiave e i crediti. |

## Spostare o rimuovere Berry

Disattiva l'avvio automatico nelle impostazioni prima di spostare la cartella. Esci dal menu accanto all'orologio. Se vuoi conservare i ricordi, fai una copia privata di memoria.txt. Le chiavi e le impostazioni nel profilo Windows sono separate dalla cartella estratta. Consulta [Dati e privacy](../PRIVACY.md).

Per segnalare un problema indica versione di Windows, versione di Berry, passaggi riproducibili e testo dell'errore. [Apri una segnalazione](https://github.com/Ema10ber/Berry/issues/new).
