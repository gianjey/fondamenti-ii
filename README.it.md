# Fondamenti di Informatica II e Lab - UNIMORE

[English](README.md) | **Italiano**

## Informazioni su questo repository

Questo è un fork di [prittt/fondamenti-ii](https://github.com/prittt/fondamenti-ii), di Federico Bolelli (licenza BSD 3-Clause, copyright 2020-2021). Contiene il materiale didattico del corso "Fondamenti di Informatica II e Lab" del Corso di Laurea Triennale in Ingegneria Informatica dell'Università degli Studi di Modena e Reggio Emilia (UNIMORE): le "primitive" in C di liste, alberi e heap viste a lezione e usate nelle esercitazioni. Il README originale è in italiano; anche i commenti nei sorgenti sono in italiano.

Cosa contiene il repository:

- Cinque strutture dati, ciascuna in una cartella con un'unica implementazione generica (un file `.h` e un file `.c`) che non dipende dal tipo degli elementi:
  - `list`: lista semplicemente concatenata.
  - `doublelist`: lista doppiamente concatenata.
  - `tree`: albero binario.
  - `minheap`: min-heap binario basato su array.
  - `maxheap`: max-heap binario basato su array (presente nel repository, anche se le tabelle del README originale non lo elencano).
- `elemtype/`: la definizione di `ElemType`, il tipo degli elementi, e delle sue funzioni, per quattro tipi di dato: `int`, `char`, `int_vector` (un vettore di `int`) e `point2d` (un punto con due coordinate). Una struttura dati va compilata insieme a una di queste.
- Sottocartelle `examples` (ad esempio `list/int/examples`): 24 programmi di esempio `.c` in tutto che usano le primitive, come inserimento ordinato, iterazione, copia, caricamento di una lista da file di testo, costruzione di un albero da un vettore, heapify e heapsort.
- `CMakeLists.txt` e `CMakeLists.examples.inc.txt`: il progetto CMake (versione minima 3.0.0). Per ogni coppia di struttura dati e tipo di elemento definisce una libreria, e per ogni esempio un eseguibile collegato a essa.
- `doc/`, `scripts/`, le cartelle `doxygen` e `.github/workflows/doc.yml`: ciò che l'autore originale usa per generare la documentazione Doxygen e i file zip e per pubblicarli su GitHub Pages. I link alla documentazione e ai download nel README originale puntano al sito dell'autore originale.

Verifica di compilazione (29 dicembre 2026, CMake 4.3.1 con il generatore "MinGW Makefiles" e MinGW gcc 15.2 su Windows). CMake 4 rifiuta un progetto la cui versione minima è inferiore alla 3.5, quindi per la configurazione serve l'opzione `-DCMAKE_POLICY_VERSION_MINIMUM=3.5`; `CMakeLists.txt` non è stato modificato. Con quell'opzione le 9 librerie e i 24 esempi compilano, e tutti gli esempi vengono eseguiti (ai tre esempi `insert_ord` è stato dato un numero in input). Per arrivarci, in questo fork sono stati corretti tre esempi che gcc 15 rifiuta: `doublelist/int/examples/iterate.c` (righe 62 e 67) metteva il puntatore restituito da `DListGetHeadValue` in una variabile che non è un puntatore, e `list/char/examples/iterate.c` e `list/char/examples/copy.c` costruivano una lista di `char` da un vettore di `int`, ora un vettore di `ElemType` come in `additional_op.c` della stessa cartella. La documentazione Doxygen e gli script non sono stati eseguiti.

Alcuni degli esempi, eseguiti il 30 dicembre 2026 dalla build qui sopra (gli eseguibili prendono il nome dalla libreria e dall'esempio):

| | |
|---|---|
| <img src="images/examples-list-tree.png" alt="Output degli esempi additional_op (lista di int), show (lista di point2d) e tree_from_vector (albero binario)" width="560"><br>`list/int/examples/additional_op.c` (accodamento, copia e rimozione su una lista di `int`), `list/point2d/examples/show.c` e `tree/int/examples/tree_from_vector.c` (l'albero stampato in pre-ordine, in ordine e in post-ordine, prima vuoto e poi costruito da un vettore) | <img src="images/examples-heap.png" alt="Output degli esempi heapify e heapsort sul min-heap e sul max-heap" width="300"><br>`heapify.c` e `heapsort.c` di `minheap/int/examples`, e `heapsort.c` di `maxheap/int/examples`: lo heap costruito da un vettore, poi gli stessi dati dopo heapsort |

Il README originale, in italiano, si trova in [README.md](README.md), dopo la sezione in inglese che corrisponde a questa.
