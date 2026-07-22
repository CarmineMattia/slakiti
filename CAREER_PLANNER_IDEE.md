# Career Planner — prime idee

Documento iniziale di brainstorming basato sul contesto condiviso da Alessandro Benassi.

## Contesto di mercato

Il mercato italiano delle app di career coaching si divide principalmente in tre categorie:

1. **Soluzioni pubbliche e gratuite**
   - Esempio: AppLI/SIISL.
   - Funzioni: creazione CV, simulazione colloqui, matching con offerte e micro-learning.
   - Punti forti: gratuità, ampia accessibilità e collegamento con i Centri per l'Impiego.
   - Limiti: accesso tramite SPID/CIE, UX istituzionale e integrazioni ancora in evoluzione.

2. **Piattaforme commerciali ibride**
   - Esempi: Jobiri e JobMentis.
   - Combinano strumenti AI con coaching umano opzionale.
   - Funzioni: CV ottimizzato per ATS, simulazioni di colloquio, tracking delle candidature e consulenza.
   - Limiti: qualità e costo della componente umana non sempre omogenei.

3. **Tool internazionali localizzati**
   - Esempi: LiveCareer, Kickresume ed Enhancv.
   - Sono focalizzati soprattutto sulla produzione e ottimizzazione del CV.
   - Offrono meno supporto sullo sviluppo professionale nel medio periodo.

## Problema da esplorare

La maggior parte delle soluzioni segue un flusso simile:

> CV → ottimizzazione ATS → matching con le offerte → simulazione del colloquio → tracking delle candidature

Questo approccio aiuta chi sta cercando lavoro nell'immediato, ma lascia spazio per un prodotto orientato alla crescita professionale continua:

- capire quali competenze sviluppare;
- scegliere una direzione di carriera realistica;
- tradurre un obiettivo professionale in un piano concreto;
- verificare i progressi nel tempo;
- ricevere consigli contestuali, non basati soltanto sulle parole chiave del CV.

## Ipotesi di posizionamento

**Un career planner AI che non si limita a trovare il prossimo annuncio, ma aiuta la persona a costruire il prossimo passo della propria carriera.**

Possibili elementi distintivi:

- piano di carriera a medio termine anziché solo matching sulle offerte attive;
- analisi del divario tra competenze attuali e ruolo desiderato;
- roadmap personalizzata con obiettivi, attività e scadenze;
- adattamento al settore, alla seniority e al contesto italiano;
- intervento di un coach umano nei momenti ad alto valore;
- spiegazione trasparente del perché una raccomandazione viene proposta.

## Utenti da cui partire

Possibili segmenti:

- giovani al primo ingresso nel mercato del lavoro;
- professionisti che vogliono cambiare ruolo o settore;
- persone che hanno perso il lavoro e devono riposizionarsi;
- lavoratori stranieri che devono orientarsi nel mercato italiano;
- aziende che vogliono supportare mobilità interna e sviluppo dei dipendenti;
- career coach che cercano uno strumento per seguire più clienti.

Per un primo MVP conviene scegliere un solo segmento. Un'ipotesi interessante è partire dai **professionisti con alcuni anni di esperienza che vogliono cambiare ruolo**, perché hanno un problema chiaro, dati professionali sufficienti e una maggiore propensione a pagare.

## Prima ipotesi di esperienza utente

1. **Onboarding**
   - Importazione del CV o del profilo LinkedIn.
   - Domande su esperienza, obiettivi, preferenze e vincoli.

2. **Mappa professionale**
   - Competenze attuali.
   - Esperienze trasferibili.
   - Punti di forza e aree da sviluppare.

3. **Scenari di carriera**
   - Due o tre direzioni possibili.
   - Requisiti, opportunità e rischi di ogni percorso.
   - Motivazione della compatibilità con il profilo.

4. **Piano d'azione**
   - Obiettivi a 30, 60 e 90 giorni.
   - Competenze da acquisire.
   - Attività concrete: corsi, networking, portfolio e candidature mirate.

5. **Check-in periodici**
   - Aggiornamento dei progressi.
   - Revisione automatica del piano.
   - Supporto motivazionale e rimozione degli ostacoli.

6. **Passaggio all'azione**
   - CV e presentazione adattati all'obiettivo.
   - Ricerca di opportunità coerenti.
   - Preparazione a colloqui specifici.

## Funzioni da valutare

### Nucleo del prodotto

- profilo dinamico di competenze, obiettivi e vincoli;
- skill-gap analysis rispetto al ruolo desiderato;
- generazione della roadmap;
- check-in settimanale;
- diario delle attività e dei risultati;
- revisione del piano in base ai progressi.

### Funzioni successive

- simulazione di colloqui con feedback;
- ottimizzazione CV per obiettivo e contesto;
- tracking delle candidature;
- suggerimenti di corsi e risorse;
- confronto con un coach umano;
- dashboard per coach, aziende o enti formativi;
- integrazione con offerte di lavoro.

## Idee per differenziarsi

- **Coaching contestuale:** usare settore, ruolo, area geografica e vincoli personali per evitare consigli generici.
- **Percorsi multipli:** mostrare alternative e trade-off invece di proporre un'unica risposta.
- **Evidenze concrete:** collegare ogni competenza a esperienze, progetti o risultati verificabili.
- **Apprendimento continuo:** aggiornare il piano in base alle azioni svolte e ai feedback ricevuti.
- **AI + umano su richiesta:** riservare il coach ai blocchi decisionali, alla revisione strategica e ai casi complessi.
- **Focus italiano:** distinguere tra mercato privato, concorsi pubblici, formato europeo e CV sintetico.
- **Privacy:** rendere chiaro quali dati vengono usati e permettere all'utente di eliminarli o esportarli.

## Modelli di business da esplorare

- **Freemium B2C:** assessment e piano iniziale gratuiti, funzioni avanzate in abbonamento.
- **Pacchetti con coach:** sessioni acquistabili quando necessario.
- **B2B per aziende:** sviluppo delle competenze e mobilità interna.
- **B2B2C:** licenze per università, enti di formazione, agenzie per il lavoro e career coach.

## MVP proposto

Il primo MVP potrebbe evitare matching e colloqui, già molto coperti dai concorrenti, e concentrarsi su:

1. importazione del CV;
2. definizione del ruolo obiettivo;
3. mappa delle competenze;
4. analisi del gap;
5. piano personalizzato a 90 giorni;
6. check-in settimanali con aggiornamento del piano.

### Cosa misurare

- percentuale di utenti che completa onboarding e piano;
- numero di attività completate ogni settimana;
- ritorno dopo 7 e 30 giorni;
- percezione di chiarezza prima e dopo l'uso;
- avanzamento verso l'obiettivo dichiarato;
- disponibilità a pagare per piano, monitoraggio o coach.

## Rischi e questioni aperte

- Le raccomandazioni AI potrebbero risultare troppo generiche.
- I dati sul mercato del lavoro potrebbero non essere aggiornati o sufficientemente granulari.
- Un piano utile richiede informazioni personali che l'utente potrebbe non voler condividere.
- La componente umana può aumentare qualità e fiducia, ma riduce la scalabilità.
- Non è ancora chiaro se il cliente principale debba essere l'utente, il coach, l'azienda o un ente.
- Va verificato se gli utenti vogliono davvero un percorso continuativo o cercano solo strumenti immediati per CV e candidature.

## Domande per le prossime discussioni

1. Vogliamo concentrarci su chi cerca lavoro adesso o su chi pianifica la propria crescita a medio termine?
2. Qual è il primo segmento di utenti da servire?
3. Quale decisione importante deve riuscire a prendere l'utente grazie al prodotto?
4. Quali dati servono per generare consigli realmente contestuali?
5. Dove l'AI è sufficiente e dove serve un coach umano?
6. Quale parte del vecchio progetto per La Risorsa Umana può essere riutilizzata o adattata?
7. Qual è la funzione che renderebbe il prodotto utile già nella prima sessione?
8. Come validiamo l'idea prima di costruire integrazioni complesse?

## Prossimi passi

- recuperare e analizzare il progetto realizzato per La Risorsa Umana;
- scegliere un segmento e formulare tre interviste-problema;
- confrontare AppLI, Jobiri e JobMentis sulle funzionalità principali;
- disegnare il flusso dell'MVP;
- creare un prototipo dell'assessment e del piano a 90 giorni;
- testarlo con un piccolo gruppo di utenti target.
