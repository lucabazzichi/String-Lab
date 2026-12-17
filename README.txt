STRINGLAB 1.9.1 | 17 dicembre 2026

• In Chitarre e Corde usa il pulsante + accanto al titolo per aggiungere una voce.
• In Corde premi Confronta accanto a Valutazioni sulla scheda della prima
  muta. Puoi affiancare due o tre modelli. Apri Valutazioni per dare
  da 1 a 5 stelle a ciascun cambio, anche solo su alcuni criteri.
  I voti su 5 provengono dalle valutazioni già inserite. I giorni sono
  calcolati sui cambi conclusi. Un trattino indica un dato mancante.
• In Chitarre apri Scheda tecnica → Modifica per scegliere la preferita.
  La scelta è facoltativa e vale solo per i nuovi cambi compatibili.
• In Chitarre apri Modifiche tecniche e registra data, componente,
  intervento e note. Puoi correggere o eliminare ogni voce. Lo storico
  è separato dalla scheda e dai cambi, fa parte della chitarra e viene
  eliminato con essa. Il backup JSON comprende le modifiche e le preferite.
• Foto verticali più grandi, ritorno in cima nelle liste lunghe, comandi
  ottimizzati per schermi piccoli e supporto alla riduzione del movimento.

Prima di aggiornare esporta il JSON e chiudi le vecchie schede su tutti
i dispositivi. Sul repository della 1.7.0 o 1.8.0 basta sostituire
index.html per aggiornare il sito. Verifica la versione su ogni dispositivo
prima di salvare. I vecchi client ignorano i campi nuovi.

Accordature, scorte e durata delle mute

NOVITÀ DELLA 1.8.0
• Nella scheda tecnica seleziona Accordatura abituale → Personalizzata…
  e salva. La troverai in Le mie accordature anche sulle altre chitarre.
  Il backup JSON comprende le accordature salvate.
• Per ogni muta puoi inserire la quantità disponibile oggi. Lascia vuoto
  il campo per disattivare il conteggio. Le vecchie registrazioni restano
  invariate. Ogni nuovo cambio scala una confezione se disponibile.
  A zero puoi confermare comunque. Eliminando il cambio si recupera
  solo una confezione conteggiata, se la scorta è ancora attiva.
• La durata media usa i giorni tra cambi successivi sulla stessa chitarra.
  Ogni intervallo concluso conta per la chitarra e per la muta montata
  all’inizio. Sono esclusi interventi senza cambio, date future e intervalli
  di zero giorni.
• Scegli l’ordine manuale per spostare le chitarre con le frecce.
  Tocca una fotografia per ingrandirla. Le miniature delle foto incorporate
  vengono generate in memoria e la cronologia procede a gruppi di 20 voci.
• L’app segnala modifiche non salvate e stato di sincronizzazione.
  Mostra la dimensione dell’archivio ed evita copie automatiche duplicate.

NOVITÀ DELLA 1.7.2
• Le immagini vengono caricate vicino alla zona visibile e riutilizzate
  durante gli aggiornamenti delle schede.
• Il salvataggio evita di ricopiare i dati delle foto per ogni intervento.
• Esportare un JSON preserva i riferimenti alle foto nello storico anche
  se successivamente cambi la foto della chitarra o della muta.
• Restano invariati la qualità delle fotografie, il formato dei dati,
  le regole di accesso personali e i backup.

AGGIORNAMENTO DALLA 1.8.0 O DA VERSIONI PRECEDENTI
1. Verifica che il tuo archivio sia completo ed esporta un backup JSON.
   Conservalo fuori da GitHub. Se usi il cloud attendi lo stato Sincronizzato.
2. Chiudi le vecchie schede su tutti i dispositivi. Estrai lo ZIP e carica
   i 17 file nella radice di String-Lab, mantenendo lo stesso indirizzo.
3. Prima di modificare i dati verifica che ogni dispositivo mostri 1.9.1.
   Le versioni precedenti potrebbero ignorare i nuovi campi o non riconoscere
   le manutenzioni senza cambio. Controlla l'archivio prima di salvare.
4. Restano le chiavi locali e la configurazione Firebase esistenti.
   Mantieni le regole personalizzate già configurate. database.rules.json
   è un modello con segnaposto. Lascia i dati personali fuori dal repository.
   L'anteprima separata usa dati fittizi e si azzera quando ricarichi la pagina.

CONFERME NELLA 1.7.1
• Nella cronologia apri i tre puntini e scegli Elimina. Il menu mostra
  i dettagli della registrazione e le conseguenze. Annulla o Esc riporta
  al menu. Soltanto il secondo Elimina rimuove la voce dallo storico.
• Se elimini una chitarra o una muta, le registrazioni associate restano.
  Le conferme seguono il tema scelto. Il rosso segnala una cancellazione
  o una sostituzione di dati.
• Per svuotare l’archivio digita ELIMINA in maiuscolo e premi Elimina tutto.
  Chiudendo il riquadro, il campo si azzera. La stessa protezione vale quando
  un archivio vuoto sostituisce una copia con dati, anche nel cloud.
• Se i dati cambiano durante la conferma, il sito interrompe l’operazione.
  Controlla l’archivio e riprova. Il formato del backup JSON resta invariato.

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
3. Controlla che l'intestazione mostri 1.9.1. Inizia da un solo dispositivo.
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

