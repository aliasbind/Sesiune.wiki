# Sisteme de Operare

## Probleme Rezolvate

### 1. Grupa 242 (2009 - 2010), Exercițiul 5. 

`int myFunct(char *buf,int fd, int *poz)`

`fd` este ID-ul unui fișier din descriptorul de fișiere al programului. Se citește din fișier un caracter și se pune în `buf` pe poziția `*poz`, după care se incrementează circular `*poz`. Returnează `0`, respectiv `-1` dacă a terminat cu success, respectiv a dat de o eroare.

**Rezolvare:**

```c
  
  #include <unistd.h>
  // Includ biblioteca ce conține majoritatea apelurilor de sistem.

  int myFunct(char *buf, int fd, int *poz)
  {
      char temp;
      
      // Citesc '1' caracter din fisierul menționat de 
      // descriptorul 'fd' și îl pun în 'temp'.
      if( read(fd, &temp, 1) >= 0 )
      {
          buf[*poz] = temp;
          (*poz)++;
          return 0;
      }
      
      // (Opțional) Apelez 'perror' care va afișa
      // un mesaj de eroare în cazul în care apelul
      // "read" eșuază.
      perror("read");
      return -1;
  }
```

### 2. Grupa 242 (2009 - 2010), Exercițiul 6.

`int myFunct(char *f1, char *f2, int m, int n)`

Se iau caracterele din fișierul `f1` dintre pozițiile `m` și `n` și se pun la sfârșitul lui `f2` (dacă nu există se crează). Se pun numai litere și cifre, restul caracterelor se sar. Returnează `-1` în caz de eroare sau numărul de caractere puse în `f2` în caz de succes.

**Rezolvare:**

**TODO:** Sper să fac problema asta până în ora 19 (25/01).