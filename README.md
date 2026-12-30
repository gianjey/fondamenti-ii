<p align="center">
  <img width="300" src="doc/logo/logo_big.png">
</p>

# Fondamenti di Informatica II e Lab - UNIMORE

**English** | [Italiano](README.it.md)

## About this repository

This is a fork of [prittt/fondamenti-ii](https://github.com/prittt/fondamenti-ii), by Federico Bolelli (BSD 3-Clause license, copyright 2020-2021). It holds the teaching material of the course "Fondamenti di Informatica II e Lab" (Fundamentals of Computer Science II and Lab) of the Computer Engineering bachelor's degree at the University of Modena and Reggio Emilia (UNIMORE): the C "primitives" for lists, trees and heaps shown in the lectures and used in the lab exercises. The original README, below, is in Italian; the comments in the sources are in Italian too.

What the repository contains:

- Five data structures, each in a folder with one generic implementation (a `.h` and a `.c` file) that does not depend on the type of the elements:
  - `list`: singly linked list.
  - `doublelist`: doubly linked list.
  - `tree`: binary tree.
  - `minheap`: array-based binary min-heap.
  - `maxheap`: array-based binary max-heap (present in the repository, although the tables of the original README do not list it).
- `elemtype/`: the definition of `ElemType`, the type of the elements, and of its functions, for four data types: `int`, `char`, `int_vector` (a vector of `int`) and `point2d` (a point with two coordinates). A data structure must be compiled together with one of these.
- `examples` subfolders (for instance `list/int/examples`): 24 `.c` example programs in all that use the primitives, such as ordered insertion, iteration, copying, loading a list from a text file, building a tree from a vector, heapify and heapsort.
- `CMakeLists.txt` and `CMakeLists.examples.inc.txt`: the CMake project (minimum version 3.0.0). For every pair of data structure and element type it defines a library, and for every example an executable linked to it.
- `doc/`, `scripts/`, the `doxygen` folders and `.github/workflows/doc.yml`: what the original author uses to generate the Doxygen documentation and the zip files and to publish them on GitHub Pages. The links to the documentation and to the downloads in the original README point to the original author's site.

Build check (29 December 2026, CMake 4.3.1 with the "MinGW Makefiles" generator and MinGW gcc 15.2 on Windows). CMake 4 refuses a project whose minimum version is lower than 3.5, so the configuration needs the option `-DCMAKE_POLICY_VERSION_MINIMUM=3.5`; `CMakeLists.txt` was not changed. With that option the 9 libraries and the 24 examples build, and all the examples run (the three `insert_ord` examples were given a number as input). To get there, three examples that gcc 15 rejects were corrected in this fork: `doublelist/int/examples/iterate.c` (lines 62 and 67) stored the pointer returned by `DListGetHeadValue` in a variable that is not a pointer, and `list/char/examples/iterate.c` and `list/char/examples/copy.c` built a list of `char` from a vector of `int`, now a vector of `ElemType` as in `additional_op.c` of the same folder. The Doxygen documentation and the scripts were not run.

Some of the examples, run on 30 December 2026 from the build above (the executables are named after the library and the example):

| | |
|---|---|
| <img src="images/examples-list-tree.png" alt="Output of the examples additional_op (list of int), show (list of point2d) and tree_from_vector (binary tree)" width="560"><br>`list/int/examples/additional_op.c` (append, copy and removal on a list of `int`), `list/point2d/examples/show.c` and `tree/int/examples/tree_from_vector.c` (the tree printed in pre-order, in-order and post-order, first empty and then built from a vector) | <img src="images/examples-heap.png" alt="Output of the heapify and heapsort examples on the min-heap and on the max-heap" width="300"><br>`heapify.c` and `heapsort.c` of `minheap/int/examples`, and `heapsort.c` of `maxheap/int/examples`: the heap built from a vector, then the same data after heapsort |

---
[![License](https://img.shields.io/github/license/prittt/fondamenti-ii)](https://github.com/prittt/fondamenti-ii/blob/master/LICENSE)
[![Docs](https://readthedocs.org/projects/pip/badge/?version=latest&style=flat)](https://github.com/prittt/fondamenti-ii/blob/master/README.md#doc)
[![Build Status](https://travis-ci.com/prittt/fondamenti-ii.svg?token=uFxAjG3MrtqGf83nu4qz&branch=master)](https://travis-ci.com/prittt/fondamenti-ii)

<p align="justify">
Questo repository è principalmente rivolto agli studenti di Fondamenti di Informatica II e Lab del Corso di Laurea Triennale in Ingegneria Informatica del Dipartimento di Ingegneria "Enzo Ferrari" dell'Università degli Studi di Modena e Reggio Emilia. Il repository contiene le primitive di liste, alberi e heap viste a lezione ed usate per le esercitazioni.
</p>

<p align="justify">
La struttura del progetto è la seguente: 
</p>

```
.
├── elemtype
|   ├── int
|   |   ├── elemtype.h
|   |   ├── elemtype.c
|   ├── char
|   |   ├── elemtype.h
|   |   ├── elemtype.c
|   ├── int_vector
|   |   ├── elemtype.h
|   |   ├── elemtype.c
|   ├── ...
├── list
|   ├── int
|   |   ├── examples
|   |   |   ├── ins_ord.c
|   |   |   ├── iterate.c
|   ├── int_vector
|   |   ├── examples
|   |   |   ├── iterate.c
|   ├── list.h
|   ├── list.c
├── tree
├── minheap
├── ...

```

<p align="justify">
Come potete notare, il codice relativo ad una specifica struttura dati si trova in una sottocartella con lo stesso nome: <code>list</code>, <code>tree</code>, <code>minheap</code>. Per ognuna di queste viene fornita un'unica implementazione generica che non dipende dal tipo di dato. Le dichiarazioni e le definizioni di <code>ElemType</code> per uno specifico tipo di dato le trovate in sottocartelle di <code>elemtype</code>, rispettivamente nei file <code>.h</code> e <code>.c</code>. Le implementazioni di liste, alberi, e heap devono essere accompagnate da un'implementazione specifica di <code>ElemType</code> per funzionare correttamente.
</p>

<p align="justify">
Ad esempio, nella cartella <code>list</code> troviamo i file <code>list.h</code> e <code>list.c</code> che forniscono l'implementazione delle liste e che dovranno essere accompagnati dalla definizione di <code>ElemType</code> e dall'implementazione delle funzioni a esso associate. Se vogliamo utilizzizare liste di <code>int</code>, ad esempio, avremo bisogno anche dei file <code>elemtype>int>elemtype.h</code> e <code>elemtype>int>elemtype.c</code>.
</p>

<p align="justify">
Nelle sottocartelle <code>examples</code> sono disponibili dei file <code>.c</code> contenenti delle funzioni di esempio di utilizzo delle primitive.
</p>

<p align="justify">
Il restante materiale è utilizzato per la gestione del repository: generazione automatica della documentazione, generazione del progetto, ecc e può essere pertanto ignorato. Nel seguito di questa pagina troverete i link alla documentazione delle primitive e i link per il download diretto di primitive specifiche, ovvero primitive accompagnate ad una specifica implementazione di <code>ElemType</code>. 
</p>

<h2>Funzioni Primitive e <a name="doc">Documentazione</a></h2>

<p align="justify">
In questa sezione vengono forniti i link per il download diretto delle funzioni primitive di diverse strutture dati, eventualmente accompagnate dai file che definiscono e implementano l'<code>ElemType</code> per uno specifico tipo di dato. Vengono inoltre forniti i link alle pagine web contenenti la documentazione.
</p>

### Liste (Singly Linked List) 

| Tipo di Dato | Documentazione | Sorgente           | 
|:------------:|:--------------:|:------------------:|
| no elemtype <br/> (solo liste)  | <a href="https://prittt.github.io/fondamenti-ii/list/html/list_8h.html">list.html</a> | <a href="https://prittt.github.io/fondamenti-ii/list/list.zip">list.zip</a> |
| `int`        | <a href="https://prittt.github.io/fondamenti-ii/list/int/html/index.html">list_int.html</a> | <a href="https://prittt.github.io/fondamenti-ii/list/int/list_int.zip">list_int.zip</a> |
| `char`        | <a href="https://prittt.github.io/fondamenti-ii/list/char/html/index.html">list_char.html</a> | <a href="https://prittt.github.io/fondamenti-ii/list/char/list_char.zip">list_char.zip</a> |
| `int-vector` | <a href="https://prittt.github.io/fondamenti-ii/list/int_vector/html/index.html">list_int_vector.html</a> | <a href="https://prittt.github.io/fondamenti-ii/list/int_vector/list_int_vector.zip">list_int_vector.zip</a> |
| `point2d` | <a href="https://prittt.github.io/fondamenti-ii/list/point2d/html/index.html">list_point2d.html</a> | <a href="https://prittt.github.io/fondamenti-ii/list/point2d/list_point2d.zip">list_point2d.zip</a> |

### Liste (Doubly Linked List) 

| Tipo di Dato | Documentazione | Sorgente           | 
|:------------:|:--------------:|:------------------:|
| no elemtype <br/> (solo liste)  | <a href="https://federicobolelli.it/fondamenti-ii/doublelist/int/html/doublelist_8h.html">doublelist.html</a> | <a href="https://prittt.github.io/fondamenti-ii/doublelist/doublelist.zip">doublelist.zip</a> |
| `int`        | <a href="https://prittt.github.io/fondamenti-ii/doublelist/int/html/index.html">doublelist_int.html</a> | <a href="https://prittt.github.io/fondamenti-ii/doublelist/int/doublelist_int.zip">doublelist_int.zip</a> |

### Alberi (Binary Tree)

| Tipo di Dato | Documentazione | Sorgente           |       
|:------------:|:--------------:|:------------------:|
| no elemtype <br/> (solo alberi) | <a href="https://prittt.github.io/fondamenti-ii/tree/html/tree_8h.html">tree.html</a> | <a href="https://prittt.github.io/fondamenti-ii/tree/tree.zip">tree.zip</a> |
| `int`        | <a href="https://prittt.github.io/fondamenti-ii/tree/int/html/index.html">tree_int.html</a> | <a href="https://prittt.github.io/fondamenti-ii/tree/int/tree_int.zip">tree_int.zip</a> |
| `char`        | <a href="https://prittt.github.io/fondamenti-ii/tree/char/html/index.html">tree_char.html</a> | <a href="https://prittt.github.io/fondamenti-ii/tree/char/tree_char.zip">tree_char.zip</a> |

### Min-Heap (Array-Based Binary Min-Heap)

| Tipo di Dato | Documentazione | Sorgente           |       
|:------------:|:--------------:|:------------------:|
| no elemtype <br/> (solo heap) | <a href="https://prittt.github.io/fondamenti-ii/minheap/html/minheap_8h.html">minheap.html</a> | <a href="https://prittt.github.io/fondamenti-ii/minheap/minheap.zip">minheap.zip</a> |
| `int`        | <a href="https://prittt.github.io/fondamenti-ii/minheap/int/html/index.html">minheap_int.html</a> | <a href="https://prittt.github.io/fondamenti-ii/minheap/int/minheap_int.zip">minheap_int.zip</a> |


### ElemType Only

| Tipo di Dato | Documentazione | Sorgente           |       
|:------------:|:--------------:|:------------------:|
| `int`        | <a href="https://prittt.github.io/fondamenti-ii/elemtype/int/html/elemtype_8h.html">elemtype_int.html</a> | <a href="https://prittt.github.io/fondamenti-ii/elemtype/int/elemtype_int.zip">elemtype_int.zip</a> |
| `char`       | <a href="https://prittt.github.io/fondamenti-ii/elemtype/char/html/elemtype_8h.html">elemtype_char.html</a> | <a href="https://prittt.github.io/fondamenti-ii/elemtype/char/elemtype_char.zip">elemtype_char.zip</a> |
| `int-vector` | <a href="https://prittt.github.io/fondamenti-ii/elemtype/int_vector/html/elemtype_8h.html">elemtype_int_vector.html</a> | <a href="https://prittt.github.io/fondamenti-ii/elemtype/int_vector/elemtype_int_vector.zip">elemtype_int_vector.zip</a> |
| `point2D` | <a href="https://prittt.github.io/fondamenti-ii/elemtype/point2d/html/elemtype_8h.html">elemtype_point2d.html</a> | <a href="https://prittt.github.io/fondamenti-ii/elemtype/point2d/elemtype_point2d.zip">elemtype_point2d.zip</a> |

