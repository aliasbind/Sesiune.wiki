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

```c
  #include <fcntl.h>
  #include <stdio.h>
  #include <stdlib.h>
  #include <unistd.h>

  int myFunct(char *f1, char *f2, int m, int n)
  {
      int fd_1, fd_2;

      //Cum in cerinta scrie ca trebuie sa iau elementele dintre m si n,
      //atunci trebuie sa fiu sigur ca m este strict mai mic ca n.
      //Altfel, functia nu ar avea sens.
      if( m > n )
          return -1;

      //Deschid fisierul 'f1' doar in citire
      //si memorez descriptorul sau in fd_1
      if( (fd_1 = open(f1, O_RDONLY)) < 0)
      {
          perror(f1);
          return -1;
      }

      //Deschid fisierul 'f2' in citire si scriere, avand niste optiuni
      //aditionale:
      //
      //O_RDWR = deschid fisierul in citire si scriere
      //O_CREAT = creaza fisierul daca nu a fost creat
      //O_APPEND = muta cursorul de citire/scriere la sfarsitul fisierului
      //0644 = masca de drepturi pentru fisierul nou creat (daca nu a fost
      //creat deja)
      if( (fd_2 = open(f2, O_RDWR | O_CREAT | O_APPEND, 0644)) < 0)
      {
          perror(f2);
          return -1;
      }

      //Mut cursorul de citire la pozitia 'm' a fisierului
      if( lseek(fd_1, m, SEEK_SET) < 0)
      {
          perror(f1);
          return -1;
      }

      int nr_de_char_scrisi = 0;

      while(m <= n)
      {
          //Declar un char in care citesc din fisier.
          char temp;

          //Citesc un char.
          if( read(fd_1, &temp, 1) < 0 )
          {
              perror(f1);
              return -1;
          }

          //Verific daca char-ul citit este alfanumeric.
          //Daca este, atunci il scriu in 'f2'.
          if(isalnum(temp))
          {
              if( write(fd_2, &temp, 1) < 0 )
              {
                  perror(f2);
                  return -1;
              }

              nr_de_char_scrisi++;
          }

          m++;
      }
      return nr_de_char_scrisi;
  }
```