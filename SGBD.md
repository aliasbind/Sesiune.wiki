## I. Instrucțiuni PL/SQL. Blocuri
###

1. Atribuire
```sql
    nume_variabila := expresie;
```

2. Instrucțiunea **IF**
```sql
    IF conditie1 THEN
        secventa_de_comenzi_1
    [ELSIF conditie2 THEN
        secventa_de_comenzi_2]
    ...
    [ELSE
        secventa_de_comenzi_n]
    END IF;
```

3. Instrucțiunea **CASE**
```sql
    [<<eticheta>>]
    CASE test_var
        WHEN valoare_1 THEN secventa_de_comenzi_1;
        WHEN valoare_2 THEN secventa_de_comenzi_2,
        ...
        WHEN valoare_k THEN secventa_de_comenzi_k;
        [ELSE alta_secventa;]
    END CASE [eticheta];
```
Sau următoarea formă, în care fiecare clauză WHEN conține o expresie booleană.
```sql
    [<<eticheta>>]
    CASE
        WHEN conditie_1 THEN secventa_de_comenzi_1;
        WHEN conditie_2 THEN secventa_de_comenzi_2,
        ...
        WHEN conditie_k THEN secventa_de_comenzi_k;
        [ELSE alta_secventa;]
    END CASE [eticheta];
```

4. Instrucțiuni iterative  
a.
```sql
	LOOP
		secventa_de_comenzi
	END LOOP;
```
b.
```sql
	WHILE conditie LOOP
		secventa_de_comenzi
	END LOOP;
```
c.
```sql
	FOR contor_ciclu IN [REVERSE] lim_inf..lim_sup LOOP
		secventa_de_comenzi
	END LOOP;
```

5. Declararea unui bloc
```sql
	[<<nume_bloc>>]
	[DECLARE
		instructiuni de declarare]
	BEGIN
		instructiuni executabile (SQL sau PL/SQL)
	[EXCEPTION
		tratarea erorilor]
	END [nume_bloc];
```
Exemplu:
```sql
	-- Programul afiseaza suma a doua numere.
	SET SERVEROUTPUT ON;
	DECLARE
		a	number;
		b	number;
		rez	number;
	BEGIN
		rez := a + b;
		dbms_output.put_line(rez);
	END;
```

## II. Tipuri de date
1. **Înregistrări (RECORD)**
```sql
	TYPE nume_tip IS RECORD
	(
	 	nume_camp1 tip_camp1;
		nume_camp2 tip_camp2;
		...
	);
```
Exemplu:
```sql
	-- Declararea tipului
	TYPE individ IS RECORD
	(
	 	cnp number;
	 	nume varchar2(100);
		prenume varchar2(100);
	);

	-- Declararea unei variabile de tipul <individ>
	v_angajat individ;
```

2. **Colecții**  
a. **Index-by table**
```sql
	TYPE nume_tip IS TABLE OF tip INDEX BY tip_indexare
```
Exemplu:
```sql
	-- Declararea tipului
	TYPE zile_de_nastere IS TABLE OF date INDEX BY NUMBER;

	-- Declararea unui tabel de tipul <zile_de_nastere>
	tab_zile zile_de_nastere;

	-- Inserarea de valori intr-un tabel
	tab_zile(0) := to_date('01-01-1970', 'dd-mm-yyyy');
	tab_zile(2) := to_date('01-02-1970', 'dd-mm-yyyy');
	tab_zile(6) := to_date('21-10-1981', 'dd-mm-yyyy');
```
b. **Vectori**
```sql
	TYPE nume_tip IS VARRAY(lungime_maxima) OF tip_elemente;
```
Exemplu
```sql
	-- Declararea tipului
	TYPE valori IS VARRAY(100) OF NUMBER;

	-- Declararea vectorului (+ initializarea lui)
	v_vec valori = valori();

	-- Adaugarea de elemente in vector
	valori.EXTEND;
	valori(valori.LAST) = 123;

	-- NOTA: Spre deosebire de INDEX-BY table, nu pot fi adaugate
	-- valori pe orice pozitie. Vectorul are initial lungimea 0,
	-- iar la fiecare apel al metodei EXTEND, el isi creste lungimea
	-- cu 1.
```
c. **Nested tables (Tablouri imbricate)**
```sql
	TYPE nume_tip IS TABLE OF tip_elemente;
```
Exemplu
```sql
	-- Declararea tipului
	TYPE preturi IS TABLE OF NUMBER;

	-- Declararea unui tabel
	v_tab_preturi preturi;
```