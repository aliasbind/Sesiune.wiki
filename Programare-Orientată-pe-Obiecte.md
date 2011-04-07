## Examinarea codului

** Salt rapid **

**[01](#1)**  | **[02](#2)**  | **[03](#3)**  | **[04](#4)**  | **[05](#5)**  | **[06](#6)**
------------- | ------------- | ------------- | ------------- | ------------- | -------------
**[07](#7)**  | **[08](#8)**  | **[09](#9)**  | **[10](#10)** | **[11](#11)** | **[12](#12)**
**[13](#13)** | **[14](#14)** | **[15](#15)** | **[16](#16)** | **[17](#17)** | **[18](#18)**
**[19](#19)** | **[20](#20)** | **[21](#21)** | **[22](#22)** | **[23](#23)** | **[24](#24)**
**[25](#25)** | **[26](#26)** | **[27](#27)** | **[28](#28)** | **[29](#29)** | **[30](#30)**
**[31](#31)** | **[32](#32)** | **[33](#33)** | **[34](#34)** | **[35](#35)** | **[36](#36)**

**[Sări la teorie](#teorie)**
***

<a name="1"></a>
**[1](#1)**. Spuneți de câte ori se apelează fiecare constructor în programul de mai jos și în ce ordine.

```c++
class cls1
{ 
protected: 
    int x;

public: 
    cls1() { x = 13; } 
};

class cls2: public cls1
{
protected:
    int y;

public: 
    cls2() { y = 15; }
};

class cls3: public cls2
{
protected:
    int z;

public:
    cls3() { z = 17; }
    int f(cls3 ob) { return ob.x + ob.y + ob.z; }
};

int main()
{
    cls3 ob;
    ob.f(ob);
    return 0;
}
```

***
<a name="2"></a>
**[2](#2)**. Spuneți dacă programul de mai jos este corect. În caz afirmativ, spuneți ce afișează, în caz
negativ spuneți de ce nu este corect.

```c++
#include <iostream.h>

class cls
{
    int x;
public: 
    cls() { x = 23; }
    int get_x(){ return x; }
};

int main()
{
    cls *p1, *p2;
    p1 = new cls;
    p2 = (cls*) malloc(sizeof(cls));
    int x = p1->get_x() + p2->get_x();
    cout << x;
    return 0;
}
```

***
<a name="3"></a>
**[3](#3)**. Spuneți dacă programul de mai jos este corect. În caz afirmativ, spuneți ce afișează, în caz
negativ spuneți de ce nu este corect.

```c++
#include <iostream.h>

class B
{
    int a;
    B(int i=0) { a = i; }
    int get_a() { return a; }
};

class D: protected B
{
public: 
    D(int x=0): B(x) {}
    int get_a() { return B::get_a(); }
};

int main()
{
    D d(-89);
    cout << d.get_a();
    return 0;
}
```

***
<a name="4"></a>
**[4](#4)**. Spuneți dacă programul de mai jos este corect. În caz afirmativ, spuneți ce afișează, în caz
negativ spuneți de ce nu este corect.

```c++
#include <iostream.h>

class cls1
{
public:
    int a;
    cls1() { a = 7; }
};

class cls2
{
public:
    int b;
    cls2(int i) { b = i; }
    cls2(cls1 &x) { b = x.a; }
};

int main()
{
    cls1 x;
    cout << x.a;
    cls2 y(x);
    cout << y.b;
    return 0;
}
```

***
<a name="5"></a>
**[5](#5)**. Spuneți dacă programul de mai jos este corect. În caz afirmativ, spuneți ce afișează, în caz
negativ spuneți de ce nu este corect.

```c++
#include <iostream.h>

class cls
{
public:
    int sa;
    cls(int s=0) { sa = s; }
    operator float() { return sa; }
};

int f(float c)
{ 
    return c * (1 + c/100);
}

int main()
{
    cls p(35);
    cout << f(p);
    return 0;
}
```

***
<a name="6"></a>
**[6](#6)**. Spuneți dacă programul de mai jos este corect. În caz afirmativ, spuneți ce afișează, în caz
negativ spuneți de ce nu este corect.

```c++
#include <iostream.h>

class B
{
protected: 
    int x;

public:
    B() { x = 78; }
};

class D1: virtual public B
{
public:
    D1() { x = 15; }
};

class D2: virtual public B
{
public:
    D2() { x = 37; }
};

class C: public D2, public D1
{
public:
    int get_x() { return x; }
};

int main()
{
    C ob;
    cout << ob.get_x();
    return 0;
}
```

***
<a name="7"></a>
**[7](#7)**. Spuneți dacă programul de mai jos este corect. În caz afirmativ, spuneți ce afișează, în caz
negativ spuneți de ce nu este corect.

```c++
#include <iostream.h>

template <class tip>
class cls
{
    tip z;

public:
    cls(tip i) { z = i; }
    tip operator-(cls a) { return z - a.z; }
    int operator>=(cls a) { return z >= a.z; }
};

template <class tip>
tip dif(tip x, tip y)
{
    return x-y;
}

int dif(cls<int> x, cls<float> y)
{
    return x >= y ? x-y : y-x;
}

int main()
{
    cls<int> i = 3; cls<float> j = 4;
    cout << dif(i, j);
    return 0;
}
```

***
<a name="8"></a>
**[8](#8)**. Spuneți de câte ori se apelează destructorul clasei cls în programul de mai jos. Justificați.

```c++
class cls
{
    int x;
public:
    cls(int i=0) { x = i; }
    cls(cls &ob) { x = ob.x; }
};

cls& f(cls &c)
{
    return c;
}

main()
{
    cls r;
    cls s = r;
    f(f(f(s)));
}
```

***
<a name="9"></a>
**[9](#9)**. Spuneți dacă programul de mai jos este corect. În caz afirmativ, spuneți ce afișează, în caz
negativ spuneți de ce nu este corect.

```c++
#include <iostream.h>

class B
{
    int x;

public:
    B(int i=0) { x = i; }
};

class D: public B
{
public:
    D() : B(15) {}
    int f() { return x; }
};

int main()
{
    D d;
    cout << d.f();
    return 0;
}
```

***
<a name="10"></a>
**[10](#10)**. Spuneți dacă programul de mai jos este corect. În caz afirmativ, spuneți ce afișează, în caz
negativ spuneți de ce nu este corect.

```c++
#include <iostream.h>

class cls
{
    static int i;
    int j;

public:
    cls(int x=7) { j = x; }
    static int imp(int k)
    {
        cls a; 
        return i + k + a.j;
    }
};

int cls::i;

int main()
{
    int k=5;
    cout << cls::imp(k);
    return 0;
}
```

***
<a name="11"></a>
**[11](#11)**. Spuneți dacă programul de mai jos este corect. În caz afirmativ, spuneți ce afișează, în caz
negativ spuneți de ce nu este corect.

```c++
#include <iostream.h>

class cls
{
    int x;

public:
    cls(int i=32) { x = i; }
    int f() const { return x++; }
};

void main()
{
    const cls d(-15);
    cout << d.f();
}
```

***
<a name="12"></a>
**[12](#12)**. Spuneți dacă programul de mai jos este corect. În caz afirmativ, spuneți ce afișează pentru o
valoare întreagă citită egală cu 7, în caz negativ spuneți de ce nu este corect.

```c++
#include <iostream.h>

float f(int y)
{
    try
    {
        if (y % 2) throw y/2;
    }
    catch(int i)
    {
        if (i % 2) throw;
        cout << "Numarul " << i << " nu e bun!" <<endl;
    }
    return y/2;
}

int main()
{
    int x;
    try
    {
        cout << "Da-mi un numar intreg: ";
        cin >> x;
        if(x)
        {
            f(x);
        }
        cout << "Numarul " << x << " nu e bun!" << endl;
    }
    catch (int i)
    {
        cout << "Numarul " << i << " e bun!" << endl;
    }
    return 0;
}
```

***
<a name="13"></a>
**[13](#13)**. Spuneți de câte ori se execută fiecare constructor în programul de mai jos și în ce ordine.

```c++
#include <iostream.h>

class cls1
{
protected:
    int x;

public:
    cls1() { x = 13; }
};

class cls2: public cls1
{
    int y;

public:
    cls2() { y = 15; }
    int f(cls2 ob) { return ob.x + ob.y; }
};

int main()
{
    cls2 ob; 
    cout << ob.f(ob);
    return 0;
}
```

***
<a name="14"></a>
**[14](#14)**. Spuneți dacă programul de mai jos este corect. În caz afirmativ, spuneți ce afișează, altfel, spuneți de ce nu este corect.

```c++
#include <iostream.h>

class cls1
{
    int x;

public:
    cls1(){ x = 13; }
    int g()
    {
        static int i;
        i++;
        return i + x;
    }
};

class cls2
{
    int x;

public:
    cls2() { x = 27; }
    cls1& f()
    {
        static cls1 ob;
        return ob;
    }
};

int main()
{
    cls2 ob;
    cout << ob.f().g();
    return 0;
}
```

***
<a name="15"></a>
**[15](#15)**. Spuneți dacă programul de mai jos este corect. În caz afirmativ, spuneți ce
afișează, altfel, spuneți de ce nu este corect.

```c++
#include <iostream.h>

class cls1
{
protected:
    int x;

public:
    cls1(int i = 10) { x = i; }
    int get_x() { return x; }
};

class cls2: cls1
{
public:
    cls2(int i) : cls1(i) {}
};

int main()
{
    cls d(37);
    cout << d.get_x();
    return 0;
}
```

***
<a name="16"></a>
**[16](#16)**. Spuneți dacă programul de mai jos este corect. În caz afirmativ, spuneți ce
afișează, altfel, spuneți de ce nu este corect.

```c++
#include <iostream.h>

class cls
{
    int x;

public:
    cls(int y) { x = y; }
    int operator*(cls a, cls b) {return a.x * b.x; }
};

int main()
{
    cls m(100), n(15);
    cout << m*n;
    return 0;
}
```

***
<a name="17"></a>
**[17](#17)**. Cum trebuie definită variabila n din clasa de mai jos, dacă dorim ca ea să 
contorizeze numărul tuturor obiectelor care aparțin clasei cls la un moment dat?

```c++
class cls
{
    int n;

public:
    cls()  { n++; }
    ~cls() { n--; }
};
```

***
<a name="18"></a>
**[18](#18)**. Fiind date următoarele tipuri de clase:

```c++
class B { /* instructiuni */ };
class D1: virtual B { /* instructiuni */ };
class D2: virtual B { /* instructiuni */ };
class D3: B { /* instructiuni */ };
class D4: private B { /* instructiuni */ };
class D5: virtual public B { /* instructiuni */ };
class M1: D1, public D2, D3, private D4, virtual D5
{ /* instructiuni */ };
class M2: D1, D2, virtual D3, virtual D4, virtual D5
{ /* instructiuni */ };
```
spuneți de câte ori este moștenită clasa B în clasa M1. Dar în clasa M2?
Justificați.

***
<a name="19"></a>
**[19](#19)**. Spuneți care dintre declarațiile funcției main() sunt corecte în programul de mai
jos. Justificați.

```c++
#include <iostream.h>

class B1
{
public:
    int x;
};

class B2
{
    int y;
};

class B3
{
public:
    int z;
};

class B4
{
public:
    int t;
};

class D: private B1, protected B2, public B3, B4
{
    int u;
};

int main()
{
    D d;
    cout << d.u;
    cout << d.x;
    cout << d.y;
    cout << d.z;
    cout << d.t;
    return 0;
}
```

***
<a name="20"></a>
**[20](#20)**. Spuneți dacă programul de mai jos este corect. În caz afirmativ, spuneți ce 
afișează, în caz negativ spuneți de ce nu este corect.

```c++
#include <iostream.h>

class cls
{
    int vi;

public:
    cls(int v = 37) { vi = v; }
    friend int& f(cls);
};

int& f(cls c) 
{
    return c.vi;
}

int main()
{
    const cls d(15);
    f(d) = 8;
    cout << f(d);
    return 0;
}
```

***
<a name="21"></a>
**[21](#21)**. Spuneți dacă programul de mai jos este corect. În caz afirmativ, spuneți ce
afișează, altfel, spuneți de ce nu este corect.

```c++
#include <iostream.h>

class cls1
{
public:
    int x;
    cls1(int i = 20) { x = i; }
};

class cls2
{
public:
    int y;
    cls2(int i = 30) { y = i; }
    operator cls1()
    {
        cls1 ob;
        ob.x = y;
        return ob;
    }
};

cls1 f(cls1 ob)
{
    ob.x++;
    return ob;
}

int main()
{
    cls1 ob1;
    f(ob1);
    cout << ob1.x;
    
    cls2 ob2;
    f(ob2);
    cout << ob2.y;
    
    return 0;
}
```

***
<a name="22"></a>
**[22](#22)**. Spuneți dacă programul de mai jos este corect. În caz afirmativ, spuneți ce
afișează, altfel, spuneți de ce nu este corect.

```c++
#include <iostream.h>

class cls
{
    int x;

public:
    cls(int i = 25) { x = i; }
    int f();
};

int cls::f() { return x; }

int main()
{
    const cls d(15);
    cout << d.f();
    return 0;
}
```

***
<a name="23"></a>
**[23](#23)**. Spuneți de câte ori se apelează destructorul clasei cls în programul de mai jos.
Justificați.

```c++
#include <iostream.h>

class cls
{
public:
    int x;
    cls(int i = 0) { x = i; }
};

cls f(cls c)
{
    c.x++;
    return c;
}

int main()
{
    cls r(10);
    cls s = f(r);
    return 0;
}
```

***
<a name="24"></a>
**[24](#24)**. Spuneți dacă programul de mai jos este corect. În caz afirmativ, spuneți ce
afișează, în caz negativ spuneți de ce nu este corect.

```c++
#include <iostream.h>

template <class tip>
tip dif(tip x, tip y)
{
    return x-y;
}

unsigned dif(unsigned x, unsigned y)
{
    return x >= y ? x-y : y-x;
}

int main()
{
    unsigned i=7, j=8;
    cout << dif(i,j);
    return 0;
}
```

***
<a name="25"></a>
**[25](#25)**. Spuneți dacă programul de mai jos este corect. În caz afirmativ, precizați exact constructorii
care se execută și în ce ordine. În caz negativ spuneți de ce nu este corect.

```c++

#include <iostream.h>

class cls1
{
public:
    int x;
    cls1(int i = 13) { x = i; }
};

class cls2: virtual public cls1
{
public:
    cls2(int i = 15) { x = i; }
};

class cls3: virtual public cls1
{
public:
    cls3(int i = 17) { x = i; }
};

class cls4: public cls1
{
public:
    cls4(int i = 19) { x = i; }
};

class cls5: public cls2, public cls3, public cls4
{
public:
    int y;
    
    cls5(int i, int j) : cls4(i), cls2(j)
    {
        y = i + j;
    }

    cls5(cls5& ob)
    {
        y = -ob.y;
    }
};

int main()
{
    cls5 ob1(-9,3), ob2 = ob1;
    cout << ob2.y;
    return 0;
}
```

***
<a name="26"></a>
**[26](#26)**. Spuneți dacă programul de mai jos este corect. În caz afirmativ, spuneți ce afișează, în caz
negativ spuneți de ce nu este corect.

```c++
#include <iostream.h>

class cls
{
    int x;
    const int y;

public:
    cls(int i, int j) : x(i), y(j) {}
    int imp(int, int) const;
};

int imp(int i, int j) const
{
    x = i;
    y = j;
    return x+y; 
}

int main()
{
    cls ob(5);
    cout << ob.imp(-9,8);
    return 0;
}
```

***
<a name="27"></a>
**[27](#27)**. Spuneți dacă programul de mai jos este corect. În caz afirmativ, spuneți ce afișează, în caz
negativ spuneți de ce nu este corect.

```c++
#include <iostream.h>

class B
{
    int a;

public:
    B(int i=0)  { a = i; }
    int get_a() { return a; }
};

class D: private B
{
public:
    D(int x=0) : B(x) {}
    int get_a() { return B::get_a(); }
};

int main()
{
    D d(-89);
    cout << d.get_a();
    return 0;
}
```

***
<a name="28"></a>
**[28](#28)**. Spuneți dacă programul de mai jos este corect. În caz afirmativ, spuneți ce afișează, în caz
negativ spuneți de ce nu este corect.

```c++
#include <iostream.h>

class B
{
protected:
    int x;
    B(int i = 10) { x = i; }

public:
    virtual B operator+(B ob)
    {
        B y(x + ob.x);
        return y;
    }
};

class D: public B
{
    public: D(int i = 10) { x = i; }
    void operator=(B p) { x = p.x; }
    
    B operator+(B ob)
    {
        B y(x + ob.x + 1);
        return y;
    }

    void afisare() { cout << x; }
};

int main()
{
    D p1(-59), p2(32), *p3=new D;
    *p3=p1+p2;
    p3->afisare();
    return 0;
}
```

***
<a name="29"></a>
**[29](#29)**. Spuneți dacă programul de mai jos este corect. În caz afirmativ, spuneți ce afișează, în caz
negativ spuneți de ce nu este corect.

```c++
#include <iostream.h>

class cls
{
public:
    int sa;
    cls(int s = 0) { sa = s; }
    operator int() { return sa; }
    int f(int c) { return sa * (1 + c/100); }
};

int main()
{
    cls p(37);
    cout << p.f(p);
    return 0;
}
```

***
<a name="30"></a>
**[30](#30)**. Spuneți dacă programul de mai jos este corect. În caz afirmativ, spuneți ce afișează, în caz
negativ spuneți de ce nu este corect.

```c++
#include <iostream.h>

class B
{
public:
    int x;
    B(int i = 0) { x = i; }
    virtual B aduna(B ob) { return x + ob.x; }
    B minus() { return 1-x; }
    void afisare(){ cout << x; }
};

class D: public B
{
public:
    D(int i = 0) { x = i; }
    B aduna(B ob) { return x + ob.x + 1; }
};

int main()
{
    B *p1, *p2;
    p1 = new D(138);
    p2 = new B(-37);
    *p2 = p2->aduna(*p1);
    *p1 = p2->minus();
    p1->afisare();
    return 0;
}
```

***
<a name="31"></a>
**[31](#31)**. Spuneți dacă programul de mai jos este corect. În caz afirmativ, spuneți ce afișează, în caz
negativ spuneți de ce nu este corect.

```c++
#include <iostream.h>

template <class tip>
class cls
{
    tip z;
    public: cls(tip i) { z = i; }
    tip operator-(cls);
};

template <class tip>
tip cls<tip>::operator-(cls<tip> a)
{
    return z - a.z;
}

template <class tip>
tip dif(tip x, tip y)
{
    return x - y;
}

int dif(int x, int y)
{
    return x >= y ? x-y : y-x;
}

int main()
{
    cls<int> i=3; cls<float> j=4;
    cout << dif(i,j);
    return 0;
}
```

***
<a name="32"></a>
**[32](#32)**. Spuneți dacă programul de mai jos este corect. În caz afirmativ, spuneți ce afișează, în caz
negativ spuneți de ce nu este corect.

```c++
#include <iostream.h>

class cls
{
    static int x;

public:
    cls(int i = 25) { x = i; }
    friend int& f(cls);
};

int cls::x = -13;

int& f(cls c)
{
    return c.x;
}

int main()
{
    cls d(15);
    cout<<f(d);
    return 0;
}
```

***
<a name="33"></a>
**[33](#33)**. Spuneți dacă programul de mai jos este corect. În caz afirmativ, spuneți ce afișează, în caz negativ spuneți de ce nu este corect.

```c++
#include <iostream.h>

class cls
{
    int v, nr;

public:
    cls(int i)
    {
        nr = i;
        v = new int[i];
    }

    friend int& operator[](int);
    friend ostream& operator<<(ostream&, cls);
};

int& operator[](cls& x, int i)
{
    return x.v[i];
}

ostream& operator<<(ostream& o, cls x)
{
    for(int i=0; i<x.nr; i++)
        cout << x.v[i] <<" ";
    return o;
}

int main()
{
    cls x(10);
    x[5] = 7;
    cout << x;
    return 0;
}
```

<a name="34"></a>
**[34](#34)**. Spuneți dacă programul de mai jos este corect. În caz afirmativ, spuneți ce afișează, în caz negativ spuneți de ce nu este corect.

```c++
#include <iostream.h>

class cls
{
    static int i;
    int j;

public:
    cls(int x=7) { j = x; }
    static int imp(int k)
    {
        cls a;
        return i + k + a.j;
    }
};

int cls::i;

int main()
{
    int k=5;
    cout << cls::imp(k);
    return 0;
}
```

***
<a name="35"></a>
**[35](#35)**. Spuneți dacă programul de mai jos este corect. În caz afirmativ, spuneți ce afișează, în caz negativ spuneți de ce nu este corect.

```c++
#include <iostream.h>

class cls
{
    int x;

public:
    cls(int i = 32) { x = i; }
    int f() const;
};

int cls::f() const
{
    return x++;
}

void main()
{
    const cls d(-15);
    cout << d.f();
}
```

***
<a name="36"></a>
**[36](#36)**. Spuneți dacă programul de mai jos este corect. În caz afirmativ, spuneți ce afișează pentru o
valoare întreagă citită egală cu 7, în caz negativ spuneți de ce nu este corect.

```c++
#include <iostream.h>

float f(float f)
{
    if(f) throw f;
    return f/2;
}

int main()
{
    int x;

    try
    {
        cout << "Da-mi un numar intreg: ";
        cin >> x;
        if(x) f(x);
        else throw x;
        cout << "Numarul " << x << " e bun!" << endl;
    }
    catch (int i)
    {
        cout << "Numarul " << i << " nu e bun!" << endl;
    }
    
    return 0;
}
```

<a name="teorie"></a>
## Teorie
1\.  Spuneți ce reprezintă o funcție virtuală și în ce condiții o funcție virtuală definește o clasă
abstractă.  
2\.  Spuneți pe scurt prin ce se caracterizează un câmp static al unei clase.  
3\.  Spuneți ce reprezintă o funcție prietenă (friend) a unei clase.  
4\.  Spuneți dacă o variabilă constantă poate fi transmisă ca parametru al unei funcții și dacă
da, în ce situații. Justificați.  
5\.  Descrieți pe scurt ce reprezintă obiectul implicit al unei metode.  
6\.  Descrieți pe scurt ce reguli verifică supraîncărcarea operatorilor.  
7\.  Descrieți pe scurt diferența dintre funcțiile care returnează 
valoare și cele care returnează referință.  
8\.  Descrieți pe scurt cum se pot defini funcții de conversie între tipuri (clase).  
9\.  Spuneți care este diferența dintre clasa generică (template) și clasa abstractă și în
ce situații se folosește fiecare dintre ele.  
10\. Descrieți pe scurt diferența dintre transferul prin valoare și transferul prin
referință al parametrilor în cazul apelului unei funcții.  
11\. Spuneți pe scurt prin ce se caracterizează o metodă statică a unei clase.  
12\. Spuneți care este diferența dintre incluziunea de clase și moștenirea de clase și când se folosește fiecare metodă.  
13\. Descrieți pe scurt constructorul de copiere și situațiile în care 
acesta este folosit.  
14\. Descrieți pe scurt ce reprezintă obiectul implicit al unei funcții.  
15\. Descrieți diferența dintre un pointer și o referință.  
16\. Descrieți pe scurt cum puteți prelua o dată prin incluziune și a doua 
oară prin moștenire o clasă numar într-o clasă lista care descrie liste 
nevide de dimensiune variabilă de elemente de tip numar.  
17\. Descrieți pe scurt metoda de identificare a tipului în timpul rulării 
(RTTI).  
18\. Spuneți dacă o variabilă constantă poate fi transmisă ca parametru al 
unei funcții și dacă da, în ce situații. Justificați.  
