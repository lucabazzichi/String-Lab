STRINGLAB 1.4.1 — FIREBASE GIÀ CONFIGURATO

ATTENZIONE: per aggiornare il sito, prima esporta un backup JSON dalle Impostazioni.
1. Estrai questo ZIP.
2. Carica i file contenuti nella cartella estratta nella radice di String-Lab su GitHub.
   Sostituisci i file esistenti senza cancellare i dati dei siti web di Safari.
3. In Firebase: Authentication > Settings > Authorized domains, aggiungi lucabazzichi.github.io.
4. Attendi che GitHub Pages pubblichi i nuovi file e apri il solito indirizzo.
5. Sul Mac con l'archivio completo, Impostazioni > Sincronizzazione Firebase.
   Accedi con l'email e la password dell'utente creato in Firebase Authentication.
   Scegli Carica archivio locale e attendi Sincronizzato.
6. Sul secondo dispositivo, apri lo stesso sito e accedi con lo stesso account.
   Scegli Usa archivio cloud e verifica che compaiano strumenti, corde e cronologia.

Non serve incollare la configurazione Firebase: è già inclusa nel codice Client.
I dati e le password non sono nel repository GitHub. I dati sono accessibili
soltanto al tuo utente Firebase, se hai pubblicato correttamente le regole personalizzate.
Il file database.rules.json contiene il modello delle regole, non sostituisce quelle
personalizzate che hai già pubblicato nella console.

Le modifiche successive sono sincronizzate quando sei online. Se l'app è aperta
ma la rete non è disponibile, le modifiche sono conservate localmente.
Se due dispositivi cambiano l'archivio prima di aver ricevuto la modifica dell'altro,
il programma segnala un conflitto e conserva entrambe le versioni. Esporta i backup
e scegli esplicitamente quale usare. Non esiste una fusione automatica dei conflitti.
Il limite totale dell'archivio locale dipende da Safari; le singole foto rimangono
limitate a 1,5 MiB e vengono ottimizzate. I backup JSON restano consigliati.
