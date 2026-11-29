# Lezione guidata — SQL e il database dei corsi pomeridiani

**Disciplina:** Informatica · **Classe:** quarta superiore  
**Ambiente:** DB Browser for SQLite · **Argomenti:** DDL, DML, QL, integrità referenziale, `JOIN`, `COUNT()`, `GROUP BY`, `ORDER BY`.

> **Obiettivo della lezione.** Partire dal modello logico-relazionale di un istituto che organizza corsi pomeridiani e realizzarlo in SQLite. Creeremo quattro tabelle, le popoleremo con dati di esempio, effettueremo modifiche e cancellazioni controllate e infine ricaveremo informazioni attraverso alcune query di difficoltà crescente.
>
> 
> Gli esempi SQL sono riportati in blocchi separati per poter essere copiati ed eseguiti direttamente in **DB Browser for SQLite**.

---

## 1. Il problema e il modello dei dati

La scuola organizza corsi pomeridiani. Desidera memorizzare:

- i dati degli **studenti**;
- i dati dei **docenti**, che possono essere responsabili di più corsi;
- le caratteristiche dei **corsi**;
- le **iscrizioni** degli studenti ai corsi.

### 1.1 Le quattro tabelle

| Tabella | Attributi | Chiave primaria | Chiavi esterne |
|---|---|---|---|
| **STUDENTI** | `codice_studente`, `nome`, `cognome`, `data_nascita`, `classe` | `codice_studente` | — |
| **DOCENTI** | `codice_docente`, `nome`, `cognome`, `materia` | `codice_docente` | — |
| **CORSI** | `codice_corso`, `titolo`, `descrizione`, `max_partecipanti`, `giorno_corso`, `codice_docente` | `codice_corso` | `codice_docente` → DOCENTI |
| **ISCRIZIONI** | `codice_iscrizione`, `codice_studente`, `codice_corso`, `data_iscrizione`, `stato_iscrizione` | `codice_iscrizione` | `codice_studente` → STUDENTI; `codice_corso` → CORSI |

**PK (Primary Key):** identifica univocamente una tupla.  
**FK (Foreign Key):** contiene un valore che rimanda alla chiave di un'altra tabella.  
**Chiave artificiale:** `codice_iscrizione` identifica ciascuna iscrizione attraverso un codice creato appositamente (`I001`, `I002`, ecc.).

### 1.2 Molteplicità delle relazioni

| Relazione | Molteplicità | Interpretazione |
|---|---|---|
| DOCENTI → CORSI | **1:N** | Un docente può essere responsabile di più corsi; ogni corso ha un docente responsabile. |
| STUDENTI → ISCRIZIONI | **1:N** | Uno studente può avere più iscrizioni; ogni iscrizione riguarda un solo studente. |
| CORSI → ISCRIZIONI | **1:N** | Un corso può avere più iscrizioni; ogni iscrizione riguarda un solo corso. |
| STUDENTI ↔ CORSI | **N:M** | Uno studente può iscriversi a più corsi e un corso può accogliere più studenti. La relazione è realizzata tramite ISCRIZIONI. |

Schema riassuntivo:

```text
DOCENTI (1) ───────── (N) CORSI
                             │
                             │ (1)
                             │
                             │ (N)
                         ISCRIZIONI
                             │ (N)
                             │
                             │ (1)
                         STUDENTI
```

> Lo schema mostrato è **logico-relazionale**, perché presenta direttamente le tabelle e le chiavi esterne. Le indicazioni `1` e `N` evidenziano le molteplicità delle relazioni.

### 1.3 In quale ordine creare le tabelle?

1. **STUDENTI** — non dipende da altre tabelle.
2. **DOCENTI** — non dipende da altre tabelle.
3. **CORSI** — contiene una chiave esterna verso DOCENTI.
4. **ISCRIZIONI** — contiene chiavi esterne verso STUDENTI e CORSI.

L'ordine proposto rende chiaro il passaggio dalle tabelle indipendenti a quelle che contengono riferimenti. Seguiremo lo stesso ordine per gli `INSERT`.

---

## 2. Preparazione dell'ambiente SQLite

In **DB Browser for SQLite**, creare un nuovo database (ad esempio `Corsi_Pomeridiani.db`) e aprire la scheda **Esegui SQL**.

Prima di inserire i dati, attivare il controllo delle chiavi esterne:

```sql
PRAGMA foreign_keys = ON;
```

Controllare l'impostazione:

```sql
PRAGMA foreign_keys;
```

**Risultato atteso:** `1` (controllo attivo). Se compare `0`, occorre verificare la connessione: il comando `PRAGMA foreign_keys = ON` non modifica l'impostazione quando è già aperta una transazione.

### 2.1 Due versioni alternative dei CREATE TABLE

Proveremo due modi per creare le stesse quattro tabelle:

- **Versione A — Basic:** attributi, tipi di dato, `PRIMARY KEY`, `NOT NULL`, `FOREIGN KEY` e `ON DELETE RESTRICT`.
- **Versione B — Rafforzata:** gli stessi elementi, con `CHECK` e `UNIQUE` aggiuntivi per rendere più rigorosa la validazione dei dati.

**Importante:** le due versioni sono **alternative**. Non eseguire entrambe nello stesso database già popolato. Il percorso consigliato è creare una copia «basic» e, successivamente, un altro database per la versione rafforzata.

**Particolarità di SQLite:** `VARCHAR(n)`, `NUMERIC(4)` e `DATE` sono dichiarazioni accettate, ma SQLite non impone automaticamente la lunghezza di `VARCHAR(n)`, la precisione di `NUMERIC(4)` o la validità del calendario per `DATE`. In questa esercitazione utilizzeremo le date come testo nel formato ISO `YYYY-MM-DD` e, nella versione B, introdurremo alcuni `CHECK`.

---

## 3. DDL — Versione A: CREATE TABLE basic

### 3.1 STUDENTI

```sql
CREATE TABLE STUDENTI (
    codice_studente VARCHAR(4) PRIMARY KEY NOT NULL,
    nome VARCHAR(50) NOT NULL,
    cognome VARCHAR(50) NOT NULL,
    data_nascita DATE NOT NULL,
    classe VARCHAR(5) NOT NULL
);
```

`codice_studente` è la chiave primaria; `NOT NULL` impedisce valori nulli. L'indicazione `VARCHAR(4)` comunica la lunghezza prevista del codice, ma SQLite non la verifica automaticamente.

### 3.2 DOCENTI

```sql
CREATE TABLE DOCENTI (
    codice_docente VARCHAR(4) PRIMARY KEY NOT NULL,
    nome VARCHAR(50) NOT NULL,
    cognome VARCHAR(50) NOT NULL,
    materia VARCHAR(60) NOT NULL
);
```

Ogni docente è identificato da `codice_docente`, ad esempio `D001`.

### 3.3 CORSI

```sql
CREATE TABLE CORSI (
    codice_corso VARCHAR(3) PRIMARY KEY NOT NULL,
    titolo VARCHAR(80) NOT NULL,
    descrizione VARCHAR(200),
    max_partecipanti NUMERIC(4) NOT NULL,
    giorno_corso VARCHAR(12) NOT NULL,
    codice_docente VARCHAR(4) NOT NULL,

    FOREIGN KEY (codice_docente)
        REFERENCES DOCENTI(codice_docente)
        ON DELETE RESTRICT
);
```

`codice_docente` è una **chiave esterna**: deve riferirsi al codice di un docente presente in DOCENTI.

`descrizione` è facoltativo perché non è dichiarato `NOT NULL`.

### 3.4 ISCRIZIONI

```sql
CREATE TABLE ISCRIZIONI (
    codice_iscrizione VARCHAR(4) PRIMARY KEY NOT NULL,
    codice_studente VARCHAR(4) NOT NULL,
    codice_corso VARCHAR(3) NOT NULL,
    data_iscrizione DATE NOT NULL,
    stato_iscrizione VARCHAR(12) NOT NULL,

    FOREIGN KEY (codice_studente)
        REFERENCES STUDENTI(codice_studente)
        ON DELETE RESTRICT,

    FOREIGN KEY (codice_corso)
        REFERENCES CORSI(codice_corso)
        ON DELETE RESTRICT
);
```

Questa è la **tabella associativa** che realizza il collegamento molti-a-molti tra STUDENTI e CORSI. La sua chiave primaria, `codice_iscrizione`, è artificiale.

### 3.5 Che cosa significa ON DELETE RESTRICT?

L'istruzione `ON DELETE RESTRICT` specifica **che cosa accade quando si tenta di eliminare una tupla della tabella referenziata** da una chiave esterna.

Nella tabella ISCRIZIONI abbiamo scritto:

```sql
FOREIGN KEY (codice_studente)
    REFERENCES STUDENTI(codice_studente)
    ON DELETE RESTRICT
```

Questo significa che **non possiamo eliminare uno studente se esistono ancora sue iscrizioni**. Per esempio, lo studente `S001` ha due iscrizioni; il DBMS impedirà di cancellarlo dalla tabella STUDENTI finché quei collegamenti esistono.

Abbiamo inoltre scritto:

```sql
FOREIGN KEY (codice_corso)
    REFERENCES CORSI(codice_corso)
    ON DELETE RESTRICT
```

Questo significa che **non possiamo eliminare un corso se esistono ancora iscrizioni che lo riguardano**. Il corso `C01`, ad esempio, è referenziato da più iscrizioni e la sua cancellazione viene impedita.

Il controllo vale **anche per le iscrizioni ritirate o completate**: la restrizione dipende dall'esistenza della tupla, non dal contenuto dell'attributo `stato_iscrizione`.

In modo analogo, il `ON DELETE RESTRICT` presente in CORSI impedisce di cancellare un docente se è ancora responsabile di uno o più corsi.

| Tentativo di eliminazione | Risultato, con FK attive | Motivo |
|---|---|---|
| STUDENTI `S001` | **Rifiutato** | Esistono iscrizioni collegate allo studente. |
| CORSI `C01` | **Rifiutato** | Esistono iscrizioni collegate al corso. |
| DOCENTI `D001` | **Rifiutato** | Il docente è responsabile di due corsi. |
| CORSI `C05` | **Consentito** | Nessuna iscrizione fa riferimento a quel corso. |

**Attenzione:** `ON DELETE RESTRICT` non elimina automaticamente le tuple collegate. Se una cancellazione è davvero necessaria, bisogna prima intervenire sulle tuple che contengono la chiave esterna, oppure modificare esplicitamente le regole del modello.

---

## 4. DDL — Versione B: CREATE TABLE con CHECK

Questa versione deve essere utilizzata su **un secondo database vuoto**, non dopo aver già creato le tabelle della versione A.

### 4.1 STUDENTI — Versione rafforzata

```sql
CREATE TABLE STUDENTI (
    codice_studente VARCHAR(4) PRIMARY KEY NOT NULL
        CHECK (codice_studente GLOB 'S[0-9][0-9][0-9]'),

    nome VARCHAR(50) NOT NULL
        CHECK (
            LENGTH(TRIM(nome)) > 0
            AND LENGTH(nome) <= 50
        ),

    cognome VARCHAR(50) NOT NULL
        CHECK (
            LENGTH(TRIM(cognome)) > 0
            AND LENGTH(cognome) <= 50
        ),

    data_nascita DATE NOT NULL
        CHECK (
            data_nascita GLOB
            '[0-9][0-9][0-9][0-9]-[0-9][0-9]-[0-9][0-9]'
        ),

    classe VARCHAR(5) NOT NULL
        CHECK (
            LENGTH(TRIM(classe)) > 0
            AND LENGTH(classe) <= 5
        )
);
```

Il codice deve avere il formato `S` seguito da tre cifre. Nome e cognome non possono essere vuoti o composti soltanto da spazi. La data deve rispettare la **struttura testuale** `YYYY-MM-DD`: non vengono però verificati completamente giorni e mesi effettivamente validi.

### 4.2 DOCENTI — Versione rafforzata

```sql
CREATE TABLE DOCENTI (
    codice_docente VARCHAR(4) PRIMARY KEY NOT NULL
        CHECK (codice_docente GLOB 'D[0-9][0-9][0-9]'),

    nome VARCHAR(50) NOT NULL
        CHECK (
            LENGTH(TRIM(nome)) > 0
            AND LENGTH(nome) <= 50
        ),

    cognome VARCHAR(50) NOT NULL
        CHECK (
            LENGTH(TRIM(cognome)) > 0
            AND LENGTH(cognome) <= 50
        ),

    materia VARCHAR(60) NOT NULL
        CHECK (
            LENGTH(TRIM(materia)) > 0
            AND LENGTH(materia) <= 60
        )
);
```

Il codice docente deve seguire il formato `D001`, `D002`, ecc. Gli attributi testuali obbligatori sono controllati anche rispetto a stringhe vuote e lunghezza massima.

### 4.3 CORSI — Versione rafforzata

```sql
CREATE TABLE CORSI (
    codice_corso VARCHAR(3) PRIMARY KEY NOT NULL
        CHECK (codice_corso GLOB 'C[0-9][0-9]'),

    titolo VARCHAR(80) NOT NULL
        CHECK (
            LENGTH(TRIM(titolo)) > 0
            AND LENGTH(titolo) <= 80
        ),

    descrizione VARCHAR(200)
        CHECK (
            descrizione IS NULL
            OR (
                LENGTH(TRIM(descrizione)) > 0
                AND LENGTH(descrizione) <= 200
            )
        ),

    max_partecipanti NUMERIC(4) NOT NULL
        CHECK (
            TYPEOF(max_partecipanti) = 'integer'
            AND max_partecipanti BETWEEN 1 AND 30
        ),

    giorno_corso VARCHAR(12) NOT NULL
        CHECK (
            giorno_corso IN (
                'Lunedì', 'Martedì', 'Mercoledì',
                'Giovedì', 'Venerdì'
            )
        ),

    codice_docente VARCHAR(4) NOT NULL,

    FOREIGN KEY (codice_docente)
        REFERENCES DOCENTI(codice_docente)
        ON DELETE RESTRICT
);
```

Questa versione impone una capienza intera compresa tra 1 e 30 e permette soltanto i cinque giorni indicati. Un eventuale testo nella descrizione non può essere vuoto o troppo lungo.

### 4.4 ISCRIZIONI — Versione rafforzata

```sql
CREATE TABLE ISCRIZIONI (
    codice_iscrizione VARCHAR(4) PRIMARY KEY NOT NULL
        CHECK (codice_iscrizione GLOB 'I[0-9][0-9][0-9]'),

    codice_studente VARCHAR(4) NOT NULL,
    codice_corso VARCHAR(3) NOT NULL,

    data_iscrizione DATE NOT NULL
        CHECK (
            data_iscrizione GLOB
            '[0-9][0-9][0-9][0-9]-[0-9][0-9]-[0-9][0-9]'
        ),

    stato_iscrizione VARCHAR(12) NOT NULL
        CHECK (
            stato_iscrizione IN (
                'attiva', 'ritirata', 'completata'
            )
        ),

    FOREIGN KEY (codice_studente)
        REFERENCES STUDENTI(codice_studente)
        ON DELETE RESTRICT,

    FOREIGN KEY (codice_corso)
        REFERENCES CORSI(codice_corso)
        ON DELETE RESTRICT,

    UNIQUE (codice_studente, codice_corso)
);
```

Il vincolo `UNIQUE (codice_studente, codice_corso)` impedisce di registrare due volte lo stesso studente nello stesso corso. **È una regola aggiuntiva del nostro modello:** per gestire iscrizioni a edizioni diverse dello stesso corso occorrerebbe estendere la struttura.

### 4.5 Significato dei controlli principali

| Elemento | Significato | Esempio |
|---|---|---|
| `NOT NULL` | Impedisce valori `NULL`. Non impedisce da solo `''`. | `nome VARCHAR(50) NOT NULL` |
| `TRIM()` | Elimina gli spazi iniziali e finali. | `TRIM(nome)` |
| `LENGTH()` | Calcola la lunghezza del testo. | `LENGTH(nome) <= 50` |
| `GLOB` | Verifica la corrispondenza con un modello di caratteri. | `'S[0-9][0-9][0-9]'` |
| `IN` | Ammette soltanto valori dell'insieme indicato. | `stato_iscrizione IN (...)` |
| `BETWEEN` | Verifica un intervallo inclusivo. | `BETWEEN 1 AND 30` |
| `TYPEOF()` | Restituisce la classe di memorizzazione del valore in SQLite. | `TYPEOF(max_partecipanti) = 'integer'` |
| `UNIQUE` | Impedisce combinazioni duplicate. | `UNIQUE (codice_studente, codice_corso)` |

> In SQLite, una condizione `CHECK` impedisce l'inserimento quando risulta falsa (`0`). La semplice presenza di `CHECK` non sostituisce in generale `NOT NULL`.

---

## 5. DML — Inserire le tuple (INSERT INTO)

**Ordine da rispettare:** STUDENTI → DOCENTI → CORSI → ISCRIZIONI. Utilizzare questi dati **una sola volta** in un database appena creato, con la versione A oppure con la B.

### 5.1 STUDENTI — 8 tuple

```sql
INSERT INTO STUDENTI
    (codice_studente, nome, cognome, data_nascita, classe)
VALUES
    ('S001', 'Giulia', 'Rossi', '2009-03-14', '4AS'),
    ('S002', 'Marco', 'Bianchi', '2008-11-02', '4AS'),
    ('S003', 'Sofia', 'Verdi', '2009-06-21', '4AS'),
    ('S004', 'Luca', 'Neri', '2009-01-09', '4BS'),
    ('S005', 'Emma', 'Gallo', '2008-09-30', '4BS'),
    ('S006', 'Andrea', 'Conti', '2009-12-17', '4AS'),
    ('S007', 'Chiara', 'Moretti', '2008-04-05', '4BS'),
    ('S008', 'Davide', 'Romano', '2009-08-12', '4AS');
```

### 5.2 DOCENTI — 5 tuple

```sql
INSERT INTO DOCENTI
    (codice_docente, nome, cognome, materia)
VALUES
    ('D001', 'Paolo', 'Ferri', 'Informatica'),
    ('D002', 'Laura', 'Greco', 'Arte'),
    ('D003', 'Elena', 'Riva', 'Inglese'),
    ('D004', 'Michele', 'Moretti', 'Tecnologia'),
    ('D005', 'Sara', 'Costa', 'Italiano');
```

### 5.3 CORSI — 6 tuple

```sql
INSERT INTO CORSI
    (codice_corso, titolo, descrizione,
     max_partecipanti, giorno_corso, codice_docente)
VALUES
    ('C01', 'Python base',
     'Introduzione alla programmazione',
     4, 'Lunedì', 'D001'),

    ('C02', 'Fotografia digitale',
     'Scatto e composizione',
     3, 'Martedì', 'D002'),

    ('C03', 'Inglese conversazione',
     'Dialoghi in lingua inglese',
     4, 'Mercoledì', 'D003'),

    ('C04', 'Robotica educativa',
     'Sensori e piccoli robot',
     3, 'Giovedì', 'D004'),

    ('C05', 'Teatro',
     'Espressione e recitazione',
     2, 'Venerdì', 'D005'),

    ('C06', 'Sviluppo web',
     'Pagine web con HTML e CSS',
     2, 'Venerdì', 'D001');
```

**Osservazione:** il docente `D001` è responsabile dei corsi `C01` e `C06`. La relazione DOCENTI–CORSI è pertanto concretamente **1:N**.

### 5.4 ISCRIZIONI — 14 tuple

```sql
INSERT INTO ISCRIZIONI
    (codice_iscrizione, codice_studente,
     codice_corso, data_iscrizione, stato_iscrizione)
VALUES
    ('I001', 'S001', 'C01', '2026-10-05', 'attiva'),
    ('I002', 'S001', 'C02', '2026-10-06', 'attiva'),
    ('I003', 'S002', 'C01', '2026-10-05', 'attiva'),
    ('I004', 'S002', 'C03', '2026-10-07', 'completata'),
    ('I005', 'S003', 'C03', '2026-10-06', 'attiva'),
    ('I006', 'S004', 'C04', '2026-10-08', 'attiva'),
    ('I007', 'S004', 'C01', '2026-10-09', 'ritirata'),
    ('I008', 'S005', 'C02', '2026-10-06', 'attiva'),
    ('I009', 'S005', 'C03', '2026-10-07', 'attiva'),
    ('I010', 'S006', 'C01', '2026-10-09', 'attiva'),
    ('I011', 'S006', 'C04', '2026-10-10', 'attiva'),
    ('I012', 'S007', 'C03', '2026-10-10', 'attiva'),
    ('I013', 'S003', 'C06', '2026-10-11', 'attiva'),
    ('I014', 'S007', 'C06', '2026-10-11', 'attiva');
```

### 5.5 Verificare che gli INSERT siano riusciti

```sql
SELECT COUNT(*) AS totale_studenti FROM STUDENTI;
SELECT COUNT(*) AS totale_docenti FROM DOCENTI;
SELECT COUNT(*) AS totale_corsi FROM CORSI;
SELECT COUNT(*) AS totale_iscrizioni FROM ISCRIZIONI;
```

| Tabella | Numero atteso di tuple |
|---|---:|
| STUDENTI | 8 |
| DOCENTI | 5 |
| CORSI | 6 |
| ISCRIZIONI | 14 |

Una verifica aggiuntiva di SQLite è:

```sql
PRAGMA foreign_key_check;
```

Se non restituisce righe, non risultano violazioni dei vincoli di chiave esterna controllati dal comando.

### 5.6 Una prova facoltativa dei CHECK

**Da provare soltanto sulla versione B:**

```sql
-- Esempio volutamente errato: nome vuoto
INSERT INTO STUDENTI
    (codice_studente, nome, cognome, data_nascita, classe)
VALUES
    ('S009', '', 'Rinaldi', '2009-05-15', '4BS');
```

L'inserimento viene rifiutato dal `CHECK` sul nome. La versione A, invece, non impedirebbe da sola la stringa vuota.

---

## 6. DML — Modificare le tuple (UPDATE)

### 6.1 Cambiare lo stato di un'iscrizione

L'iscrizione `I007` di Luca Neri a Python base è inizialmente **ritirata**. Supponiamo che lo studente decida di tornare a frequentare.

```sql
UPDATE ISCRIZIONI
SET stato_iscrizione = 'attiva'
WHERE codice_iscrizione = 'I007';
```

Controlliamo:

```sql
SELECT codice_iscrizione, codice_studente,
       codice_corso, stato_iscrizione
FROM ISCRIZIONI
WHERE codice_iscrizione = 'I007';
```

**Prima:** `I007 | S004 | C01 | ritirata`  
**Dopo:** `I007 | S004 | C01 | attiva`

Il corso C01 passa così da **3 a 4 iscrizioni attive**, raggiungendo la capienza dichiarata.

**Ripristino dei dati iniziali:**

```sql
UPDATE ISCRIZIONI
SET stato_iscrizione = 'ritirata'
WHERE codice_iscrizione = 'I007';
```

### 6.2 Modificare la capienza di un corso

Aumentiamo la capienza del corso Fotografia digitale (`C02`) da 3 a 5:

```sql
UPDATE CORSI
SET max_partecipanti = 5
WHERE codice_corso = 'C02';
```

**Ripristino:**

```sql
UPDATE CORSI
SET max_partecipanti = 3
WHERE codice_corso = 'C02';
```

### 6.3 Modificare due attributi nella stessa tupla

Spostiamo temporaneamente Robotica educativa (`C04`) al martedì e assegniamola al docente `D001`:

```sql
UPDATE CORSI
SET codice_docente = 'D001',
    giorno_corso = 'Martedì'
WHERE codice_corso = 'C04';
```

**Ripristino:**

```sql
UPDATE CORSI
SET codice_docente = 'D004',
    giorno_corso = 'Giovedì'
WHERE codice_corso = 'C04';
```

> **Attenzione a `WHERE`.** Omettendo questa clausola, `UPDATE` può modificare **tutte le tuple** della tabella.

---

## 7. DML — Eliminare le tuple (DELETE FROM)

### 7.1 Eliminazione consentita: il corso senza iscrizioni

Il corso Teatro (`C05`) **non possiede iscrizioni**. Possiamo quindi eliminarlo:

```sql
DELETE FROM CORSI
WHERE codice_corso = 'C05';
```

Verifichiamo:

```sql
SELECT *
FROM CORSI
WHERE codice_corso = 'C05';
```

Non viene restituita alcuna tupla.

**Ripristino del corso C05:**

```sql
INSERT INTO CORSI
    (codice_corso, titolo, descrizione,
     max_partecipanti, giorno_corso, codice_docente)
VALUES
    ('C05', 'Teatro', 'Espressione e recitazione',
     2, 'Venerdì', 'D005');
```

### 7.2 Eliminazione impedita: un corso con iscrizioni

Proviamo a eliminare Python base (`C01`):

```sql
DELETE FROM CORSI
WHERE codice_corso = 'C01';
```

**Risultato atteso:** errore per violazione della chiave esterna, se il controllo `PRAGMA foreign_keys` è attivo. Esistono infatti tuple in ISCRIZIONI che contengono il valore `C01`.

Il responsabile di questo comportamento è il vincolo:

```sql
FOREIGN KEY (codice_corso)
    REFERENCES CORSI(codice_corso)
    ON DELETE RESTRICT
```

La stessa regola protegge gli studenti: non possiamo eliminare `S001` dalla tabella STUDENTI finché esistono le iscrizioni `I001` e `I002`.

### 7.3 E se fosse davvero necessario cancellare C01?

Occorrerebbe **prima eliminare le iscrizioni che lo referenziano** e soltanto dopo eliminare il corso:

```sql
-- SOLO ESEMPIO: non eseguire sul database
-- usato per le query successive senza un ripristino.

DELETE FROM ISCRIZIONI
WHERE codice_corso = 'C01';

DELETE FROM CORSI
WHERE codice_corso = 'C01';
```

**Questa sequenza è dimostrativa:** eliminerebbe il corso e tutte le iscrizioni collegate. Per mantenere i dati iniziali, non eseguirla nel database destinato alle query. Si può eventualmente provare su una copia.

> Anche qui, l'assenza di `WHERE` può comportare la cancellazione di tutte le tuple della tabella. `DELETE FROM` non va confuso con `DROP TABLE`, che elimina anche la struttura della tabella.

---

## 8. QL — Le prime SELECT e le JOIN

**Prima di proseguire:** verificare che gli `UPDATE` siano stati ripristinati e che il corso C05 sia stato reinserito. Gli esempi seguenti presuppongono le **33 tuple iniziali**.

Per ora utilizzeremo semplicemente la parola chiave **`JOIN`**, senza introdurre le diverse tipologie di join. In SQLite, `JOIN` senza ulteriori qualificazioni seleziona le combinazioni di tuple che soddisfano la condizione indicata in `ON`.

### 8.1 Riscaldamento: selezionare e ordinare una sola tabella

**Richiesta:** visualizzare nome e cognome degli studenti della classe `4AS`, in ordine alfabetico di cognome.

```sql
SELECT nome, cognome
FROM STUDENTI
WHERE classe = '4AS'
ORDER BY cognome;
```

**Risultato atteso:** Marco Bianchi, Andrea Conti, Giulia Rossi, Davide Romano e Sofia Verdi, in ordine di cognome.

### 8.2 Query 1 — Elencare i corsi con i docenti responsabili

**Richiesta:** ottenere codice e titolo dei corsi, insieme a nome e cognome del docente responsabile.

```sql
SELECT
    c.codice_corso,
    c.titolo,
    d.nome,
    d.cognome
FROM CORSI AS c
JOIN DOCENTI AS d
    ON c.codice_docente = d.codice_docente
ORDER BY c.codice_corso;
```

**Risultato atteso:**

| corso | titolo | nome docente | cognome docente |
|---|---|---|---|
| C01 | Python base | Paolo | Ferri |
| C02 | Fotografia digitale | Laura | Greco |
| C03 | Inglese conversazione | Elena | Riva |
| C04 | Robotica educativa | Michele | Moretti |
| C05 | Teatro | Sara | Costa |
| C06 | Sviluppo web | Paolo | Ferri |

**Da osservare:** il docente D001 compare due volte, perché è responsabile di due corsi.

### 8.3 Query 2 — Elencare i corsi scelti da Giulia Rossi

**Richiesta:** mostrare nome, cognome, corso e stato delle iscrizioni di `S001`.

```sql
SELECT
    s.nome,
    s.cognome,
    c.titolo,
    i.stato_iscrizione
FROM STUDENTI AS s
JOIN ISCRIZIONI AS i
    ON s.codice_studente = i.codice_studente
JOIN CORSI AS c
    ON i.codice_corso = c.codice_corso
WHERE s.codice_studente = 'S001'
ORDER BY c.titolo;
```

**Risultato atteso:**

| nome | cognome | corso | stato |
|---|---|---|---|
| Giulia | Rossi | Fotografia digitale | attiva |
| Giulia | Rossi | Python base | attiva |

**Da osservare:** servono due collegamenti per passare da STUDENTI a CORSI attraverso ISCRIZIONI.

### 8.4 Query 3 — Contare le iscrizioni attive per corso

**Richiesta:** visualizzare i corsi con almeno una iscrizione attiva, contando le iscrizioni attive di ciascuno.

```sql
SELECT
    c.codice_corso,
    c.titolo,
    COUNT(i.codice_iscrizione) AS iscritti_attivi
FROM CORSI AS c
JOIN ISCRIZIONI AS i
    ON c.codice_corso = i.codice_corso
WHERE i.stato_iscrizione = 'attiva'
GROUP BY c.codice_corso, c.titolo
ORDER BY c.codice_corso;
```

**Risultato atteso:**

| corso | titolo | iscritti_attivi |
|---|---|---:|
| C01 | Python base | 3 |
| C02 | Fotografia digitale | 2 |
| C03 | Inglese conversazione | 3 |
| C04 | Robotica educativa | 2 |
| C06 | Sviluppo web | 2 |

**Da osservare:** il corso Teatro (`C05`) **non compare**, perché non possiede iscrizioni attive e la query utilizza soltanto `JOIN`. Per questa prima lezione ci interessa lavorare sulle tuple effettivamente collegate, senza introdurre altri tipi di join.

Le clausole fondamentali sono:

- `WHERE`: seleziona le iscrizioni con stato `attiva`;
- `COUNT()`: conta le iscrizioni;
- `GROUP BY`: crea un gruppo per ogni corso;
- `ORDER BY`: ordina i corsi nel risultato.

---

## 9. Query finale — Prospetto dei corsi con almeno due iscrizioni attive

**Richiesta:** per ciascun corso con almeno **due iscrizioni attive**, visualizzare codice del corso, titolo, **nome** e **cognome** del docente in colonne distinte, capienza massima, numero di iscrizioni attive e posti ancora disponibili. Ordinare i risultati per posti disponibili crescenti e, a parità di posti, per titolo.

Questa interrogazione collega **tutte e quattro le tabelle**.

```sql
SELECT
    c.codice_corso,
    c.titolo,
    d.nome,
    d.cognome,
    c.max_partecipanti,
    COUNT(s.codice_studente) AS iscritti_attivi,
    c.max_partecipanti - COUNT(s.codice_studente)
        AS posti_disponibili
FROM CORSI AS c
JOIN DOCENTI AS d
    ON c.codice_docente = d.codice_docente
JOIN ISCRIZIONI AS i
    ON c.codice_corso = i.codice_corso
JOIN STUDENTI AS s
    ON i.codice_studente = s.codice_studente
WHERE i.stato_iscrizione = 'attiva'
GROUP BY
    c.codice_corso,
    c.titolo,
    d.nome,
    d.cognome,
    c.max_partecipanti
HAVING COUNT(s.codice_studente) >= 2
ORDER BY
    posti_disponibili ASC,
    c.titolo ASC;
```

### 9.1 Risultato atteso

| codice_corso | titolo | nome | cognome | max_partecipanti | iscritti_attivi | posti_disponibili |
|---|---|---|---|---:|---:|---:|
| C06 | Sviluppo web | Paolo | Ferri | 2 | 2 | **0** |
| C02 | Fotografia digitale | Laura | Greco | 3 | 2 | 1 |
| C03 | Inglese conversazione | Elena | Riva | 4 | 3 | 1 |
| C01 | Python base | Paolo | Ferri | 4 | 3 | 1 |
| C04 | Robotica educativa | Michele | Moretti | 3 | 2 | 1 |

**Perché C05 non compare?** Non ha iscrizioni attive e, inoltre, non soddisferebbe la condizione `HAVING` che richiede almeno due iscritti attivi.

### 9.2 Spiegazione passo per passo

1. **`FROM` e `JOIN`:** mettono in relazione CORSI con DOCENTI, ISCRIZIONI e STUDENTI mediante le chiavi.
2. **`WHERE`:** conserva le sole iscrizioni con stato `attiva`.
3. **`GROUP BY`:** raggruppa le tuple per corso e per docente responsabile.
4. **`COUNT()`:** conta le iscrizioni attive riferite a ciascun corso.
5. **Sottrazione:** `max_partecipanti - COUNT(...)` calcola i posti disponibili.
6. **`HAVING`:** conserva soltanto i corsi con almeno due iscritti attivi.
7. **`ORDER BY`:** pone prima i corsi con meno posti disponibili, poi ordina alfabeticamente per titolo.

**Nota:** i posti disponibili non sono un attributo memorizzato in CORSI; sono un'**informazione ricavata** attraverso un calcolo sui dati del database. Con il contenuto attuale delle tabelle, tutti i valori risultano non negativi, ma lo schema da solo non garantisce che una futura iscrizione non faccia superare la capienza.

---

## 10. Breve verifica finale per la classe

1. Quale tabella dobbiamo creare prima di CORSI, e perché?
2. Quale delle due tabelle contiene `codice_docente` come chiave esterna?
3. Perché la tabella ISCRIZIONI contiene **due** chiavi esterne?
4. Che cosa impedisce esattamente `ON DELETE RESTRICT` nella relazione ISCRIZIONI → CORSI?
5. Perché possiamo eliminare C05 ma non C01, con i dati attualmente presenti?
6. Qual è la differenza tra `WHERE` e `HAVING` nella query finale?
7. A cosa servono `COUNT()`, `GROUP BY` e `ORDER BY`?
8. Perché i posti disponibili non devono necessariamente essere memorizzati in una colonna aggiuntiva?

---

## 11. Riepilogo e istruzioni per la prova pratica

| Categoria | Comandi / clausole | Abilità da acquisire |
|---|---|---|
| **DDL** | `CREATE TABLE`, `PRIMARY KEY`, `FOREIGN KEY`, `NOT NULL` | Definire le tabelle e i collegamenti. |
| **DDL** | `CHECK`, `UNIQUE`, `ON DELETE RESTRICT` | Rafforzare i vincoli e preservare la coerenza dei dati. |
| **DML** | `INSERT INTO` | Popolare le tabelle nell'ordine corretto. |
| **DML** | `UPDATE`, `DELETE FROM`, `WHERE` | Modificare ed eliminare soltanto le tuple desiderate. |
| **QL** | `SELECT`, `WHERE`, `ORDER BY` | Estrarre e ordinare dati. |
| **QL** | `JOIN`, `ON` | Combinare dati provenienti da tabelle collegate. |
| **QL** | `COUNT()`, `GROUP BY`, `HAVING` | Produrre conteggi e filtrare i gruppi. |

**Metodo consigliato per la prova pratica:**

1. Leggere il modello relazionale e individuare PK, FK e molteplicità.
2. Definire l'ordine di creazione delle tabelle.
3. Scrivere i `CREATE TABLE` e verificare la struttura in DB Browser.
4. Inserire i dati rispettando le dipendenze tra tabelle.
5. Provare una `SELECT * FROM ...` per controllare i dati inseriti.
6. Eseguire `UPDATE` e `DELETE` con attenzione alla clausola `WHERE` e ai vincoli referenziali.
7. Costruire le query partendo dagli attributi da visualizzare, poi dalle tabelle da collegare e infine dalle condizioni, dai raggruppamenti e dagli ordinamenti.

> **Promemoria per il docente:** conservare una copia del database appena popolato, prima delle prove di `UPDATE` e `DELETE`, in modo da poter ripartire sempre dalla situazione iniziale.

---

*Materiale didattico per esercitazioni SQL in DB Browser for SQLite. Tutti i dati personali sono fittizi.*
