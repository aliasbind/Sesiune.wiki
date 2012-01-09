## I. Instrucțiuni PL/SQL. Blocuri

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
