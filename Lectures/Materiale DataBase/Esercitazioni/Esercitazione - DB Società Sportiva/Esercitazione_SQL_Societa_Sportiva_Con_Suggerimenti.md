# Esercitazione pratica di Informatica — SQL

**Argomento:** Progettazione e gestione di un database relazionale  
**Scenario:** Gestione di una società sportiva  
**Durata di riferimento:** 60 minuti  
**Ambiente di lavoro:** DB Browser for SQLite

---

## 1. Descrizione del problema

Una società sportiva desidera realizzare un database per gestire le proprie squadre, gli allenatori, gli atleti e le partite disputate.

I dati riportati sono fittizi e costituiscono un campione ridotto, predisposto per l'esercitazione.

Il sistema deve consentire di memorizzare le informazioni relative alle seguenti quattro tabelle:

- **ALLENATORI**
- **SQUADRE**
- **ATLETI**
- **PARTITE**

### ALLENATORI

La tabella memorizza le informazioni relative agli allenatori della società sportiva.

- **ID_Allenatore:** codice identificativo univoco di ciascun allenatore.
- **Nome:** nome dell'allenatore.
- **Cognome:** cognome dell'allenatore.
- **Qualifica:** qualifica sportiva posseduta dall'allenatore.
- **Anni_Esperienza:** numero intero di anni di esperienza dell'allenatore, maggiore o uguale a zero.

### SQUADRE

La tabella memorizza le informazioni relative alle squadre appartenenti alla società sportiva.

- **Codice_Squadra:** codice identificativo univoco della squadra.
- **Nome:** nome della squadra.
- **Categoria:** categoria sportiva alla quale appartiene la squadra.
- **Anno_Fondazione:** anno in cui è stata fondata la squadra.
- **Sede_Allenamenti:** luogo nel quale la squadra svolge abitualmente gli allenamenti.
- **Allenatore:** codice identificativo dell'allenatore responsabile della squadra.

### ATLETI

La tabella memorizza le informazioni relative agli atleti appartenenti alle squadre della società sportiva.

- **ID_Atleta:** codice identificativo univoco di ciascun atleta.
- **Nome:** nome dell'atleta.
- **Cognome:** cognome dell'atleta.
- **Data_Nascita:** data di nascita dell'atleta.
- **Numero_Maglia:** numero intero positivo della maglia indossata dall'atleta.
- **Ruolo:** ruolo sportivo ricoperto dall'atleta nella squadra.
- **Squadra:** codice identificativo della squadra di appartenenza dell'atleta.

### PARTITE

La tabella memorizza le informazioni relative alle partite disputate tra le squadre registrate nel database.

- **Codice_Partita:** codice identificativo univoco di ciascuna partita.
- **Data:** data di svolgimento della partita, nel formato `YYYY-MM-DD`.
- **Ora:** orario di inizio della partita, nel formato `HH:MM`.
- **Luogo:** impianto sportivo nel quale si svolge la partita.
- **Risultato:** risultato finale della partita, espresso come punteggio delle due squadre (ad esempio `2-1`).
- **Squadra_Ospitante:** codice identificativo della squadra che gioca in casa.
- **Squadra_Ospite:** codice identificativo della squadra che gioca in trasferta.

**Regole organizzative**

- Ogni squadra è affidata a **un solo allenatore**, e ciascun allenatore può essere responsabile di **al massimo una squadra**.
- Una squadra può comprendere più atleti, mentre ogni atleta appartiene a una sola squadra.
- Ogni partita coinvolge **una sola squadra ospitante e una sola squadra ospite**; entrambe devono essere registrate nel database.
- Una squadra non può giocare contro sé stessa: **Squadra_Ospitante e Squadra_Ospite devono essere differenti**.
- Una squadra può disputare più partite in casa e più partite in trasferta.

---

## 2. Relazioni tra le tabelle

Il database presenta le seguenti relazioni:

- **ALLENATORI – SQUADRE (1:1):** una squadra ha un solo allenatore e ciascun allenatore può seguire al massimo una squadra.
- **SQUADRE – ATLETI (1:N):** una squadra può comprendere più atleti; ogni atleta appartiene a una sola squadra.
- **SQUADRE – PARTITE (1:N, ruolo ospitante):** una squadra può essere ospitante in più partite; ogni partita ha una sola squadra ospitante.
- **SQUADRE – PARTITE (1:N, ruolo ospite):** una squadra può essere ospite in più partite; ogni partita ha una sola squadra ospite.

Nella progettazione delle tabelle, individuare e definire le chiavi esterne e gli altri vincoli necessari a rappresentare correttamente le relazioni descritte.

---

## 3. Prima parte — Creazione del database (DDL)

Creare un nuovo database denominato `societa_sportiva.db`.

Utilizzando le informazioni fornite nelle sezioni precedenti, scrivere ed eseguire le opportune istruzioni SQL `CREATE TABLE` per realizzare le quattro tabelle.

Per ciascuna tabella:

- Definire gli attributi, scegliendo tipi di dato e dimensioni appropriati.
- Individuare e definire la chiave primaria.
- Individuare e definire le eventuali chiavi esterne, rispettando le molteplicità delle relazioni.
- Applicare i vincoli `NOT NULL`, `CHECK` e gli eventuali altri vincoli necessari a garantire la correttezza e la coerenza dei dati, tenendo conto delle regole organizzative.

**Importante:** utilizzare **esclusivamente gli attributi indicati nella traccia**, senza aggiungerne altri.

---

## 4. Seconda parte — Popolamento del database (DML)

Utilizzando i dati riportati nelle seguenti tabelle, scrivere ed eseguire le opportune istruzioni SQL `INSERT INTO` per popolare il database.

Prestare attenzione alla corrispondenza tra attributi e valori e all'ordine di inserimento dei dati, nel rispetto dei vincoli di integrità referenziale.

### Dati della tabella ALLENATORI

| ID_Allenatore | Nome | Cognome | Qualifica | Anni_Esperienza |
|---|---|---|---|---:|
| A001 | Carlo | Moretti | UEFA C | 7 |
| A002 | Elena | Rinaldi | UEFA C | 4 |
| A003 | Paolo | Grassi | UEFA B | 10 |

### Dati della tabella SQUADRE

| Codice_Squadra | Nome | Categoria | Anno_Fondazione | Sede_Allenamenti | Allenatore |
|---|---|---|---:|---|---|
| S001 | Falchi | Under 18 | 2015 | Campo Nord | A001 |
| S002 | Leoni | Under 18 | 2017 | Campo Sud | A002 |
| S003 | Tigri | Under 18 | 2016 | Campo Est | A003 |

### Dati della tabella ATLETI

| ID_Atleta | Nome | Cognome | Data_Nascita | Numero_Maglia | Ruolo | Squadra |
|---|---|---|---|---:|---|---|
| T001 | Marta | Ricci | 2010-03-08 | 9 | Attaccante | S001 |
| T002 | Luca | Serra | 2009-11-21 | 4 | Difensore | S001 |
| T003 | Sofia | Romano | 2010-02-14 | 1 | Portiere | S001 |
| T004 | Andrea | Berti | 2009-09-10 | 7 | Centrocampista | S002 |
| T005 | Giulia | Neri | 2010-04-04 | 8 | Attaccante | S002 |
| T006 | Marco | Greco | 2009-12-25 | 10 | Attaccante | S003 |

### Dati della tabella PARTITE

| Codice_Partita | Data | Ora | Luogo | Risultato | Squadra_Ospitante | Squadra_Ospite |
|---|---|---|---|---|---|---|
| P001 | 2026-12-05 | 09:00 | Campo Nord | 2-1 | S001 | S002 |
| P002 | 2026-12-05 | 12:00 | Campo Sud | 1-1 | S002 | S003 |
| P003 | 2026-12-06 | 16:00 | Campo Est | 0-2 | S003 | S001 |
| P004 | 2026-12-07 | 09:00 | Campo Nord | 3-0 | S001 | S003 |
| P005 | 2026-12-07 | 12:00 | Campo Sud | 2-2 | S002 | S001 |
| P006 | 2026-12-08 | 15:00 | Campo Est | 2-1 | S003 | S002 |

---

## 5. Terza parte — Modifica ed eliminazione dei dati (DML)

Scrivere ed eseguire le istruzioni SQL necessarie per effettuare le seguenti operazioni, **nell'ordine indicato**.

### Operazione 1 — UPDATE

La partita **P003**, inizialmente programmata per il **6 dicembre 2026** alle **16:00**, viene anticipata al **5 dicembre 2026**, mantenendo invariati l'ora di inizio, il luogo, il risultato e le squadre partecipanti.

Aggiornare la data della partita interessata.

### Operazione 2 — UPDATE

L'atleta **T005** cambia il proprio numero di maglia, passando dal numero **8** al numero **11**.

Aggiornare la registrazione corrispondente.

### Operazione 3 — DELETE

La partita **P006**, programmata per l'**8 dicembre 2026**, viene annullata.

Eliminare dal database esclusivamente la tupla corrispondente.

---

## 6. Quarta parte — Interrogazione del database (QL)

Scrivere ed eseguire le istruzioni SQL `SELECT` necessarie per soddisfare le seguenti richieste.

**Le interrogazioni devono essere eseguite dopo gli aggiornamenti e la cancellazione richiesti nella parte precedente.**

### Interrogazione 1 — Ricerca degli allenatori

Visualizzare il nome, il cognome e gli anni di esperienza degli allenatori che possiedono **almeno cinque anni di esperienza**, ordinando i risultati in ordine decrescente rispetto agli anni di esperienza.

**SUGGERIMENTO:** Utilizzare una sola tabella, una condizione `WHERE` per filtrare i risultati ed `ORDER BY` per ordinarli.

### Interrogazione 2 — Conteggio degli atleti per squadra

Visualizzare il codice e il nome delle squadre che possiedono atleti registrati, riportando per ciascuna il **numero complessivo degli atleti**.

Ordinare i risultati in ordine decrescente rispetto al numero degli atleti.

**SUGGERIMENTO:** Utilizzare due tabelle collegate mediante un `JOIN`, la funzione `COUNT()` per contare gli atleti, `GROUP BY` per raggruppare i risultati ed `ORDER BY` per ordinarli.

### Interrogazione 3 — Calendario delle partite

Visualizzare tutte le partite disputate il **5 dicembre 2026**, riportando:

- Il codice della partita.
- La data e l'ora della partita.
- Il nome della squadra ospitante.
- Il nome della squadra ospite.
- Il luogo e il risultato della partita.

Ordinare i risultati in ordine crescente rispetto all'ora della partita.

**SUGGERIMENTO:** Utilizzare due tabelle distinte, effettuando due `JOIN` verso la tabella SQUADRE, una per la squadra ospitante e una per la squadra ospite. Utilizzare alias differenti per distinguere i due ruoli, `WHERE` per selezionare la data richiesta ed `ORDER BY` per ordinare i risultati.

---

**Fine dell'esercitazione.**
