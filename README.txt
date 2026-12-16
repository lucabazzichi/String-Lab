STRINGLAB 1.5.5 — SCHEDE TECNICHE, VALUTAZIONI E BACKUP CLOUD

PRIMA DELL'AGGIORNAMENTO: esporta un JSON dall'app e attendi Sincronizzato.
Solo se non hai ancora pubblicato le regole 1.5.0, aggiorna le regole in Firebase Realtime Database > Rules con il file personalizzato
Regole_Firebase_StringLab_1.5.0.json fornito separatamente in chat. Premi Publish.
Il file database.rules.json nello ZIP è solo il modello con UID segnaposto:
NON pubblicarlo senza personalizzarlo. Il progetto Web Firebase è già configurato.
Estrai lo ZIP e carica tutti i file su GitHub (radice del repository String-Lab).
Attendi la pubblicazione, ricarica su tutti i dispositivi prima di apportare modifiche.
La versione precedente non può sovrascrivere l'archivio cloud dopo la migrazione
alla nuova struttura; può mostrare un errore finché non viene ricaricata.

NOVITÀ
- Chitarre > Scheda tecnica: campi opzionali, soglie individuali (entrambe vuote = generali).
- Cambi corde > Valuta corde: 5 criteri facoltativi da 1 a 5, note testuali indipendenti.
- Valutazioni disponibili sia dalla scheda Chitarre sia dalla scheda Corde; le medie
  ignorano i criteri non compilati e sono calcolate sulle esperienze registrate.
- Panoramica: miniatura, barra uso rispetto alla soglia temporale, giorni trascorsi/rimanenti.
  Non è una misura dell'usura fisica reale.
- Impostazioni > Personalizzazione: predefiniti originali. Modifiche salvate subito.
- Impostazioni > Cronologia backup cloud: uno snapshot del primo archivio sincronizzato
  del giorno quando l'app è aperta, collegata e online, ultimi 7 giorni con un backup.
  Non è un servizio pianificato lato server; giorni senza accessi possono mancare.
  Il ripristino sostituisce l'intero archivio, quindi esporta prima un JSON.
- Conservazione della chiave locale e della configurazione Firebase esistenti.
Resta il limite di 1,5 MiB per foto e il limite totale del browser.

Versione 1.5.1 — scheda tecnica: pickup distinti al ponte, centrale e al manico, con casella Non presente; nuovo campo Capotasto (materiale/modello). I vecchi dati Pickup/Accordatura, se compilati, sono conservati in Dati della scheda precedente. Le regole Firebase 1.5.0 già pubblicate rimangono valide. Ricaricare la nuova versione su tutti i dispositivi prima di modificare le schede.

Versione 1.5.2 — scheda tecnica sempre visibile sopra Descrizione e note, con matita Modifica. Vengono mostrati tutti i dati compilati, i pickup esplicitamente non presenti e gli intervalli individuali configurati. I campi vuoti non occupano spazio. Su schermi stretti le chitarre sono disposte una per riga per migliorare la leggibilità. Nessuna modifica all’archivio, alla sincronizzazione o alle regole Firebase rispetto alla 1.5.1.

Versione 1.5.3 — aggiunto Tipo di tasti accanto a Numero di tasti (testo libero, es. Medium Jumbo, Jumbo, Vintage). Il nuovo dato è facoltativo e incluso nell’archivio locale, nell’esportazione e nella sincronizzazione. Aggiorna tutti i dispositivi prima di salvare il nuovo campo. Non occorre cambiare le regole Firebase.

Versione 1.5.4 — schede Chitarre allineate per riga, tre righe tecniche iniziali (fino a sei caratteristiche) e Mostra altro/Mostra meno con sfumatura, indipendente dalla descrizione. I testi tecnici lunghi si leggono per intero espandendo la scheda. I quattro pulsanti sono ordinati in due colonne su due righe. Espandere una scheda aumenta temporaneamente l’altezza della sua riga per mantenere l’allineamento; su iPhone le schede restano una per riga. I dati e le regole Firebase non cambiano.

Versione 1.5.5 — fino a 500 px di larghezza la barra di navigazione mostra un ingranaggio al posto della scritta Impostazioni. Area di tocco di 44 × 44 px, etichetta per VoiceOver. Oltre 500 px resta la navigazione precedente. Nessuna modifica ai dati o alla configurazione Firebase.
