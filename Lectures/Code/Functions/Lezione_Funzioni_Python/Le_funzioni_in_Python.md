# LE FUNZIONI IN PYTHON

*Informatica – Classe 3AS – Liceo Scientifico Scienze Applicate*

## Obiettivi della lezione

Al termine della lezione lo studente sarà in grado di:

- Comprendere il concetto di funzione ed i vantaggi della programmazione modulare.
- Distinguere le funzioni built-in dalle funzioni definite dall'utente.
- Definire ed invocare una funzione.
- Utilizzare parametri formali, argomenti e valori di ritorno.
- Comprendere la differenza tra `print()` e `return`.
- Distinguere le variabili locali dalle variabili globali.
- Comprendere le modalità di passaggio degli oggetti mutabili ed immutabili.
- Utilizzare parametri opzionali ed argomenti nominali.
- Progettare programmi strutturati mediante funzioni.
- Comprendere il concetto generale di ricorsione.

## Indice

| N. | Argomento |
|---|---|
| 1 | Sottoprogrammi, funzioni e programmazione modulare |
| 2 | Definizione, chiamata e punto di ingresso del programma |
| 3 | Le funzioni come black box: parametri e argomenti |
| 4 | Il valore di ritorno: `print` e `return` |
| 5 | Le quattro tipologie fondamentali di funzioni |
| 6 | Visibilità delle variabili: namespace e scope |
| 7 | Il passaggio dei parametri: oggetti mutabili ed immutabili |
| 8 | Modalità di passaggio degli argomenti |
| 9 | Organizzazione di un programma mediante funzioni |
| 10 | Cenni alle funzioni ricorsive |

---

# 1. Sottoprogrammi, funzioni e programmazione modulare

## 1.1 Il concetto di sottoprogramma

All'aumentare della complessità di un problema, aumenta generalmente anche la quantità di codice necessaria per risolverlo.

Scrivere tutte le istruzioni all'interno di un unico blocco di codice può rendere un programma difficile da leggere, comprendere, correggere e modificare.

Per questo motivo è possibile suddividere un programma in parti più piccole, dette **sottoprogrammi**, ciascuna delle quali si occupa di svolgere uno specifico compito.

In Python i sottoprogrammi possono essere realizzati mediante le **funzioni**.

> **DEFINIZIONE – FUNZIONE**
>
> Una funzione è un blocco di istruzioni, identificato mediante un nome simbolico, progettato per svolgere uno specifico compito e che può essere richiamato una o più volte nel corso dell'esecuzione di un programma.

## 1.2 La programmazione modulare

La **programmazione modulare** è un approccio alla progettazione del software che prevede la scomposizione di un problema complesso in sottoproblemi più semplici, affrontabili separatamente.

Ciascun sottoproblema può essere risolto mediante una o più funzioni.

![Programmazione modulare](images/01_programmazione_modulare.svg)

*Figura 1 – Esempio di scomposizione di un problema secondo i principi della programmazione modulare.*

### I vantaggi dell'utilizzo delle funzioni

| Vantaggio | Descrizione |
|---|---|
| Modularità | Permette di suddividere un problema complesso in sottoproblemi più semplici. |
| Riutilizzabilità | Consente di scrivere il codice una sola volta e di utilizzarlo più volte, anche in programmi differenti. |
| Leggibilità | Rende il codice più ordinato e comprensibile. |
| Manutenibilità | Facilita la modifica e l'aggiornamento del programma. |
| Testing e debugging | Permette di verificare e correggere separatamente le singole funzionalità del programma. |
| Riduzione delle ripetizioni | Evita di riscrivere più volte le medesime sequenze di istruzioni. |

> **BUONA PRATICA**
>
> Una funzione dovrebbe essere progettata per svolgere un compito specifico e ben definito. Se una funzione svolge troppe operazioni differenti, potrebbe essere opportuno suddividerla in più funzioni.

## 1.3 Le tipologie di funzioni in Python

In Python possiamo distinguere principalmente due categorie di funzioni.

### Funzioni predefinite (built-in functions)

Sono funzioni già disponibili nel linguaggio Python, utilizzabili direttamente senza che il programmatore debba definirne il funzionamento interno o importare un modulo.

Ne abbiamo già utilizzate diverse durante le precedenti lezioni.

| Funzione | Scopo |
|---|---|
| `print()` | Visualizza dati sullo schermo. |
| `input()` | Acquisisce dati da tastiera sotto forma di stringa. |
| `len()` | Restituisce la lunghezza di una sequenza o di una collezione. |
| `round()` | Arrotonda un numero. |
| `abs()` | Restituisce il valore assoluto di un numero. |
| `pow()` | Calcola una potenza. |
| `min()` | Restituisce il valore minimo. |
| `max()` | Restituisce il valore massimo. |
| `sum()` | Calcola la somma degli elementi numerici di un iterabile, ad esempio una lista. |

### Funzioni definite dall'utente (user-defined functions)

Sono funzioni progettate e scritte direttamente dal programmatore per risolvere uno specifico problema o svolgere un determinato compito.

Possono essere richiamate ogni volta che se ne presenta la necessità.

Esistono inoltre funzioni messe a disposizione da **moduli e librerie**, che possono essere utilizzate mediante un'apposita istruzione di importazione.

Ad esempio:

```python
import math

print(math.sqrt(25))
```

**Output:**

```text
5.0
```

In questo caso `sqrt()` è una funzione appartenente al modulo `math`, incluso nella libreria standard di Python.

---

# 2. Definizione, chiamata e punto di ingresso del programma

## 2.1 Definizione di una funzione

Per poter utilizzare una funzione definita dall'utente è necessario innanzitutto definirla.

La definizione di una funzione in Python avviene mediante la parola chiave `def`.

### Sintassi generale

```python
def nome_funzione(parametro_1, parametro_2):
    # Istruzioni da eseguire
    return risultato
```

![Anatomia della funzione](images/02_anatomia_funzione.svg)

*Figura 2 – Anatomia della definizione di una funzione Python.*

Gli elementi che costituiscono la definizione di una funzione sono:

| Elemento | Descrizione |
|---|---|
| `def` | Parola chiave che indica la definizione di una nuova funzione. |
| Nome della funzione | Identificatore simbolico utilizzato per richiamare la funzione. |
| Parentesi tonde `()` | Racchiudono gli eventuali parametri formali e sono obbligatorie anche in loro assenza. |
| Parametri formali | Variabili attraverso le quali la funzione può ricevere dati in ingresso. |
| Due punti `:` | Indicano l'inizio del blocco di istruzioni. |
| Corpo della funzione | Insieme delle istruzioni da eseguire, opportunamente indentate. |
| `return` | Istruzione opzionale che permette di terminare la funzione e restituire un valore. |

### Convenzione per i nomi delle funzioni

Per i nomi delle funzioni valgono le medesime regole sintattiche utilizzate per i nomi delle variabili.

Adotteremo la convenzione **snake_case**, secondo la quale le parole vengono scritte in minuscolo e separate mediante il carattere underscore (`_`).

Esempi:

```python
mostra_menu()
calcola_area()
leggi_numero()
stampa_risultato()
```

È buona norma utilizzare nomi significativi, possibilmente contenenti un verbo che descriva l'operazione svolta dalla funzione.

## 2.2 Chiamata o invocazione di una funzione

La definizione di una funzione non comporta l'esecuzione delle istruzioni contenute al suo interno.

Affinché tali istruzioni vengano eseguite, è necessario effettuare una **chiamata** (o **invocazione**) della funzione.

La chiamata avviene utilizzando il nome della funzione seguito dalle parentesi tonde, contenenti gli eventuali argomenti.

```python
nome_funzione()
```

Ad esempio, consideriamo la seguente definizione:

```python
def saluta():
    print("Benvenuto nel programma!")
```

Per eseguirne il contenuto è necessario richiamarla:

```python
saluta()
```

**Output:**

```text
Benvenuto nel programma!
```

Una funzione può essere definita una sola volta e richiamata più volte nel corso dell'esecuzione del programma.

## 2.3 La funzione principale `main()` ed il punto di ingresso condizionale

In Python non è obbligatorio utilizzare una funzione principale, tuttavia è buona norma organizzare il programma mediante una funzione denominata convenzionalmente `main()`.

La funzione `main()` ha generalmente il compito di coordinare l'esecuzione delle altre funzioni che costituiscono il programma.

Per effettuare la chiamata alla funzione principale utilizzeremo la seguente struttura:

```python
if __name__ == "__main__":
    main()
```

Questa struttura prende il nome di **punto di ingresso condizionale del programma**.

### Come funziona?

In Python ogni modulo dispone di una variabile speciale denominata `__name__`, il cui valore dipende dalla modalità con cui il file viene eseguito.

| Modalità | Valore di `__name__` |
|---|---|
| Il file viene eseguito direttamente come programma principale. | `"__main__"` |
| Il file viene importato in un altro programma come modulo. | Il nome del modulo |

Pertanto, la condizione:

```python
__name__ == "__main__"
```

risulta vera quando il file viene eseguito direttamente come programma principale.

In caso contrario, le funzioni definite nel modulo potranno essere utilizzate dal programma che lo importa, senza che venga automaticamente richiamata la funzione `main()` attraverso il punto di ingresso condizionale.

![Punto di ingresso condizionale](images/03_punto_ingresso.svg)

*Figura 3 – Funzionamento del punto di ingresso condizionale.*

**ATTENZIONE:** gli identificatori `__name__` e `__main__` contengono due caratteri underscore sia all'inizio sia alla fine.

## 2.4 Struttura generale di un programma Python con funzioni

Da questo momento adotteremo la seguente organizzazione del codice nei nostri programmi.

![Struttura del programma](images/04_struttura_programma.svg)

*Figura 4 – Organizzazione delle principali sezioni di un file Python.*

### Esempio 1 – Visualizzazione di un menù mediante una funzione

```python
# Definizione della funzione secondaria
def mostra_menu():
    print("----- MENU -----")
    print("1. Inserimento dati")
    print("2. Visualizzazione dati")
    print("3. Esci")


# Definizione della funzione principale
def main():
    mostra_menu()


# Punto di ingresso condizionale
if __name__ == "__main__":
    main()
```

**Output:**

```text
----- MENU -----
1. Inserimento dati
2. Visualizzazione dati
3. Esci
```

## 2.5 Il flusso di esecuzione di una funzione

Quando viene effettuata una chiamata ad una funzione:

1. L'esecuzione del programma chiamante viene momentaneamente sospesa.
2. Il controllo passa alla funzione chiamata.
3. Vengono eseguite le istruzioni contenute nel corpo della funzione.
4. Al termine della funzione, il controllo ritorna al programma chiamante.
5. Il programma chiamante completa l'istruzione che contiene la chiamata e prosegue la propria esecuzione.

![Flusso di esecuzione](images/05_flusso_esecuzione.svg)

*Figura 5 – Trasferimento del controllo tra programma chiamante e funzione chiamata.*

## 2.6 L'ordine di definizione delle funzioni

Quando viene effettuata la chiamata ad una funzione, il suo nome deve essere già stato definito ed essere accessibile.

Il seguente codice genera un errore:

```python
saluta()

def saluta():
    print("Ciao!")
```

**Output:**

```text
NameError: name 'saluta' is not defined
```

Questo accade perché l'interprete incontra la chiamata alla funzione prima di averne eseguito la definizione.

La versione corretta è:

```python
def saluta():
    print("Ciao!")

saluta()
```

Utilizzando la struttura del programma con `main()` ed il punto di ingresso condizionale collocato alla fine del file, sarà più semplice evitare questo genere di errori.

> **OSSERVAZIONE**
>
> Una funzione può contenere la chiamata ad un'altra funzione definita anche successivamente nel file, purché quest'ultima sia già stata definita nel momento in cui la chiamata viene effettivamente eseguita.

---

# 3. Le funzioni come black box: parametri e argomenti

## 3.1 Il concetto di black box

Una funzione può essere considerata come una **black box** (scatola nera), ovvero un componente del quale possiamo utilizzare le funzionalità senza necessariamente conoscere i dettagli del suo funzionamento interno.

Per poter utilizzare una funzione è generalmente sufficiente conoscere:

- Il nome della funzione.
- Gli eventuali dati che deve ricevere in ingresso (input).
- Il compito che svolge.
- L'eventuale valore che restituisce in uscita (output).

Si distingue quindi tra:

| Concetto | Significato |
|---|---|
| Interfaccia | Descrive come utilizzare la funzione, quali dati fornirle e quale risultato aspettarsi. |
| Implementazione | Insieme delle istruzioni attraverso le quali la funzione svolge il proprio compito. |

Ad esempio, per utilizzare la funzione built-in `pow()` non è necessario conoscere l'algoritmo utilizzato internamente da Python per effettuare l'elevamento a potenza.

È sufficiente sapere che la funzione riceve una base ed un esponente e restituisce il risultato della potenza.

```python
risultato = pow(12, 2)
print(risultato)
```

**Output:**

```text
144
```

![Modello black box](images/06_black_box.svg)

*Figura 6 – Rappresentazione di una funzione secondo il modello black box.*

Il concetto di black box è particolarmente importante quando si utilizzano funzioni già sviluppate da altri programmatori.

## 3.2 Parametri formali e parametri attuali

Per permettere la comunicazione tra il programma chiamante e la funzione chiamata è possibile utilizzare i **parametri**.

È necessario distinguere due concetti fondamentali.

> **PARAMETRI FORMALI**
>
> Sono gli identificatori delle variabili presenti nell'intestazione della definizione di una funzione, attraverso i quali la funzione riceve i dati in ingresso.

> **PARAMETRI ATTUALI (ARGOMENTI)**
>
> Sono i valori, oppure le espressioni che producono tali valori, forniti alla funzione nel momento in cui viene richiamata.

Consideriamo la seguente funzione:

```python
def somma(a, b):
    return a + b
```

La sua chiamata potrebbe essere:

```python
risultato = somma(10, 5)
```

![Parametri e argomenti](images/07_parametri_argomenti.svg)

*Figura 7 – Associazione tra argomenti e parametri formali.*

Durante la chiamata, al parametro formale `a` viene associato il valore `10`, mentre al parametro formale `b` viene associato il valore `5`.

### Esempio 2 – Calcolo della somma di due numeri

```python
def somma(a, b):
    return a + b


def main():
    risultato = somma(10, 5)
    print("La somma è:", risultato)


if __name__ == "__main__":
    main()
```

**Output:**

```text
La somma è: 15
```

## 3.3 Utilizzo degli argomenti

Gli argomenti forniti ad una funzione possono essere:

| Tipologia | Esempio |
|---|---|
| Valori letterali | `somma(10, 5)` |
| Variabili | `somma(numero_1, numero_2)` |
| Espressioni | `somma(10 + 2, 5 * 2)` |
| Risultati di altre funzioni | `somma(abs(-10), len("Ciao"))` |

Considerando la funzione `somma(a, b)`, in una normale chiamata posizionale è necessario fornire due argomenti nell'ordine previsto.

Le seguenti chiamate, invece, generano un errore di tipo `TypeError`:

```python
somma(10)          # Argomento mancante
somma(10, 5, 3)    # Troppi argomenti
```

Python è un linguaggio a **tipizzazione dinamica**; pertanto, normalmente non è necessario specificare il tipo dei parametri nella definizione della funzione.

È comunque responsabilità del programmatore fornire argomenti compatibili con le operazioni eseguite dalla funzione.

### Esempio 3 – Convertitore di temperatura da Celsius a Fahrenheit

Per convertire una temperatura espressa in gradi Celsius in gradi Fahrenheit utilizziamo la formula:

$$F = C \cdot \frac{9}{5} + 32$$

```python
def celsius_to_fahrenheit(celsius):
    return (celsius * 9 / 5) + 32


def main():
    risultato = celsius_to_fahrenheit(25)
    print("Temperatura in Fahrenheit:", risultato)


if __name__ == "__main__":
    main()
```

**Output:**

```text
Temperatura in Fahrenheit: 77.0
```

In questo caso la funzione riceve un solo parametro, esegue un'elaborazione matematica e restituisce il risultato al programma chiamante.

---

# 4. Il valore di ritorno: `print` e `return`

## 4.1 Visualizzare un risultato mediante `print()`

Una funzione può utilizzare la funzione built-in `print()` per visualizzare un messaggio o il risultato di un'elaborazione sullo schermo.

```python
def somma(a, b):
    risultato = a + b
    print(risultato)
```

Chiamando la funzione:

```python
somma(10, 5)
```

**Output:**

```text
15
```

Il risultato dell'elaborazione viene visualizzato sullo schermo, ma non viene restituito al programma chiamante come valore utilizzabile.

## 4.2 Restituire un risultato mediante `return`

L'istruzione `return` consente di restituire al programma chiamante il risultato dell'elaborazione svolta da una funzione.

### Sintassi

```python
return espressione
```

Ad esempio:

```python
def somma(a, b):
    risultato = a + b
    return risultato
```

Il programma chiamante può acquisire il valore restituito mediante un'operazione di assegnazione.

```python
totale = somma(10, 5)
print(totale)
```

Il valore `15` restituito dalla funzione viene assegnato alla variabile `totale`, che potrà essere utilizzata per successive elaborazioni.

```python
doppio = totale * 2
print(doppio)
```

**Output:**

```text
15
30
```

## 4.3 Differenza tra `print()` e `return`

![Confronto tra print e return](images/08_print_return.svg)

*Figura 8 – Differenza tra visualizzazione e restituzione di un risultato.*

| Caratteristica | `print()` | `return` |
|---|---|---|
| Visualizza un risultato sullo schermo | Sì | No, non direttamente |
| Restituisce il risultato elaborato al chiamante | No | Sì |
| Termina immediatamente la funzione | No | Sì |
| Permette al chiamante di acquisire il risultato elaborato | No | Sì |
| Natura dell'istruzione | Funzione built-in | Parola chiave |

> **ATTENZIONE**
>
> Visualizzare un risultato non equivale a restituire un risultato. Si tratta di due operazioni differenti.

## 4.4 Il valore di ritorno implicito `None`

In Python ogni funzione che termina normalmente restituisce un valore, anche quando non è presente un'istruzione `return` esplicita.

In assenza di tale istruzione, il valore restituito automaticamente è `None`, un valore speciale che rappresenta l'assenza di un risultato.

Consideriamo il seguente programma.

```python
def somma(a, b):
    print(a + b)


def main():
    risultato = somma(10, 5)
    print("Valore restituito:", risultato)


if __name__ == "__main__":
    main()
```

**Output:**

```text
15
Valore restituito: None
```

La funzione ha visualizzato il numero `15`, ma ha restituito al chiamante il valore `None`.

Anche un'istruzione `return` priva di espressione restituisce `None`.

```python
return
```

In questo caso viene utilizzata principalmente per terminare anticipatamente l'esecuzione della funzione.

## 4.5 Il mantra delle funzioni

> **MANTRA DELLE FUNZIONI**
>
> **Una funzione dovrebbe terminare con un `print` o un `return`; altrimenti c'è qualcosa da rivedere nella stesura della funzione.**
>
> `print()` — Visualizza un risultato o un messaggio.
>
> `return` — Restituisce un risultato al programma chiamante.

Nella progettazione di una funzione è importante avere sempre ben chiaro quale sia il suo scopo e quale contributo debba fornire all'esecuzione del programma.

Generalmente, negli esercizi che affronteremo, una funzione avrà il compito di visualizzare un'informazione oppure di restituire il risultato di un'elaborazione.

**OSSERVAZIONE:** il mantra rappresenta una regola pratica di buona programmazione per i nostri esercizi e non un obbligo sintattico del linguaggio Python. Esistono infatti funzioni che svolgono compiti utili senza utilizzare esplicitamente né `print()` né `return`, ad esempio modificando direttamente il contenuto di una lista.

## 4.6 Il `return` termina l'esecuzione della funzione

Quando l'interprete Python incontra l'istruzione `return`, l'esecuzione della funzione termina immediatamente e il controllo ritorna al programma chiamante.

Le eventuali istruzioni successive appartenenti al medesimo percorso di esecuzione non vengono eseguite.

```python
def esempio():
    print("Prima del return")
    return 10
    print("Dopo il return")


def main():
    risultato = esempio()
    print("Risultato:", risultato)


if __name__ == "__main__":
    main()
```

**Output:**

```text
Prima del return
Risultato: 10
```

L'ultima istruzione `print()` della funzione `esempio()` non viene mai eseguita.

A differenza dell'istruzione `break`, che permette di interrompere il ciclo nel quale è inserita, l'istruzione `return` termina l'esecuzione dell'intera funzione.

## 4.7 Funzioni con più istruzioni `return`

Una funzione può contenere più istruzioni `return`, ad esempio all'interno di strutture di selezione.

Tuttavia, durante una singola chiamata, non appena viene eseguita una di queste istruzioni, la funzione termina.

### Esempio 4 – Verifica se un numero sia pari o dispari

```python
def pari_o_dispari(numero):
    if numero % 2 == 0:
        return "Pari"
    else:
        return "Dispari"


def main():
    numero = 7
    risultato = pari_o_dispari(numero)
    print(f"Il numero {numero} è:", risultato)


if __name__ == "__main__":
    main()
```

**Output:**

```text
Il numero 7 è: Dispari
```

La funzione restituisce una stringa differente in base al valore ricevuto in ingresso.

### Esempio 5 – Verifica se un numero sia primo

Un numero intero è definito primo se è maggiore di 1 ed è divisibile esclusivamente per 1 e per sé stesso.

La seguente funzione restituisce un valore booleano (`True` o `False`).

```python
def is_primo(num):
    if num < 2:
        return False

    for i in range(2, int(num ** 0.5) + 1):
        if num % i == 0:
            return False

    return True


def main():
    risultato = is_primo(7)
    print("Il numero è primo:", risultato)


if __name__ == "__main__":
    main()
```

**Output:**

```text
Il numero è primo: True
```

La funzione verifica innanzitutto che il numero sia maggiore o uguale a 2. Successivamente ricerca un eventuale divisore nell'intervallo compreso tra 2 e la radice quadrata del numero, inclusa la sua parte intera.

Se viene individuato un divisore, la funzione restituisce immediatamente `False`, interrompendo sia il ciclo sia la funzione stessa.

Se invece il ciclo termina senza individuare alcun divisore, la funzione restituisce `True`.

Il risultato di una funzione che restituisce un valore booleano può anche essere utilizzato direttamente all'interno di una condizione.

```python
if is_primo(7):
    print("Il numero è primo")
else:
    print("Il numero non è primo")
```

## 4.8 Restituire più valori mediante una funzione

In Python è possibile utilizzare una singola istruzione `return` per restituire più valori separati da virgole.

Tecnicamente questi valori vengono restituiti sotto forma di una **tupla** (`tuple`), ovvero una sequenza ordinata ed immutabile di elementi.

### Sintassi

```python
return valore_1, valore_2
```

### Esempio 6 – Calcolo della somma e della differenza

```python
def calcola(a, b):
    somma = a + b
    differenza = a - b

    return somma, differenza


def main():
    risultato_somma, risultato_differenza = calcola(10, 5)

    print("Somma:", risultato_somma)
    print("Differenza:", risultato_differenza)


if __name__ == "__main__":
    main()
```

**Output:**

```text
Somma: 15
Differenza: 5
```

L'assegnazione simultanea dei valori restituiti a più variabili prende il nome di **unpacking** (spacchettamento).

Se invece assegniamo il risultato ad una singola variabile:

```python
risultato = calcola(10, 5)
print(risultato)
```

**Output:**

```text
(15, 5)
```

La variabile `risultato` è associata alla tupla contenente entrambi i valori.

È importante non confondere la presenza di più istruzioni `return` all'interno di una funzione con la possibilità di restituire più valori attraverso una singola istruzione `return`.

---

# 5. Le quattro tipologie fondamentali di funzioni

Le funzioni possono essere classificate, da un punto di vista didattico, in base alla presenza o meno di parametri in ingresso e di un valore di ritorno significativo.

Si possono quindi individuare quattro tipologie fondamentali.

![Le quattro tipologie di funzioni](images/09_tipologie_funzioni.svg)

*Figura 9 – Classificazione delle funzioni in base ai parametri in ingresso ed al valore di ritorno.*

## 5.1 Funzioni senza parametri e senza valore di ritorno significativo

Sono funzioni che non ricevono dati dal programma chiamante e non restituiscono un risultato significativo.

Generalmente vengono utilizzate per svolgere operazioni autonome, come la visualizzazione di un messaggio o di un menù.

```python
def mostra_menu():
    print("1. Inserimento dati")
    print("2. Visualizzazione dati")
    print("3. Esci")


def main():
    mostra_menu()


if __name__ == "__main__":
    main()
```

**Output:**

```text
1. Inserimento dati
2. Visualizzazione dati
3. Esci
```

## 5.2 Funzioni con parametri e senza valore di ritorno significativo

Sono funzioni che ricevono uno o più dati in ingresso e li utilizzano per svolgere un determinato compito, senza restituire un risultato significativo al programma chiamante.

```python
def saluta(nome):
    print(f"Ciao {nome}, benvenuto!")


def main():
    saluta("Mario")
    saluta("Anna")


if __name__ == "__main__":
    main()
```

**Output:**

```text
Ciao Mario, benvenuto!
Ciao Anna, benvenuto!
```

## 5.3 Funzioni senza parametri e con valore di ritorno

Sono funzioni che non ricevono dati in ingresso dal programma chiamante, ma restituiscono un risultato.

Possono essere utilizzate, ad esempio, per effettuare operazioni di acquisizione e validazione dei dati.

### Esempio – Acquisizione di un numero intero positivo

```python
def leggi_numero():
    dato_valido = False

    while not dato_valido:
        try:
            numero = int(input("Inserisci un numero positivo: "))
        except ValueError:
            print("Errore: inserire un numero intero.")
        else:
            if numero > 0:
                dato_valido = True
            else:
                print("Errore: il numero deve essere positivo.")

    return numero


def main():
    numero = leggi_numero()
    print("Numero acquisito:", numero)


if __name__ == "__main__":
    main()
```

**Esempio di esecuzione:**

```text
Inserisci un numero positivo: ciao
Errore: inserire un numero intero.
Inserisci un numero positivo: -5
Errore: il numero deve essere positivo.
Inserisci un numero positivo: 12
Numero acquisito: 12
```

La funzione `leggi_numero()` si occupa autonomamente dell'acquisizione e della validazione del dato, restituendolo al programma chiamante soltanto quando risulta valido.

## 5.4 Funzioni con parametri e con valore di ritorno

Sono funzioni che ricevono uno o più dati in ingresso, effettuano un'elaborazione e restituiscono il risultato al programma chiamante.

### Esempio 7 – Conteggio delle parole in una frase

```python
def conta_parole(frase):
    parole = frase.split()
    return len(parole)


def main():
    risultato = conta_parole("Questa è una frase di esempio.")
    print("Numero di parole:", risultato)


if __name__ == "__main__":
    main()
```

**Output:**

```text
Numero di parole: 6
```

Il metodo `split()` suddivide la stringa in una lista di sottostringhe, utilizzando in questo caso gli spazi bianchi come separatori.

La funzione built-in `len()` restituisce il numero di elementi contenuti nella lista.

## 5.5 Tabella riepilogativa

| Tipologia | Parametri | Valore di ritorno significativo | Esempio |
|---|---|---|---|
| 1 | No | No | `mostra_menu()` |
| 2 | Sì | No | `saluta(nome)` |
| 3 | No | Sì | `leggi_numero()` |
| 4 | Sì | Sì | `conta_parole(frase)` |

> **SUGGERIMENTO**
>
> Prima di scrivere una funzione, individua il compito che dovrà svolgere, stabilisci se avrà bisogno di ricevere dati in ingresso e determina se dovrà restituire un risultato al programma chiamante.

---

# 6. Visibilità delle variabili: namespace e scope

## 6.1 Il concetto di namespace

Durante l'esecuzione di un programma Python, l'interprete deve poter distinguere i diversi identificatori utilizzati per rappresentare variabili, funzioni ed altri oggetti.

> **DEFINIZIONE – NAMESPACE**
>
> Un namespace (spazio dei nomi) è un ambiente nel quale vengono registrate le associazioni tra gli identificatori utilizzati in un programma e gli oggetti ai quali essi fanno riferimento.

In Python possiamo individuare, tra gli altri, tre namespace fondamentali.

| Namespace | Descrizione |
|---|---|
| Built-in | Contiene i nomi predefiniti messi a disposizione dal linguaggio Python, come `print()`, `input()` e `len()`. |
| Globale | Contiene i nomi definiti a livello di modulo, al di fuori delle funzioni. |
| Locale | Contiene i nomi definiti localmente all'interno di una funzione, compresi i suoi parametri formali. |

## 6.2 Il concetto di scope

Lo **scope**, o campo di visibilità, rappresenta la parte del programma nella quale un determinato identificatore può essere utilizzato direttamente.

La presenza di namespace differenti consente di utilizzare variabili aventi lo stesso nome all'interno di funzioni differenti, senza che queste interferiscano necessariamente tra loro.

![Namespace e scope](images/10_namespace_scope.svg)

*Figura 10 – Rappresentazione semplificata dei principali ambienti di visibilità in Python.*

## 6.3 Le variabili locali

Una variabile locale è una variabile definita all'interno di una funzione, il cui nome è normalmente accessibile soltanto all'interno della funzione stessa.

### Esempio – Variabili locali appartenenti a funzioni differenti

```python
def funzione_1():
    numero = 10
    print("Funzione 1:", numero)


def funzione_2():
    numero = 20
    print("Funzione 2:", numero)


def main():
    funzione_1()
    funzione_2()


if __name__ == "__main__":
    main()
```

**Output:**

```text
Funzione 1: 10
Funzione 2: 20
```

Le due variabili `numero`, nonostante abbiano lo stesso identificatore, appartengono a due namespace locali differenti.

Pertanto, l'assegnazione di un valore alla variabile presente nella prima funzione non modifica il valore della variabile presente nella seconda.

### Accesso ad una variabile locale dall'esterno

```python
def esempio():
    numero = 10


def main():
    esempio()
    print(numero)


if __name__ == "__main__":
    main()
```

**Output:**

```text
NameError: name 'numero' is not defined
```

Il nome `numero` è definito localmente nella funzione `esempio()` e non è direttamente accessibile dalla funzione `main()`.

Se desideriamo utilizzare il valore al di fuori della funzione, possiamo restituirlo mediante `return`.

```python
def esempio():
    numero = 10
    return numero


def main():
    risultato = esempio()
    print(risultato)


if __name__ == "__main__":
    main()
```

**Output:**

```text
10
```

## 6.4 I parametri formali sono variabili locali

Anche i parametri formali di una funzione appartengono al namespace locale della funzione stessa.

```python
def quadrato(numero):
    risultato = numero ** 2
    return risultato


def main():
    valore = 5
    esito = quadrato(valore)
    print(esito)


if __name__ == "__main__":
    main()
```

**Output:**

```text
25
```

In questo programma:

| Variabile | Namespace di appartenenza |
|---|---|
| `numero` | Locale della funzione `quadrato()` |
| `risultato` | Locale della funzione `quadrato()` |
| `valore` | Locale della funzione `main()` |
| `esito` | Locale della funzione `main()` |

Anche la funzione `main()` possiede un proprio namespace locale, esattamente come tutte le altre funzioni.

## 6.5 Le variabili globali

Una variabile globale è una variabile definita a livello di modulo, al di fuori di qualsiasi funzione.

Una variabile globale può essere letta anche all'interno delle funzioni appartenenti allo stesso modulo, purché il suo nome non sia nascosto da un identificatore locale omonimo.

```python
numero = 100


def mostra_numero():
    print("Valore globale:", numero)


def main():
    mostra_numero()


if __name__ == "__main__":
    main()
```

**Output:**

```text
Valore globale: 100
```

Per leggere il valore di una variabile globale non è necessario utilizzare la parola chiave `global`.

## 6.6 Modificare una variabile globale: la parola chiave `global`

Se desideriamo riassegnare un valore ad una variabile globale dall'interno di una funzione, è necessario utilizzare la parola chiave `global`.

### Esempio – Senza utilizzare `global`

```python
numero = 100


def modifica_numero():
    numero = 200
    print("Valore locale:", numero)


def main():
    modifica_numero()
    print("Valore globale:", numero)


if __name__ == "__main__":
    main()
```

**Output:**

```text
Valore locale: 200
Valore globale: 100
```

L'assegnazione effettuata all'interno della funzione crea una nuova variabile locale, distinta dalla variabile globale.

### Esempio – Utilizzando `global`

```python
numero = 100


def modifica_numero():
    global numero

    numero = 200
    print("Nuovo valore globale:", numero)


def main():
    modifica_numero()
    print("Valore globale:", numero)


if __name__ == "__main__":
    main()
```

**Output:**

```text
Nuovo valore globale: 200
Valore globale: 200
```

La dichiarazione:

```python
global numero
```

indica all'interprete che il nome `numero`, utilizzato all'interno della funzione, fa riferimento alla variabile globale e non ad una nuova variabile locale.

## 6.7 Variabili locali e globali: quale utilizzare?

Sebbene l'utilizzo delle variabili globali sia consentito, un loro utilizzo eccessivo può rendere il programma più difficile da comprendere, verificare e modificare.

È generalmente preferibile utilizzare parametri e valori di ritorno per permettere la comunicazione tra le funzioni.

Ad esempio, invece di modificare direttamente una variabile globale:

```python
numero = 10

def raddoppia():
    global numero
    numero = numero * 2
```

possiamo utilizzare:

```python
def raddoppia(numero):
    return numero * 2
```

Il programma chiamante deciderà come utilizzare il valore restituito.

```python
numero = 10
numero = raddoppia(numero)
```

La seconda soluzione rende la funzione maggiormente indipendente dal resto del programma e ne facilita il riutilizzo.

> **BUONA PRATICA**
>
> Quando possibile, utilizzare variabili locali, parametri e valori di ritorno; limitare l'impiego delle variabili globali ai casi in cui risultino realmente utili.

## 6.8 La visibilità delle variabili nei blocchi `if`, `for` e `while`

In Python le strutture di selezione e di iterazione, a differenza delle funzioni, non introducono un nuovo namespace locale.

Consideriamo il seguente esempio:

```python
if True:
    numero = 10

print(numero)
```

**Output:**

```text
10
```

La variabile `numero` rimane accessibile anche al di fuori del blocco `if`, poiché appartiene allo stesso ambiente di visibilità.

Naturalmente, se il blocco non viene eseguito e la variabile non è stata precedentemente definita, il tentativo di utilizzarla può generare un errore.

---

# 7. Il passaggio dei parametri: oggetti mutabili ed immutabili

## 7.1 Il concetto di riferimento ad un oggetto

In Python i dati sono rappresentati mediante **oggetti**.

Una variabile può essere considerata come un identificatore associato ad un oggetto presente in memoria.

Ad esempio:

```python
numero = 12
```

![Riferimento ad un oggetto](images/11_riferimento_oggetto.svg)

*Figura 11 – Associazione tra una variabile ed un oggetto.*

Quando una variabile viene fornita come argomento ad una funzione, il parametro formale viene inizialmente associato al medesimo oggetto.

Non viene quindi creata automaticamente una copia dell'intero oggetto.

Questo meccanismo viene spesso descritto come passaggio di riferimenti agli oggetti ed è più precisamente noto come **passaggio per condivisione** (*call by sharing*).

### Esempio

```python
def quadrato(formale):
    risultato = formale ** 2
    return risultato


def main():
    attuale = 12
    esito = quadrato(attuale)
    print(esito)


if __name__ == "__main__":
    main()
```

**Output:**

```text
144
```

![Passaggio dei parametri](images/12_passaggio_parametri.svg)

*Figura 12 – Evoluzione dei riferimenti durante la chiamata alla funzione quadrato().*

Durante la chiamata, `attuale` e `formale` sono inizialmente associati allo stesso oggetto. L'elaborazione produce il risultato `144`, che viene restituito alla funzione `main()` ed associato alla variabile `esito`.

Il valore della variabile `attuale` rimane invariato.

## 7.2 Oggetti mutabili ed immutabili

Gli oggetti in Python possono essere suddivisi in due categorie fondamentali.

**Oggetti immutabili (immutable):** oggetti il cui contenuto non può essere modificato dopo la loro creazione. Un'operazione che modifica il valore associato ad una variabile comporta l'associazione della variabile ad un altro oggetto.

**Oggetti mutabili (mutable):** oggetti il cui contenuto può essere modificato anche dopo la loro creazione.

| Tipo di dato | Descrizione | Mutabilità |
|---|---|---|
| `int` | Numero intero | Immutabile |
| `float` | Numero in virgola mobile | Immutabile |
| `bool` | Valore booleano | Immutabile |
| `str` | Stringa | Immutabile |
| `tuple` | Tupla | Immutabile |
| `list` | Lista | Mutabile |
| `dict` | Dizionario | Mutabile |
| `set` | Insieme | Mutabile |

Ai fini della nostra lezione ci concentreremo principalmente sui numeri, sulle stringhe e sulle liste.

## 7.3 Passaggio di un oggetto immutabile ad una funzione

Consideriamo il seguente programma:

```python
def modifica_valore(parametro):
    parametro = 20
    print("Valore interno:", parametro)


def main():
    numero = 10

    print("Prima della chiamata:", numero)
    modifica_valore(numero)
    print("Dopo la chiamata:", numero)


if __name__ == "__main__":
    main()
```

**Output:**

```text
Prima della chiamata: 10
Valore interno: 20
Dopo la chiamata: 10
```

Quando il parametro formale viene riassegnato al valore `20`, viene modificata la sua associazione all'interno del namespace locale della funzione.

La variabile `numero` appartenente alla funzione `main()` continua invece a fare riferimento all'oggetto `10`.

![Oggetto immutabile](images/13_oggetto_immutabile.svg)

*Figura 13 – Riassegnazione di un parametro associato ad un oggetto immutabile.*

Se desideriamo modificare il valore associato alla variabile del programma chiamante, possiamo utilizzare `return` e riassegnare il risultato.

```python
def modifica_valore(parametro):
    parametro = 20
    return parametro


def main():
    numero = 10
    numero = modifica_valore(numero)
    print(numero)


if __name__ == "__main__":
    main()
```

**Output:**

```text
20
```

## 7.4 Passaggio di un oggetto mutabile ad una funzione

Quando viene passata una lista ad una funzione, il parametro formale e la variabile originale fanno inizialmente riferimento alla stessa lista.

Pertanto, eventuali modifiche apportate direttamente al contenuto della lista risultano visibili anche al di fuori della funzione.

```python
def modifica_lista(lista):
    lista[0] = 5
    lista[1] = 10
    lista[2] = 15


def main():
    numeri = [30, 40, 50]

    print("Prima della chiamata:", numeri)
    modifica_lista(numeri)
    print("Dopo la chiamata:", numeri)


if __name__ == "__main__":
    main()
```

**Output:**

```text
Prima della chiamata: [30, 40, 50]
Dopo la chiamata: [5, 10, 15]
```

![Oggetto mutabile](images/14_oggetto_mutabile.svg)

*Figura 14 – Modifica del contenuto di un oggetto mutabile condiviso tra due funzioni.*

In questo esempio la funzione non restituisce esplicitamente alcun valore mediante `return` e non utilizza `print()`.

La funzione svolge comunque un compito ben definito: modifica il contenuto di un oggetto condiviso con il programma chiamante.

Questo rappresenta una delle eccezioni al mantra introdotto nella sezione 4.

## 7.5 Modificare un oggetto non equivale a riassegnare una variabile

Anche quando una funzione riceve un oggetto mutabile, è necessario distinguere tra:

- Modificare direttamente il contenuto dell'oggetto ricevuto.
- Riassegnare il parametro formale ad un altro oggetto.

Consideriamo la seguente funzione:

```python
def modifica_lista(lista):
    lista = [5, 10, 15]


def main():
    numeri = [30, 40, 50]
    modifica_lista(numeri)
    print(numeri)


if __name__ == "__main__":
    main()
```

**Output:**

```text
[30, 40, 50]
```

In questo caso non è stato modificato l'oggetto originale. Il parametro locale `lista` è stato associato ad una nuova lista.

La variabile `numeri` continua a fare riferimento alla lista originale.

## 7.6 Tabella riepilogativa

| Operazione nella funzione | Esempio | Effetto sull'oggetto originale |
|---|---|---|
| Riassegnazione di un parametro numerico | `numero = 20` | Nessuna modifica |
| Riassegnazione di un parametro stringa | `testo = "Ciao"` | Nessuna modifica |
| Modifica di un elemento di una lista | `lista[0] = 20` | La lista viene modificata |
| Aggiunta di un elemento ad una lista | `lista.append(20)` | La lista viene modificata |
| Riassegnazione del parametro ad una nuova lista | `lista = [1, 2, 3]` | Nessuna modifica |

> **RICORDA**
>
> Riassegnare un parametro significa modificare il riferimento associato ad una variabile locale. Modificare direttamente un oggetto mutabile significa invece intervenire sul contenuto dell'oggetto stesso, che può essere condiviso con altre parti del programma.

---

# 8. Modalità di passaggio degli argomenti

## 8.1 Argomenti posizionali (positional arguments)

Gli argomenti posizionali vengono associati ai parametri formali in base alla posizione che occupano nella chiamata della funzione.

```python
def sottrazione(a, b):
    return a - b
```

Consideriamo le seguenti chiamate:

```python
print(sottrazione(10, 5))
print(sottrazione(5, 10))
```

**Output:**

```text
5
-5
```

Nel primo caso il parametro `a` riceve il valore `10` ed il parametro `b` riceve il valore `5`.

Nel secondo caso, invece, l'ordine degli argomenti viene invertito ed il risultato cambia.

Con gli argomenti posizionali è quindi importante rispettare l'ordine previsto nella definizione della funzione.

## 8.2 Argomenti nominali (keyword arguments)

Python consente di specificare esplicitamente il nome del parametro formale al quale associare ciascun argomento.

```python
def sottrazione(a, b):
    return a - b


def main():
    risultato = sottrazione(b=5, a=10)
    print(risultato)


if __name__ == "__main__":
    main()
```

**Output:**

```text
5
```

In questo caso l'ordine degli argomenti nominali non è determinante, poiché viene specificato direttamente il nome del parametro a cui ciascun valore deve essere associato.

![Argomenti posizionali e nominali](images/15_modalita_argomenti.svg)

*Figura 15 – Confronto tra argomenti posizionali ed argomenti nominali.*

È possibile utilizzare entrambe le modalità nella stessa chiamata, rispettando le regole sintattiche di Python.

```python
sottrazione(10, b=5)    # Corretto
```

Nelle normali chiamate, gli argomenti posizionali devono precedere quelli nominali.

```python
sottrazione(a=10, 5)    # Errore di sintassi
```

Inoltre, non è possibile assegnare più di un argomento allo stesso parametro.

```python
sottrazione(10, a=5)    # TypeError
```

## 8.3 Parametri opzionali e valori di default

Durante la definizione di una funzione è possibile associare ad uno o più parametri un valore predefinito, detto **valore di default**.

In questo modo, l'argomento corrispondente potrà essere omesso durante la chiamata della funzione.

### Sintassi

```python
def nome_funzione(parametro_1, parametro_2=valore_default):
    # Istruzioni
```

### Esempio – Messaggio di saluto personalizzato

```python
def saluta(nome, messaggio="Ciao"):
    print(f"{messaggio}, {nome}!")


def main():
    saluta("Mario")
    saluta("Anna", "Buongiorno")
    saluta("Luca", messaggio="Buonasera")


if __name__ == "__main__":
    main()
```

**Output:**

```text
Ciao, Mario!
Buongiorno, Anna!
Buonasera, Luca!
```

Nella prima chiamata non viene fornito un valore per il parametro `messaggio`; pertanto viene utilizzato il valore di default `"Ciao"`.

Nelle successive chiamate il valore di default viene sostituito dall'argomento fornito.

## 8.4 Esempio – Calcolo di una potenza

```python
def potenza(base, esponente=2):
    return base ** esponente


def main():
    print(potenza(5))
    print(potenza(5, 3))
    print(potenza(esponente=4, base=2))


if __name__ == "__main__":
    main()
```

**Output:**

```text
25
125
16
```

La funzione è stata progettata affinché, in assenza del secondo argomento, calcoli il quadrato del numero ricevuto.

### Regole da rispettare

Nelle normali definizioni di funzione che utilizzeremo, i parametri obbligatori devono precedere quelli opzionali.

```python
def funzione(a, b=10):
    ...
```

La seguente definizione, invece, non è valida:

```python
def funzione(a=10, b):
    ...
```

**Errore:**

```text
SyntaxError: non-default argument follows default argument
```

## 8.5 Tabella riepilogativa

| Modalità | Caratteristica | Esempio |
|---|---|---|
| Argomenti posizionali | Associazione in base all'ordine | `potenza(5, 3)` |
| Argomenti nominali | Associazione mediante il nome del parametro | `potenza(esponente=3, base=5)` |
| Argomenti misti | Utilizzo di entrambe le modalità | `potenza(5, esponente=3)` |
| Parametri con valori di default | Possibilità di omettere un argomento | `potenza(5)` |

---

# 9. Organizzazione di un programma mediante funzioni

## 9.1 Dalla programmazione strutturata alla programmazione modulare

Nelle precedenti lezioni abbiamo utilizzato le tre strutture fondamentali della programmazione strutturata:

- Sequenza.
- Selezione.
- Iterazione.

Mediante l'utilizzo delle funzioni possiamo organizzare ulteriormente il codice, raggruppando le istruzioni in unità funzionali autonome.

La programmazione modulare non sostituisce la programmazione strutturata, ma ne estende le possibilità organizzative. Le strutture di sequenza, selezione ed iterazione continuano infatti ad essere utilizzate all'interno delle singole funzioni.

La funzione `main()` assume il compito di coordinare le diverse funzionalità del programma, richiamando le funzioni secondarie secondo l'ordine previsto dall'algoritmo.

Riprendiamo lo schema operativo già utilizzato nelle precedenti lezioni:

**Richiesta → Inserimento → Validazione → Elaborazione → Stampa**

Ciascuna di queste fasi può essere affidata ad una specifica funzione, oppure più fasi strettamente correlate possono essere raggruppate all'interno della stessa funzione.

![Fasi del programma](images/16_fasi_programma.svg)

*Figura 16 – Organizzazione modulare delle principali fasi operative di un programma.*

## 9.2 Progettazione di un programma mediante funzioni

Prima di procedere alla scrittura del codice è opportuno individuare le operazioni che il programma dovrà svolgere.

Per ciascuna funzione sarà necessario stabilire:

1. **Scopo:** quale compito deve svolgere?
2. **Parametri in ingresso:** di quali dati ha bisogno?
3. **Elaborazione:** quali operazioni deve effettuare?
4. **Valore di ritorno:** quale risultato deve eventualmente restituire?
5. **Interazione:** da quale parte del programma verrà richiamata?

Queste informazioni permettono di definire l'interfaccia della funzione ancora prima di implementarne il corpo.

> **BUONA PRATICA**
>
> Quando progetti un programma, prima di scrivere le singole istruzioni, individua le funzioni di cui avrai bisogno e stabilisci quali dati dovranno essere scambiati tra di esse.

## 9.3 Esempio completo – Calcolo dell'area e del perimetro di un cerchio

### Analisi del problema

Realizzare un programma Python che acquisisca da tastiera il raggio di un cerchio, verifichi che sia un numero positivo e calcoli il perimetro e l'area, visualizzandone i risultati.

Le formule matematiche da utilizzare sono:

$$P = 2 \cdot \pi \cdot r$$

$$A = \pi \cdot r^2$$

### Scomposizione del problema

Possiamo individuare quattro sottoproblemi principali.

| Funzione | Parametri | Valore di ritorno | Scopo |
|---|---|---|---|
| `leggi_raggio()` | Nessuno | Raggio valido | Acquisizione e validazione |
| `calcola_perimetro(raggio)` | Raggio | Perimetro | Elaborazione |
| `calcola_area(raggio)` | Raggio | Area | Elaborazione |
| `stampa_risultati(raggio, perimetro, area)` | Raggio, perimetro, area | Nessun risultato significativo | Visualizzazione |

La funzione `main()` avrà il compito di coordinare le quattro operazioni.

![Progettazione cerchio](images/17_progettazione_cerchio.svg)

*Figura 17 – Dipendenze tra le operazioni e scambio dei dati coordinato dalla funzione main(). Le funzioni di calcolo vengono eseguite in sequenza.*

### Implementazione del programma

```python
import math


# Acquisizione e validazione del raggio
def leggi_raggio():
    dato_valido = False

    while not dato_valido:
        try:
            raggio = float(input("Inserisci il raggio: "))
        except ValueError:
            print("Errore: inserire un valore numerico.")
        else:
            if raggio > 0 and math.isfinite(raggio):
                dato_valido = True
            else:
                print("Errore: il raggio deve essere positivo e finito.")

    return raggio


# Calcolo del perimetro
def calcola_perimetro(raggio):
    return 2 * math.pi * raggio


# Calcolo dell'area
def calcola_area(raggio):
    return math.pi * raggio ** 2


# Visualizzazione dei risultati
def stampa_risultati(raggio, perimetro, area):
    print(f"\nRaggio: {raggio:.2f}")
    print(f"Perimetro: {perimetro:.2f}")
    print(f"Area: {area:.2f}")


# Funzione principale
def main():
    raggio = leggi_raggio()
    perimetro = calcola_perimetro(raggio)
    area = calcola_area(raggio)

    stampa_risultati(raggio, perimetro, area)


# Punto di ingresso condizionale
if __name__ == "__main__":
    main()
```

**Esempio di esecuzione:**

```text
Inserisci il raggio: ciao
Errore: inserire un valore numerico.
Inserisci il raggio: -2
Errore: il raggio deve essere positivo e finito.
Inserisci il raggio: 5

Raggio: 5.00
Perimetro: 31.42
Area: 78.54
```

La funzione `math.isfinite()` permette di verificare che il numero acquisito sia finito, escludendo eventuali valori speciali come l'infinito.

### Osservazioni sul programma

La funzione `main()` è costituita da poche istruzioni e permette di comprendere immediatamente la sequenza delle operazioni svolte dal programma.

Ciascuna funzione secondaria svolge uno specifico compito.

La comunicazione tra le funzioni avviene mediante il passaggio dei parametri e la restituzione dei risultati, senza che sia necessario utilizzare variabili globali.

Le funzioni `calcola_perimetro()` e `calcola_area()` sono inoltre indipendenti dalle modalità con cui il raggio viene acquisito e con cui i risultati vengono visualizzati.

Pertanto potrebbero essere riutilizzate anche all'interno di altri programmi.

## 9.4 Esempio completo – Indovina il numero segreto (Guess the Number)

### Analisi del problema

Realizzare un programma Python che simuli un gioco nel quale l'utente deve indovinare un numero intero generato casualmente dal computer, compreso tra 1 e 100.

L'utente dispone di un massimo di 3 tentativi validi per indovinare il numero segreto.

Ad ogni tentativo il programma dovrà verificare la correttezza del dato inserito e, successivamente, confrontarlo con il numero segreto, indicando all'utente se il numero da indovinare è maggiore o minore rispetto a quello inserito.

Il gioco termina quando l'utente indovina il numero segreto oppure esaurisce i tentativi a propria disposizione.

### Scomposizione del problema

Applicando i principi della programmazione modulare, possiamo suddividere il problema nei seguenti sottoproblemi:

| Funzione | Parametri in ingresso | Valore di ritorno | Scopo |
|---|---|---|---|
| `genera_numero_segreto()` | Nessuno | `int` | Genera casualmente il numero segreto. |
| `chiedi_tentativo(numero_tentativi)` | Tentativi rimasti | `int` | Acquisisce e valida il numero inserito dall'utente. |
| `controlla_tentativo(numero_giocatore, numero_segreto)` | Numero inserito e numero segreto | `bool` | Confronta i due numeri e comunica l'esito del tentativo. |
| `gioca()` | Nessuno | `None` | Coordina le diverse fasi del gioco. |

![Organizzazione modulare del gioco Indovina il numero segreto](images/19_progettazione_guess_number.svg)

*Figura 17 bis – Organizzazione modulare del gioco Indovina il numero segreto.*

### Implementazione del programma

```python
import random

# Genera un numero segreto casuale tra 1 e 100.
def genera_numero_segreto():
    return random.randint(1, 100)


# Chiede all'utente di inserire un numero e gestisce eventuali errori di input
def chiedi_tentativo(numero_tentativi):
    while True:
        try:
            numero_giocatore = int(input(f"Tentativi rimasti {numero_tentativi}: "))
        except ValueError:
            print("Il valore inserito deve essere un numero intero!")
            continue
        else:
            if numero_giocatore <= 0 or numero_giocatore > 100:
                print("Range Consentito [1,100]")
                continue
            return numero_giocatore


# Controlla se il tentativo dell'utente è giusto o meno
def controlla_tentativo(numero_giocatore, numero_segreto):
    if numero_giocatore > numero_segreto:
        print(f"Il numero segreto è minore di {numero_giocatore}")
        return False
    elif numero_giocatore < numero_segreto:
        print(f"Il numero segreto è maggiore di {numero_giocatore}")
        return False
    else:
        print(f"Bravo hai indovinato, il numero segreto era {numero_segreto}")
        return True


# Funzione principale per gestire il gioco.
def gioca():
    numero_segreto = genera_numero_segreto()
    numero_tentativi = 3

    print("Indovina il numero segreto compreso tra 1 e 100 in 3 tentativi!")

    while numero_tentativi > 0:
        numero_giocatore = chiedi_tentativo(numero_tentativi)

        if controlla_tentativo(numero_giocatore, numero_segreto):
            break

        numero_tentativi -= 1

    if numero_tentativi == 0:
        print(f"Tentativi Terminati!\nHai perso, il numero segreto era {numero_segreto}")


# Avvia il gioco
if __name__ == "__main__":
    gioca()
```

### Esempio di esecuzione – Vittoria

```text
Indovina il numero segreto compreso tra 1 e 100 in 3 tentativi!
Tentativi rimasti 3: 50
Il numero segreto è maggiore di 50
Tentativi rimasti 2: 75
Il numero segreto è minore di 75
Tentativi rimasti 1: 63
Bravo hai indovinato, il numero segreto era 63
```

### Esempio di esecuzione – Sconfitta e validazione dei dati

```text
Indovina il numero segreto compreso tra 1 e 100 in 3 tentativi!
Tentativi rimasti 3: ciao
Il valore inserito deve essere un numero intero!
Tentativi rimasti 3: 150
Range Consentito [1,100]
Tentativi rimasti 3: 50
Il numero segreto è minore di 50
Tentativi rimasti 2: 25
Il numero segreto è maggiore di 25
Tentativi rimasti 1: 35
Il numero segreto è maggiore di 35
Tentativi Terminati!
Hai perso, il numero segreto era 42
```

### Osservazioni sul programma

In questo esempio vengono utilizzati congiuntamente diversi concetti già affrontati durante le precedenti lezioni di programmazione in Python.

| Concetto | Applicazione nel programma |
|---|---|
| Importazione di moduli | Utilizzo del modulo `random` per la generazione di numeri casuali. |
| Iterazione indefinita | Ripetizione dei tentativi e delle operazioni di acquisizione. |
| Selezione | Confronto tra il numero inserito ed il numero segreto. |
| Gestione delle eccezioni | Intercettazione degli errori durante la conversione dei dati mediante `try-except-else`. |
| Validazione | Verifica del tipo e dell'intervallo di appartenenza del dato inserito. |
| `continue` | Interruzione dell'iterazione corrente e passaggio alla successiva. |
| `break` | Terminazione anticipata del ciclo in caso di vittoria. |
| Funzioni | Suddivisione del programma in unità funzionali. |
| Parametri | Trasmissione dei dati alle funzioni. |
| Valori di ritorno | Restituzione di numeri interi e valori booleani. |
| Variabili locali | Gestione indipendente dei dati nelle singole funzioni. |

### Utilizzo del valore di ritorno all'interno di una condizione

Particolarmente interessante è la funzione `controlla_tentativo()`, la quale restituisce un valore booleano (`True` o `False`) in base all'esito del confronto.

Questo permette di utilizzare direttamente la chiamata alla funzione all'interno della condizione di una struttura di selezione.

```python
if controlla_tentativo(numero_giocatore, numero_segreto):
    break
```

Tale struttura equivale a scrivere:

```python
esito = controlla_tentativo(numero_giocatore, numero_segreto)

if esito == True:
    break
```

Nel primo caso il valore restituito dalla funzione viene utilizzato direttamente per valutare la condizione, senza ricorrere ad una variabile intermedia.

Se la funzione restituisce `True`, viene eseguita l'istruzione `break` ed il ciclo termina anticipatamente; se invece restituisce `False`, il programma prosegue decrementando il numero dei tentativi disponibili.

### La validazione dei dati ed il contatore dei tentativi

La funzione `chiedi_tentativo()` si occupa autonomamente dell'acquisizione e della validazione del dato.

L'istruzione `return` viene raggiunta soltanto quando il numero inserito risulta valido.

Questo permette di evitare che un errore di inserimento comporti la perdita di uno dei tentativi a disposizione dell'utente.

La funzione principale riceve quindi esclusivamente dati già validati, senza doversi occupare direttamente delle operazioni di controllo dell'input.

### La denominazione della funzione principale

In questo esempio la funzione principale è stata denominata `gioca()` anziché `main()`.

Come già anticipato, l'utilizzo del nome `main()` rappresenta una convenzione di programmazione e non un obbligo sintattico del linguaggio Python.

È quindi possibile utilizzare un nome differente, purché il punto di ingresso condizionale richiami correttamente la funzione scelta.

```python
if __name__ == "__main__":
    gioca()
```

> **OSSERVAZIONE**
>
> La funzione principale coordina l'esecuzione delle funzioni secondarie, senza occuparsi direttamente di tutte le operazioni necessarie al funzionamento del programma.
>
> La suddivisione del codice in funzioni rende il programma maggiormente leggibile, manutenibile e facilmente modificabile, evidenziando concretamente i vantaggi della programmazione modulare.

---

# 10. Cenni alle funzioni ricorsive

## 10.1 Il concetto di ricorsione

Una funzione può richiamare altre funzioni all'interno del proprio corpo.

In alcuni casi è possibile che una funzione richiami sé stessa.

> **DEFINIZIONE – RICORSIONE**
>
> La ricorsione è una tecnica di programmazione attraverso la quale una funzione richiama sé stessa, generalmente per risolvere un problema riconducendolo ad una versione più semplice del medesimo problema.

Le funzioni che utilizzano tale tecnica vengono definite **funzioni ricorsive**.

La ricorsione permette di affrontare alcuni problemi ripetitivi senza ricorrere necessariamente alle tradizionali strutture di iterazione.

## 10.2 Caso base e passo ricorsivo

All'interno di una funzione ricorsiva possiamo generalmente individuare due elementi fondamentali.

| Elemento | Descrizione |
|---|---|
| Caso base | Condizione che permette di terminare la ricorsione senza effettuare ulteriori chiamate. |
| Passo ricorsivo | Chiamata della funzione a sé stessa, utilizzando dati che dovrebbero avvicinare il problema al caso base. |

Una funzione ricorsiva deve essere progettata in modo tale che le chiamate successive possano raggiungere il caso base.

In caso contrario, la funzione potrebbe continuare a richiamare sé stessa fino al raggiungimento del limite di profondità della ricorsione previsto da Python, generando un errore `RecursionError`.

## 10.3 Esempio – Calcolo del fattoriale di un numero

Il fattoriale di un numero intero non negativo $n$, indicato mediante la notazione $n!$, corrisponde al prodotto di tutti i numeri interi positivi compresi tra 1 ed $n$.

Ad esempio:

$$5! = 5 \cdot 4 \cdot 3 \cdot 2 \cdot 1 = 120$$

Per definizione:

$$0! = 1$$

Possiamo esprimere il fattoriale anche mediante una definizione ricorsiva:

$$
n! =
\begin{cases}
1 & \text{se } n=0\\
n\cdot(n-1)! & \text{se } n>0
\end{cases}
$$

### Implementazione mediante una funzione ricorsiva

```python
def fattoriale(n):
    if n == 0:
        return 1
    else:
        return n * fattoriale(n - 1)


def main():
    risultato = fattoriale(5)
    print("Il fattoriale è:", risultato)


if __name__ == "__main__":
    main()
```

**Output:**

```text
Il fattoriale è: 120
```

La funzione è progettata per ricevere esclusivamente numeri interi non negativi.

L'istruzione:

```python
return 1
```

rappresenta il caso base.

L'istruzione:

```python
return n * fattoriale(n - 1)
```

rappresenta invece il passo ricorsivo, poiché contiene una nuova chiamata alla funzione `fattoriale()` con un argomento progressivamente più piccolo.

Per comprendere il meccanismo generale, consideriamo una chiamata con argomento `3`.

![Ricorsione](images/18_ricorsione.svg)

*Figura 18 – Rappresentazione semplificata delle chiamate ricorsive e della restituzione dei risultati nel calcolo del fattoriale.*

La funzione continua a richiamare sé stessa con un valore progressivamente più piccolo fino a raggiungere il caso base.

Raggiunto tale caso, le chiamate terminano progressivamente, restituendo i risultati delle elaborazioni in sospeso fino ad ottenere il risultato finale.

## 10.4 Iterazione e ricorsione

Molti problemi risolvibili mediante ricorsione possono essere affrontati anche utilizzando una struttura di iterazione.

Ad esempio, il fattoriale può essere calcolato utilizzando il ciclo `for`, già affrontato durante le precedenti lezioni.

```python
def fattoriale(n):
    risultato = 1

    for i in range(1, n + 1):
        risultato = risultato * i

    return risultato


def main():
    risultato = fattoriale(5)
    print("Il fattoriale è:", risultato)


if __name__ == "__main__":
    main()
```

**Output:**

```text
Il fattoriale è: 120
```

| Caratteristica | Iterazione | Ricorsione |
|---|---|---|
| Meccanismo | Ripetizione di un blocco di istruzioni | Ripetizione mediante chiamate a funzione |
| Strumenti | Cicli `for` e `while` | Funzioni che richiamano sé stesse |
| Terminazione | Condizione del ciclo o esaurimento degli elementi da iterare | Raggiungimento del caso base |
| Gestione delle chiamate | Non richiede nuove chiamate ricorsive | Richiede la gestione delle chiamate in sospeso |

La scelta tra una soluzione iterativa ed una soluzione ricorsiva dipende dalla natura del problema e dalle caratteristiche dell'algoritmo.

**Per il momento è sufficiente comprendere il concetto generale di ricorsione, riconoscere una funzione ricorsiva ed individuarne il caso base ed il passo ricorsivo.**

---

# Riepilogo finale della lezione

| Concetto | Descrizione |
|---|---|
| Funzione | Blocco di istruzioni riutilizzabile progettato per svolgere uno specifico compito. |
| Programmazione modulare | Scomposizione di un problema complesso in sottoproblemi più semplici. |
| `def` | Parola chiave utilizzata per definire una funzione. |
| Chiamata | Operazione attraverso la quale viene richiesta l'esecuzione di una funzione. |
| Parametro formale | Identificatore presente nell'intestazione della definizione della funzione. |
| Parametro attuale | Argomento fornito al momento della chiamata. |
| Black box | Modello secondo cui è possibile utilizzare una funzione conoscendone l'interfaccia, senza conoscerne l'implementazione. |
| `print()` | Funzione built-in utilizzata per visualizzare informazioni. |
| `return` | Istruzione che termina una funzione e restituisce un valore al programma chiamante. |
| `None` | Valore restituito implicitamente da una funzione che termina normalmente senza un valore di ritorno esplicito. |
| Namespace | Ambiente nel quale vengono registrate le associazioni tra nomi ed oggetti. |
| Scope | Campo di visibilità di un identificatore. |
| Variabile locale | Variabile definita nel namespace locale di una funzione. |
| Variabile globale | Variabile definita a livello di modulo. |
| `global` | Parola chiave che permette di riferirsi al nome globale anche nelle operazioni di assegnazione all'interno di una funzione. |
| Oggetto mutabile | Oggetto il cui contenuto può essere modificato. |
| Oggetto immutabile | Oggetto il cui contenuto non può essere modificato. |
| Argomento posizionale | Argomento associato al parametro in base alla posizione. |
| Argomento nominale | Argomento associato esplicitamente al nome del parametro. |
| Valore di default | Valore predefinito di un parametro opzionale. |
| `main()` | Funzione principale che coordina l'esecuzione del programma. |
| Punto di ingresso condizionale | Struttura che consente di eseguire determinate istruzioni quando il file è utilizzato come programma principale. |
| Ricorsione | Tecnica attraverso la quale una funzione richiama sé stessa. |

## Modello di riferimento per i futuri programmi Python

```python
# Importazione degli eventuali moduli


# Definizione delle funzioni secondarie
def funzione_1():
    ...


def funzione_2(parametro):
    ...


# Definizione della funzione principale
def main():
    # Chiamata delle funzioni
    ...


# Punto di ingresso condizionale
if __name__ == "__main__":
    main()
```

> **Le cinque domande da porsi prima di scrivere una funzione**
>
> 1. Quale compito deve svolgere la funzione?
> 2. Quali dati deve ricevere in ingresso?
> 3. Quali operazioni deve effettuare?
> 4. Deve visualizzare o restituire un risultato?
> 5. Da quale parte del programma verrà richiamata?
>
> **Prima progetta la funzione, poi implementala.**

---

*Fine della dispensa.*
