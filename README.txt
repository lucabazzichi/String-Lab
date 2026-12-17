STRINGLAB 1.6.1 | 17 dicembre 2026
Grafici, periodi, categorie e schede tecniche

AGGIORNAMENTO DA 1.5.6 O 1.6.0
Se i dati sono corretti, salva un JSON e attendi lo stato Sincronizzato.
Chiudi le vecchie schede su tutti i dispositivi prima dell'aggiornamento.
Estrai lo ZIP e carica i 17 file nella radice di String-Lab su GitHub.
Prima di modificare i dati controlla che ogni dispositivo mostri 1.6.1.
Una versione precedente potrebbe ignorare e rimuovere i nuovi campi.
Restano le chiavi dell'archivio e la configurazione Firebase esistenti.
Non è necessario cambiare le regole 1.5.0 già configurate. Il file
database.rules.json è il modello con segnaposto. Non applicarlo alla console
al posto delle tue regole personalizzate. Tieni i backup fuori da GitHub.

COME USARE LE NOVITÀ
• Panoramica. Il selettore accanto a Cambi corde totali aggiorna il totale
  e i due grafici. Puoi cambiare il periodo anche dal singolo grafico.
  All time comprende lo storico fino a oggi. Gli altri intervalli includono
  entrambi gli estremi e rispettano la durata dei mesi. Le date future
  rimangono in cronologia. Alla riapertura il periodo torna ad All time.
• Nel grafico ad anello la percentuale è sul totale dei cambi. Nel grafico
  delle mute è sul totale della singola chitarra. I nomi lunghi vanno a capo.
  Il filtro per chitarra e la ricerca nella cronologia si applicano anche al
  grafico delle mute e al relativo PDF. Il periodo non nasconde righe storiche.
• Cambi corde. Tocca i tre puntini accanto alla valutazione per aprire i
  comandi Modifica cambio ed Elimina cambio. Per eliminare serve conferma.
• Chitarre. Seleziona Elettrica o Acustica da Modifica o Scheda tecnica.
  Il Top è obbligatorio per le acustiche e facoltativo per le elettriche.
  Le vecchie acustiche senza Top restano leggibili e mostrano “Da completare”.
  Completa il campo al prossimo salvataggio della chitarra. Se scegli
  Acustica compaiono forma della cassa, fondo, fasce, incatenatura, cutaway,
  selletta, pickup e preamplificatore. Passando da una tipologia all'altra
  i campi specifici nascosti vengono conservati.
• Corde. Assegna la categoria Elettrica, Acustica o Nylon. I filtri si
  combinano con la ricerca. Puoi comunque usare qualsiasi muta nei cambi.
• I record già esistenti restano Da classificare finché non scegli il tipo.
  Il file di anteprima con dati fittizi è separato e non va caricato online.

SE PROVIENI DALLA 1.5.5 O DA VERSIONI PRECEDENTI
1. Se la versione 1.5.5 mostra i dati attesi, esporta un JSON e conservalo
   fuori da GitHub. Se l'archivio appare vuoto o illeggibile inaspettatamente,
   non esportare dalla 1.5.5, non salvare e non cancellare i dati di Safari.
   Chiudi la vecchia versione. Conserva gli eventuali backup già scaricati.
2. Chiudi le vecchie schede su tutti i dispositivi. Estrai lo ZIP e carica
   i file nella radice di String-Lab. Mantieni lo stesso indirizzo del sito.
3. Controlla che l'intestazione mostri 1.5.6. Inizia da un solo dispositivo.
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

