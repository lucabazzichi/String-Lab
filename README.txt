STRINGLAB 1.5.1 — SCHEDE TECNICHE, VALUTAZIONI E BACKUP CLOUD

PRIMA DELL'AGGIORNAMENTO: esporta un JSON dall'app e attendi Sincronizzato.
Aggiorna le regole in Firebase Realtime Database > Rules con il file personalizzato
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
