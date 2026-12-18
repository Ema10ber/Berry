# Componenti di terze parti

Il pacchetto contiene gli eseguibili originali di Berry. Il motore [whisper.cpp 1.7.6](https://github.com/ggml-org/whisper.cpp/tree/v1.7.6) è collegato staticamente e distribuito con la [licenza MIT](whisper-LICENSE.txt).

Al primo avvio Avvia-Berry.exe scarica direttamente dai distributori i componenti necessari. I nomi e gli hash dei pacchetti di [MSYS2 UCRT64](https://repo.msys2.org/mingw/ucrt64/) si trovano nel [manifest delle dipendenze](runtime.sha256). Le librerie Qt sono caricate dinamicamente. Per le condizioni dei componenti scaricati consulta i file in .sdk/ucrt64/share/licenses e le pagine dei rispettivi progetti.

- [Qt 6](https://www.qt.io/licensing/open-source-lgpl-obligations)
- [Vosk API](https://github.com/alphacep/vosk-api) e [modello italiano small 0.22](https://alphacephei.com/vosk/models)
- [Modelli Whisper Base e Small quantizzati](https://huggingface.co/ggerganov/whisper.cpp)

Gemini ed ElevenLabs sono servizi esterni. L’utente utilizza le proprie chiavi API e i rispettivi piani.
