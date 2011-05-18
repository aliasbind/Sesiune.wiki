## Fișiere

### Deschidere
```c
  int open(const char *pathname, int flags);
```
 
 * Deschide fișierul aflat la calea `pathname` cu opțiunile date în `flags`.  
 * **Returnează** un descriptor la fișierul respectiv sau `-1` în caz de eroare.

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