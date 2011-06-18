## Semestrul 1

## Examene

Materie                                            |                Data                    |           Sala
---------------------------------------------------|----------------------------------------|----------------------------|
<del> [Geometrie Computațională][GC] </del>        |    <del> 20 ianuarie, ora 10 </del>    |    <del> Amf. III </del>
<del> [Calculabilitate și complexitate][CC] </del> |    <del> 25 ianuarie, ora 10 </del>    |    <del> Amf. II  </del>
<del> [Sisteme de operare][SO] [★][SO_WIKI] </del> |    <del> 28 ianuarie, ora [**14**][PDF] </del>| <del> Amf. II </del>
<del> [Probabilități][P] </del>                    |    <del> 3 februarie, ora 14 </del>    |    <del> Amf. Parter </del>

### Subiecte date

**Sisteme de operare:**

I.   Viteza de transmisie în rețea este de 1Mb/s. În cât timp se vor transfera 10Tb?  
II.  Numiți 5 tipuri de fișiere UNIX.  
III. Enunțați 5 caracteristici memorate de un i-nod UNIX.  
IV.  Enunțați 5 tipuri de periferice.  
V. Se consideră definiția
```c
  typedef struct
  {
      char name[NAME_MAX];
      struct stat st;
  } MYSTR;
```

Scrieți o funcție C
```c
  MYSTR *myFunct(char *dir, int *n)
```

care construiește un vector de structuri `MYSTR` ce conțin fiecare numele fișierelor și caracteristicile i-nodurilor din directorul cu numele `dir`. `n` (va) comtinre *(sic)* numărul de elemente din `vec`. Se întoarce `NULL` în caz de eroare. 
(**[[Rezolvare|https://github.com/aliasbind/Sesiune/wiki/Sisteme-de-Operare#9]]**)

VI. Scrieți o funcție C
```c
double myFunct(char *f, double *vec, int n, int *err)
```

unde `f` este numele unui fișier ce conține în format binar elemente de tip double, iar `n` numărul de elemente din `vec`.
Funcția returnează produsul scalar dintre `vec` și vectorul format din primele `n` elemente din `f`. Dacă sunt mai puțin de `n` elemente în `f`, atunci elementele lipsă vor fi considerate ca având valoarea `0.0`. `err` este parametru de ieșire și va avea valoarea `0` în caz de success și `-1` în caz de eroare.
(**[[Rezolvare|https://github.com/aliasbind/Sesiune/wiki/Sisteme-de-Operare#10]]**)
***

**Probabilități:**

**I**.

1. Se aruncă 2 zaruri
    1. Care e probabilitatea ca suma obținută să fie mai mare (>) ca 5?
    2. Dar probabilitatea ca minimul numerelor să fie impar?
    3. Cunoscând că suma obținută e mai mare ca 5, care e probabilitatea ca minimul numărului sa fie impar?
2. O urnă are 3 bile albe și 7 negre. Se extrag, pe rând, 3 bile cu întoarcere. Fie X numărul bilelor albe extrase. Aflați repartiția, media și dispersia lui X.

3.  
    1. Aflați \( a \in \mathbb{R} \) astfel încât \( \rho(x) = 
                                              \left\{ 
                                                  \begin{array}{rr}
                                                     \displaystyle\frac{a}{\sqrt{1-x^2}}, \quad x \in (-1, 1) \\\
                                                     0,                      \quad x \in \mathbb{R} \setminus (-1, 1) \\\
                                                  \end{array}
                                              \right. 
         \) să fie densitatea de repartiție a unei variabile aleatoare \( X \).
    2. Pentru \( a \) găsit anterior, aflați media și funcția de repartiție a lui \( X \).

**II**.

1. Definiți:
    1. Probabilitate finit aditivă
    2. Corp borelian generat de o familie de submulțimi
    3. Evenimente independente
2. Enunțați:
    1. Formula lui Poincare
    2. Schema bilei neîntoarse
    3. Inegalitatea lui Marcov
3. Demonstrați inegalitatea lui Marcov

## Verificări
Materie                                      |                Data                    |           Sala             
---------------------------------------------|----------------------------------------|--------------------------
<del> Tehnici Web [★][TW] </del>             | <del> 3-11 ianuarie, ora 9 / 11 </del> | <del> 221A / 308 </del> 
<del> Tehnici Avansate de Programare </del>  | <del> 12 ianuarie, ora 10 </del>       | <del> Amf. III </del> 

## Restanțe
Materie                |         Data                      |      Grupa           |         Sala            
-----------------------|-----------------------------------|----------------------|-------------------------
<del> Algebră 1 </del> |  <del> 1 februarie, ora 14 </del> | <del> 143 144 </del> | <del> Amf. Parter </del>
                       |  <del> 2 februarie, ora 14 </del> | <del> 141 142 </del> | <del> Amf. II </del>       
<del> Logică </del>    |  <del> 20 ianuarie, ora 11 </del> | <del> 142 </del>     | <del> 219 </del>
                       |  <del> 21 ianuarie, ora 8  </del> | <del> 143 144 </del> | <del> 219 </del>
                       |  <del> 21 ianuarie, ora 11 </del> | <del> 141 </del>     | <del> 219 </del>

## News

### 25-26 Ianuarie 2011
Am pus niște probleme rezolvate la Sisteme de Operare [[aici|Sisteme-de-Operare]] și câte ceva despre Pointeri [[aici|Pointeri]].

### 10 Ianuarie 2011
Am adăugat niște probleme rezolvate la SO [[aici|https://github.com/aliasbind/Sesiune/tree/master/an2/SO/probleme%20rezolvate]]. Toate problemele (mai puțin A2) au primit binecuvântarea d-lui Drăgulici.

## Semestrul 2

## Examene

**Materie**                                    |                **Data**               | **Sala**
-----------------------------------------------|---------------------------------------|---------
<del> [Inteligență Artificială][IA] </del>     | <del> Marți, 31 mai, ora 12:00 </del> | <del> Amf. I </del>   
<del>[Metode de dezvoltare software][MDS] [★][MDSM]</del> | <del> Duminică, 5 iunie, ora 14:00 </del> |   <del> Amf. I </del>   
<del> Programare Logică </del>                 | <del> Vineri, 10 iunie, ora 14:00 </del> | <del> Amf. I </del>  
<del> [Baze de date][BD] </del>                | <del> Vineri, 17 iunie, ora 9:00 </del> | <del> Amf. I </del>   

**[[Sursa (PDF)|http://fmi.unibuc.ro/ro/pdf/2011/examene/mai-iunie/Programare_examene_anul%20II_sesiunea_22_mai-19_iunie_2011.pdf]]**
## Verificări

**Materie**             |                   **Data**                    |         **Sala**
------------------------|-----------------------------------------------|-------------------------
<del> Statistică </del> | <del> Joi, 19 mai, ora 14:00 (la curs) </del> | <del> Amf. Parter </del>   

La Rețele de calculatoare nu se va mai ține examen, ci se va pune notă doar pe activitatea de la
laborator. (HELL YEAH!)

[BD]:http://fmi.is-a-geek.net/index.php/Baze_de_date_(Ileana_Popescu)
[IA]:http://fmi.is-a-geek.net/index.php/Inteligenta_artificiala_(Florentina_Hristea)
[MDS]:http://fmi.is-a-geek.net/index.php/Metode_de_dezvoltare_software_(Gheorghe_Stefanescu)
[MDSM]:https://github.com/aliasbind/Sesiune/wiki/Metode-de-dezvoltare-software
[GC]:http://fmi.is-a-geek.net/index.php/Geometrie_computationala_(Mihai_Sorin_Stupariu)
[CC]:http://fmi.is-a-geek.net/index.php/Calculabilitate_si_complexitate_(Victor_Mitrana)
[SO]:http://fmi.is-a-geek.net/index.php/Sisteme_de_operare_(Andrei_Baranga)
[TW]:https://github.com/aliasbind/Sesiune/tree/master/TW/programarea%20examenelor
[P]:http://fmi.is-a-geek.net/index.php/Probabilitati
[SO_WIKI]:https://github.com/aliasbind/Sesiune/wiki/Sisteme-de-Operare
[PDF]:http://fmi.unibuc.ro/ro/pdf/2011/examene/ianuarie_februarie/anul_ii.pdf