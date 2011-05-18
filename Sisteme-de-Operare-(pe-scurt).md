## Fișiere

### Deschidere
```c
  int open(const char *pathname, int flags);
```
 
 * Deschide fișierul aflat la calea `pathname` cu opțiunile date în `flags`.  
 * **Returnează** un descriptor la fișierul respectiv sau `-1` în caz de eroare.
 * Câteva flag-uri importante:
   * `O_RDONLY`, `O_WRONLY`, `O_RDWR` - deschide fișierul în modul Read-Only, Write-Only, respectiv Read-Write.
   * `O_APPEND` - deschide fișierul în apendare, adică înainte de fiecare `write()` cursorul de scriere se va muta la sfârșitul fișierului.
   * `O_EXCL` - în cazul în care fișierul nu există, `open()` va returna `-1` (eroare)
   * `O_CREAT` - creează fișierul în cazul în care acesta nu există. De menționat că dacă se folosește acest flag, trebuie menționate și drepturile pe care le va avea fișierul, deci trebuie folosit apelul de mai jos cu 3 parametrii.

```c
  int open(const char *pathname, int flags, mode_t mode);
```

 * La fel ca mai sus, numai că mai ai un parametru suplimentar pentru specificat drepturile fișierului în cazul în care acesta este creat. (ai folosit `O_CREAT` în lista de `flags`).

### Citire
```c
  ssize_t read(int fd, void *buf, size_t count);
```

 * Citește din fișierul având descriptorul `fd` un număr de `count` bytes și îi pune în locul din memorie rezervat la adresa `buf`. (`ssize_t` e echivalent cu `int`)
 * **Returnează** numărul de bytes citiți sau `-1` în caz de eroare.

### Scriere
```c
  ssize_t write(int fd, const void *buf, size_t count);
```

 * Scrie în fișierul având descriptorul `fd` un număr de `count` bytes care încep la adresa specificată de `buf`.
 * **Returnează** numărul de bytes scriși sau `-1` în caz de eroare.

### Închidere
```c
  int close(int fd);
```

 * Închide fișierul având descriptorul `fd`.
 * **Returnează** `0` dacă apelul se termină cu succes, `-1` altfel. (NOTĂ: Nu e cazul să verifici dacă apelul a eșuat sau nu).

## Directoare

### Deschidere
```c
  DIR *opendir(const char *name);
```

 * Deschide directorul dat la calea `name`.
 * **Returnează** un fel de structură ajutătoare ce va fi folosită ulterior la alte funcții cu directoare. (spre exemplu în `readdir()` mai jos). În caz de eroare, returnează `NULL`.

### Citire
```c
  struct dirent *readdir(DIR *dirp);
```

 * Citește conținutul directorului deschis mai înainte.
 * Structura `dirent` este definită astfel:
```c
  struct dirent
  {
      ino_t d_ino;      // Numărul i-nodului.
      char d_name[256]; // Numele fișierului.
      ...               // Alte date neimportante.
  };
```
 * **Returnează** o structură ce conține date despre un fișier din acest director. La următoarea apelare a lui `readdir()` se va obține o altă structură a altui fișier din director, și tot așa până cand nu mai sunt fișiere, caz în care se returnează `NULL`.

### Închidere
```c
  int closedir(DIR *dirp);
```

 * Închide directorul reprezentat de `dirp`.
 * **Returnează** `0` dacă apelul s-a executat cu succes, `-1` altfel. La fel ca la `close()`, nu e cazul să verifici dacă apelul s-a executat sau nu cu succes.

## Pipes (aka "Tuburi")
### Crearea
```c
  int pipe(int pipefd[2]);
```

 * Primește ca parametru un vector de doi întregi în care se pun doi descriptori:
   * Unul pentru citire (`pipefd[0]`)
   * Unul pentru scriere (`pipefd[1]`)
 * Se folosesc aceleași apeluri de I/O ca la fișiere, adică `read()` pentru citire din pipe și `write()` pentru scriere în pipe.
 * **Returnează** `0` în caz de succes, `-1` în caz de eroare.

### Închiderea
 * Se face asemănător fișierelor, numai că se închid ambele capete:
```c
  close(pipefd[0]);
  close(pipefd[1]);
```