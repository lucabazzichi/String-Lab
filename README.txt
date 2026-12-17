STRINGLAB 1.7.0 | 17 dicembre 2026
Manutenzioni, schede tecniche e scelta delle corde

AGGIORNAMENTO DALLA 1.6.1
1. Verifica che il tuo archivio sia completo ed esporta un backup JSON.
   Conservalo fuori da GitHub. Se usi il cloud attendi lo stato Sincronizzato.
2. Chiudi le vecchie schede su tutti i dispositivi. Estrai lo ZIP e carica
   i 17 file nella radice di String-Lab, mantenendo lo stesso indirizzo.
3. Prima di modificare i dati verifica che ogni dispositivo mostri 1.7.0.
   Le versioni precedenti potrebbero ignorare i nuovi campi o non riconoscere
   le manutenzioni senza cambio. Controlla l'archivio prima di salvare.
4. Restano le chiavi locali e la configurazione Firebase esistenti.
   Mantieni le regole personalizzate già configurate. database.rules.json
   è un modello con segnaposto. Lascia i dati personali fuori dal repository.
   L'anteprima separata usa dati fittizi e si azzera quando ricarichi la pagina.

CHITARRE E CORDE
• In Chitarre assegna il tipo da Modifica o dalla Scheda tecnica.
  In Corde assegna una categoria a ogni muta. Per registrare un cambio,
  seleziona prima la chitarra. Vedrai solo i modelli compatibili.
  Elettrica → Elettrica
  Acustica → Acustica
  Classica → Nylon
• Se mancano modelli, controlla le voci Da classificare o aggiungi una muta.
  L'ultima muta compatibile usata entro la data scelta viene proposta
  automaticamente. Puoi cambiarla. Nei vecchi cambi puoi mantenere la muta
  originale anche se è stata archiviata o riclassificata.
• Top è facoltativo e si trova solo nella Scheda tecnica. Le acustiche e
  le classiche hanno l'opzione Non presente per Cutaway e Preamplificazione.
  Come per i pickup, salvando con la casella spuntata si rimuove il testo
  di quel campo. Togli la spunta per poterlo compilare di nuovo.

PANORAMICA E CRONOLOGIA
• Registra permette di scegliere Cambio corde, Solo manutenzione o Entrambi.
  Solo manutenzione lascia invariati i cambi, i grafici e i giorni della muta.
  Entrambi crea una sola registrazione, visibile nei due filtri dello storico.
• Il vecchio campo univa note e manutenzioni. I cambi precedenti con testo
  sono visibili anche fra le manutenzioni. Per conservare una semplice nota,
  apri i tre puntini, scegli Modifica, poi Cambio corde e Salva.
• La Panoramica mostra le ultime cinque manutenzioni fino a oggi. Puoi
  scegliere una chitarra e aprire la cronologia completa dello strumento.
• Il totale dei cambi è indipendente dai grafici. Il periodo dei due grafici
  è condiviso e riguarda solo i cambi fino a oggi. I filtri rapidi per tipo
  agiscono sull'elenco. La ricerca e la chitarra selezionata filtrano anche
  il grafico delle mute e il suo PDF. Le date future restano nello storico.
• In Impostazioni, Backup e ripristino e Archivio e dati sono affiancati
  sugli schermi ampi. I backup riportano il numero di registrazioni totali.

SE PROVIENI DALLA 1.5.5 O DA VERSIONI PRECEDENTI
1. Se la versione 1.5.5 mostra i dati attesi, esporta un JSON e conservalo
   fuori da GitHub. Se l'archivio appare vuoto o illeggibile inaspettatamente,
   non esportare dalla 1.5.5, non salvare e non cancellare i dati di Safari.
   Chiudi la vecchia versione. Conserva gli eventuali backup già scaricati.
2. Chiudi le vecchie schede su tutti i dispositivi. Estrai lo ZIP e carica
   i file nella radice di String-Lab. Mantieni lo stesso indirizzo del sito.
3. Controlla che l'intestazione mostri 1.7.0. Inizia da un solo dispositivo.
   Verifica chitarre, mute e cambi prima di modificare o sincronizzare.
4. Le regole personalizzate 1.5.0 restano compatibili. Se sono già attive,
   non ripubblicarle. database.rules.json è solo il modello con segnaposto.
   Non pubblicare il tuo file personalizzato o i backup nel repository.

RECUPERO E SINCRONIZZAZIONE
- Con un archivio illeggibile usa Scarica file originale. Conserva la copia
  .txt prima di importare un JSON valido o scegliere il cloud in Impostazioni.
  Il file originale potrebbe essere incompleto e non direttamente importabile.
- Se manca la copia locale e il cloud contiene i dati giusti, scegli Usa
  archivio cloud dopo aver controllato i conteggi. Evita di caricare una
  copia vuota. Se una delle due copie è vuota può essere necessaria una
  scelta esplicita, anche dopo aver eliminato l'ultimo elemento.
- In caso di conflitto scarica entrambe le versioni prima della scelta.
  Esporta JSON salva il contenuto locale. Scarica JSON cloud salva quello remoto.
  Non è prevista la fusione automatica. Attendi lo stato Sincronizzato.
- Nei browser con Web Locks è attiva una sola scheda di scrittura. Chiudila
  e ricarica la seconda per continuare lì. Altrove l'app controlla i dati
  prima del salvataggio. Evita modifiche simultanee da più schede.
- L'uscita dall'account lascia la copia locale nel browser. I JSON sono in
  chiaro. Importa solo file fidati, fino a 32 MiB. Usa HTTPS per le nuove foto.
- Il controllo CSP dipende dal contenuto dello script in index.html. Se in
  futuro lo modifichi, ricalcola anche l'hash SHA-256 nel meta tag CSP.

