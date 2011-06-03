## MPI

Inițializarea MPI-ului
```c
  MPI_Init(&argc, &argv);
  
```

Aflarea "mărimii lumii" (determină câte procese există)
```c
  int size;
  MPI_Comm_size(MPI_COMM_WORLD, &size);
```

Aflarea ID-ului procesului curent (0 = primul proces)
```c
  int rank;
  MPI_Comm_rank(MPI_COMM_WORLD, &rank);
```

Trimite array-ul care începe la adresa `buf`, având mărime `count` și elementele de tip `dtype` și le
trimite la procesul `dest` cu tag-ul `tag` aflat în universul `comm` (de obicei `MPI_COMM_WORLD`).
```c
  int MPI_Send(void *buf, int count, MPI_Datatype dtype, int dest, int tag, MPI_Comm comm);
```

La fel ca mai sus numai că primește `buf` și mai setează o variabilă `status` în care este reținut rezultatul apelului.
```c
  int MPI_Recv(void *buf, int count, MPI_Datatype dtype, int source, int tag, MPI_Comm comm, MPI_Status *status);
```
## PThread

Crearea unui thread
```c
  int pthread_create(pthread_t *thread, const pthread_attr_t *attr, void *(*start_routine) (void *), void *arg);
```

Așteptarea unui thread să termine
```c
  int pthread_join(pthread_t thread, void **retval);
```

Ieșirea dintr-un thread
```c
  void pthread_exit(void *retval);
```

### Mutex-uri

Inițializarea unui mutex
```c
  int pthread_mutex_init(pthread_mutex_t *mutex, const pthread_mutexattr_t *attr);
```

Blocarea / Deblocarea unui mutex
```c
  int pthread_mutex_lock(pthread_mutex_t *mutex);
  int pthread_mutex_unlock(pthread_mutex_t *mutex);
```

Distrugerea unui mutex
```c
  int pthread_mutex_destroy(pthread_mutex_t *mutex);
```