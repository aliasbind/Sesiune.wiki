# Sisteme de Operare

Recomand să vedeți și pagina despre [[Pointeri]].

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
      
      // Citesc '1' caracter din fișierul menționat de 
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

**Linkuri ajutătoare:**

* [[read()|http://manpages.ubuntu.com/manpages/dapper/man2/read.2.html]]
* [[perror()|http://manpages.ubuntu.com/manpages/dapper/man3/perror.3.html]]

***

### 2. Grupa 242 (2009 - 2010), Exercițiul 6.

`int myFunct(char *f1, char *f2, int m, int n)`

Se iau caracterele din fișierul `f1` dintre pozițiile `m` și `n` și se pun la sfârșitul lui `f2` (dacă nu există se crează). Se pun numai litere și cifre, restul caracterelor se sar. Returnează `-1` în caz de eroare sau numărul de caractere puse în `f2` în caz de succes.

**Rezolvare:**

```c
  #include <fcntl.h>
  #include <stdio.h>
  #include <stdlib.h>
  #include <unistd.h>
  //fcntl.h conține constantele O_RDWR, O_RDONLY, O_CREAT, etc. și funcția open()

  int myFunct(char *f1, char *f2, int m, int n)
  {
      int fd_1, fd_2;

      //Cum în cerință scrie că trebuie să iau elementele dintre 'm' și 'n',
      //atunci trebuie să fiu sigur că 'm' este strict mai mic ca 'n'.
      //Altfel, funcția nu ar avea sens.
      if( m > n )
          return -1;

      //Deschid fișierul 'f1' doar în citire
      //și memorez descriptorul său în fd_1
      if( (fd_1 = open(f1, O_RDONLY)) < 0)
      {
          perror(f1);
          return -1;
      }

      //Deschid fișierul 'f2' în citire și scriere, având niște opțiuni
      //suplimentare:
      //
      //O_RDWR = deschid fișierul în citire și scriere
      //O_CREAT = crează fișierul dacă nu a fost creat
      //O_APPEND = mută cursorul de citire/scriere la sfârșitul fișierului
      //0644 = masca de drepturi pentru fișierul nou creat (dacă nu a fost
      //creat deja)
      if( (fd_2 = open(f2, O_RDWR | O_CREAT | O_APPEND, 0644)) < 0)
      {
          perror(f2);
          return -1;
      }

      //Mut cursorul de citire la poziția 'm' a fișierului
      if( lseek(fd_1, m, SEEK_SET) < 0)
      {
          perror(f1);
          return -1;
      }

      int nr_de_char_scrisi = 0;

      while(m <= n)
      {
          //Declar un char in care citesc din fișier.
          char temp;

          //Citesc un char.
          if( read(fd_1, &temp, 1) < 0 )
          {
              perror(f1);
              return -1;
          }

          //Verific dacă char-ul citit este alfanumeric.
          //Dacă este, atunci îl scriu în 'f2'.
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

**Linkuri ajutătoare:**

* [[open()|http://manpages.ubuntu.com/manpages/dapper/man2/open.2.html]] A se observa că există două funcții având numele de `open`.
* [[lseek()|http://manpages.ubuntu.com/manpages/dapper/man2/lseek.2.html]]
* [[write()|http://manpages.ubuntu.com/manpages/dapper/man2/write.2.html]]
* [[Articol Wikipedia despre masca de drepturi|http://en.wikipedia.org/wiki/Read_write_execute#Symbolic_notation]]
* [[isalnum() și altele|http://manpages.ubuntu.com/manpages/maverick/en/man3/isalnum.3.html]]

***

### 3. Grupa 231 (2009 - 2010), Exercițiul 5.

`int myFunct(int *tab, int n)`

`tab` este o listă de identificatori a `n` procese fiu. Funcția așteaptă terminarea tuturor proceselor din tabelă. Dacă cel puțin un proces nu s-a terminat, atunci se returnează `-1`. Dacă toate procesele s-au terminat, se returnează media aritmetică a codurilor de retur.

```c
  #include <stdlib.h>
  #include <unistd.h>

  int myFunct(int *tab, int n)
  {
      int i;
      int suma_exit_statusurilor = 0;
      
      //Luăm pe rând toate pid-urile din vector
      for(i=0; i<n; i++)
      {
          //wait_ret = reține valoarea returnată de un apel al funcției waitpid()
          int wait_ret;
          
          //status = variabila în care se rețin informații legate de apelul waitpid()
          int status;

          //Facem un waitpid() neblocant (WNOHANG) asupra PID-ului curent (tab[i])
          if( (wait_ret = waitpid(tab[i], &status, WNOHANG)) < 0)
          {
              //Deși în cerință nu scria ce să facem în cazul în care waitpid()
              //eșuează am presupus că funcția ar returna, și în acest caz, -1.
              
              perror("waitpid");
              return -1;
          }

          //În cazul în care, waitpid() returnează 0, atunci
          //înseamnă că procesul curent (tab[i]) nu și-a terminat execuția.
          //Deci, putem returna -1 conform cerinței.
          if(wait_ret == 0)
          {
              return -1;
          }

          //Dacă waitpid() a returnat o valoare strict pozitivă,
          //atunci luăm valoare de retur a procesului fiu și o adunăm
          //la sumă.
          suma_exit_statusurilor += WIFEXITED(status);
      }

      //Returnăm media aritmetică a valorilor de retur a proceselor fiu,
      //având PID-urile în vectorul 'tab'.
      return suma_exit_statusurilor / n;
  }
```

**Linkuri ajutătoare:**

* [[waitpid()|http://manpages.ubuntu.com/manpages/dapper/man2/wait.2.html]]. Aveți aici informații și despre `WNOHANG` și `WIFEXITED`.