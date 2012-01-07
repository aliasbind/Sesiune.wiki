## I. Instrucțiuni PL/SQL. Blocuri

1. Atribuire
```mysql
    nume_variabila := expresie;
```

2. Instrucțiunea **IF**
```mysql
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
```mysql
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
```mysql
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
```mysql
	LOOP
		secventa_de_comenzi
	END LOOP;
```
    b.
```mysql
	WHILE conditie LOOP
		secventa_de_comenzi
	END LOOP;
```
    c.
```mysql
	FOR contor_ciclu IN [REVERSE] lim_inf..lim_sup LOOP
		secventa_de_comenzi
	END LOOP;
```
