## MPI

Inițializarea MPI-ului
```c
  MPI_Init(&argc, &argv);
  
```

Aflarea "mărimii lumii" (determină câte procese există)
```c
  MPI_Comm_size(MPI_COMM_WORLD, &size);
```

Aflarea ID-ului procesului curent (0 = primul proces)
```c
  MPI_Comm_rank(MPI_COMM_WORLD, &rank);
```

Trimite array-ul care incepe la adresa `buf`, având mărime `count` și elementele de tip `dtype` și le
trimite la procesul `dest` cu tag-ul `tag` aflat în universul `comm`.
```c
  int MPI_Send(void *buf, int count, MPI_Datatype dtype, int dest, int tag, MPI_Comm comm);
```

La fel ca mai sus numai că primește `buf` și mai setează o variabilă `status` în care este reținut rezultatul apelului.
```c
  int MPI_Recv(void *buf, int count, MPI_Datatype dtype, int source, int tag, MPI_Comm comm, MPI_Status *status);
```
## PThread

```c
```