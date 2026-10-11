# Dart

# Sadržaj
1. [Varijable](#1-varijable)
   - [1.1 Osnovni tipovi podataka](#11-osnovni-tipovi-podataka)
   - [1.2 Dynamic i var](#12-dynamic-i-var)
   - [1.3 Final](#13-final)
   - [1.4 Const](#14-const)
2. [Operatori](#2-operatori)
   - [2.1 Aritmetički operatori](#21-aritmetički-operatori)
   - [2.2 Usporedni operatori](#22-usporedni-operatori)
   - [2.3 Logički operator](#23-logički-operator)
   - [2.4 Operator dodjeljivanja](#24-operator-dodjeljivanja)
   - [2.5 Inkrement i dekrement](#25-inkrement-i-dekrement)
   - [2.6 Null operatori](#26-null-operatori)
3. [Grananje](#3-grananje)
4. [Petlje](#4-petlje)
5. [Funkcije](#5-funkcije)
6. [Liste, Setovi, Mape](#6-liste-setovi-mape)
7. [Klase](#7-klase)
8. [Nasljeđivanje](#8-nasljeđivanje)
9. [Interface](#9-interface)
10. [Agregacija](#10-agregacija)
11. [Kompozicija](#11-kompozicija)
12. [Izvori](#12-izvori)


***


# 1. Varijable

Varijable služe za pohranjivanje podataka koje program koristi tijekom izvođenja.
U Dartu svaka varijabla ima određeni tip. Npr int za cijele brojeve, double za decimalne brojeve.

### 1.1 Osnovni tipovi podataka
U ovom primjeru prikazani su osnovni tipovi podataka u Dartu. 
Varijablama se dodjeljuju vrijednosti koje se zatim ispisuju pomoću naredbe print().
```
void main() {
  int num = 1;
  double price = 0.5;
  String ime = "ivan";
  bool truth = false;
  List lista = [1,2,3];
  Set skup = {1,2,3};
  Null nesto = null;

  print(num);
  print(price);
  print(ime);
  print(truth);
  print(lista);
  print(skup);
  print(nesto);
}
```
Kod vraća
```
1
0.5
ivan
false
[1,2,3]
{1,2,3}
null
```

### 1.2 Dynamic i var
U ovom primjeru prikazana je razlika između dynamic i var. 
Dynamic dopušta promjenu tipa vrijednosti, dok var automatski određuje tip prema početnoj vrijednosti.
```
void main() {
  //dynamic
  dynamic num = 1;
  print(num);
  
  num = "ivan";
  print(num);

  //var
  var broj = 1;
  print(broj);
}
```
Kod vraća
```
1
ivan
1
```
### 1.3 Final
U ovom primjeru prikazuje se korištenje final, kojom se varijabli dodjeljuje vrijednost koja se kasnije ne može ponovno promijeniti.
```
void main() {
  final ime = "mate";
  print(ime);
}

void main() {
  final ime = "mate";
  print(ime);

  ime = "ivan";
  print(ime);
}
```
Kod vraća
```
mate
```
### 1.4 Const
U ovom primjeru prikazuje se korištenje const za definiranje konstanti čije su vrijednosti poznate tijekom prevođenja programa.
```
void main() {
  const ime = "mate";
  print(ime);
}

void main() {
  const broj = rand();
  print(broj);
}
```
Kod vraća
```
mate
```
# 2. Operatori
Operatori omogućuju izvođenje računskih operacija, usporedbu vrijednosti, provjeru uvjeta i dodjeljivanje novih vrijednosti varijablama.
### 2.1 Aritmetički operatori
U ovom primjeru prikazani su aritmetički operatori za zbrajanje, oduzimanje, množenje, dijeljenje i računanje ostatka dijeljenja.
```
void main() {
  int zbrajanje = 20+20;
  int oduzimanje = 20-20;
  int mnozenje = 20*20;
  double dijeljenje = 20/20;
  int modulo = 20%20;

  print(zbrajanje);
  print(oduzimanje);
  print(mnozenje);
  print(dijeljenje);
  print(modulo);
}
```
Kod vraća
```
40
0
400
1
0
```
### 2.2 Usporedni operatori
U ovom primjeru prikazani su usporedni operatori koji provjeravaju odnose između vrijednosti i vraćaju rezultat true ili false.
```
void main() {
  int broj1 = 2;
  int broj2 = 2;
  int broj3 = 2;
  int broj4 = 2;
  int broj5 = 2;
  int broj6 = 2;

  print(broj1 == 2);
  print(broj2 != 2);
  print(broj3 < 2);
  print(broj4 > 2);
  print(broj5 <= 2);
  print(broj6 >= 2);
}
```
Kod vraća
```
true
false
false
false
true
true
```
### 2.3 Logički operator
U ovom primjeru prikazani su logički operatori &&, || i !, koji služe za odobravanje i negiranje logičkih uvjeta.
```
void main() {
  bool ImaOsobnu = true;
  bool ImaIksicu = true;
  int godina = 20;

  print(godina >= 18 && ImaOsobnu);
  print(ImaIksicu || ImaOsobnu);
  print(!ImaOsobnu);
}
```
Kod vraća
```
true
true
false
```
### 2.4 Operator dodjeljivanja
U ovom primjeru prikazani su operatori dodjeljivanja koji mijenjaju postojeću vrijednost varijable pomoću računskih operacija.
```
void main() {
  double age = 10;
  print(age);
  age += 5;
  print(age);
  age -= 5;
  print(age);
  age *= 5;
  print(age);
  age /= 5;
}
```
Kod vraća
```
10
15
10
50
10
```
### 2.5 Inkrement i dekrement
U ovom primjeru prikazani su operatori ++ i --, kojima se vrijednost varijable povećava ili smanjuje za jedan.
```
void main() {
  int a = 5;
  print(a);
  a++;
  print(a);
  a--;
  print(a);
}
```
Kod vraća
```
5
6
5
```
### 2.6 Null operatori
U ovom primjeru prikazani su operatori ??, ?. i ??=, koji pomažu pri rad s varijablama koje mogu sadržavati vrijednost null.
```
void main() {
  String? ime;

  print(ime ?? "Nema Imena");
  print(ime?.length);

  ime ??= "marko";
  print(ime);
}
```
Kod vraća
```
Nema Imena
Null
Marko
```
# 3. Grananje
U ovom primjeru prikazuje se korištenje naredbi if, else if i else za izvršavanje različitih dijelova koda ovisno o ispunjenosti uvjeta.
```
void main() {
  int broj = 5;

  if(broj > 2){
    print("Broj je veći od 2");
  }

  if(broj >5){
    print("broj je veći od 2");
  }else if(broj > 4){
    print("broj je veći od 4");
  }

  if(broj > 6){
    print("Broj je veći od 6");
  }else if(broj > 7){
    print("broj je veći od 4");
  }else{
    print("broj je veći od 2");
  }
}
```
Kod vraća
```
Broj je veći od 2
Broj je veći od 4
Broj je veći od 2
```
# 4. Petlje
U ovom primjeru prikazane su petlje for, while, do-while i for-in, koje služe za ponavljanje naredbi i prolazak kroz elemente liste.
```
void main() {
  int broj = 5;
  List<String> ime = ["ivan","marko","josip"];
  //for
  for(int i = 0; i<10; i++){
    broj++;
  }
  print(broj);

  //while
  while(broj<20){
    broj++;
  }
  print(broj);

  //do-while
  do{
    broj--;
  }while (broj > 10);
  print(broj);

  //for-in
  for(String i in ime){
    print(i);
  }
}
```
Kod vraća
```
15
20
10
ivan
marko
josip
```
# 5. Funkcije
U ovom primjeru prikazuje se definiranje i pozivanje funkcija, korištenje parametara te vraćanje rezultata pomoću naredbe return.
```
void main() {
  int a = 2;
  int b = 3;
  int broj(int a, int b){
    return a+b;
  }
  int zbroj = broj(a,b);
  print(zbroj);

  void text(){
    print("Dobar dan");
  }
  text();
}
```
Kod vraća
```
5
Dobar dan
```
# 6. Liste, Setovi, Mape
U ovom primjeru prikazane su kolekcije List, Set i Map, koje služe za pohranjivanje više vrijednosti u obliku liste elemenata, jedinstvenih elemenata i parova ključeva i vrijednosti.
```
void main() {
  List<int> brojevi = [1,2,2];

  for(int i = 0; i < 3; i++){
    print(brojevi[i]);
  }

  Set<String> ime = {"Ivo", "Marko", "Josip"};
  print(ime);

  Map<String, int> film ={
    "Mrtan ladan": 2002,
    "Tesna koža": 1982,
    "Mi nismo anđeli": 1992
  };
  print(film);
}
```
Kod vraća
```
1
2
2
{Ivo,Marko,Josip}
{Mrtav ladan: 2002, Tesna Koža 1982, Mi nismo anđeči 1992}
```
# 7. Klase
U ovom primjeru prikazuje se definiranje klase Student, njezinih svojstava i konstruktora te pozivanje metode na stvorenom objektu.
```
class Student{
  String ime;
  int _godine;
  Student(this.ime, this._godine);

  void ispis(){
    print("Moje ime je $ime i imam $_godine godina");
  }
}
void main() {
  Student student = Student("ivan",20);
  student.ispis();
}
```
Kod vraća
```
moje ime je ivan i imam 20 godina
```
# 8. Nasljeđivanje
U ovom primjeru prikazuje se nasljeđivanje pomoću ključne riječi extends, pri čemu klasa Student preuzima svojstva i metode klase Osoba te redefinira njezinu metodu.
```
class Osoba{
  String ime;
  Osoba(this.ime);
  ispis(){
    print("Zovem se $ime");
  }
}

class Student extends Osoba{
  Student(String ime):super(ime);
  @override
  ispis(){
    print("moje ime je $ime");
  }
}

void main() {
  Student student = Student("ivan");
  student.ispis();
}
```
Kod vraća
```
moje ime je ivan
```
# 9. Interface
U ovom primjeru prikazuje se korištenje ključne riječi implements, kojom klasa Student implementira metodu definiranu u klasi Osoba.
```
class Osoba{
  ispis(){
    print("Zovem se");
  }
}

class Student implements Osoba{
  @override
  ispis(){
    print("moje ime je marko");
  }
}

void main() {
  Student student = Student();
  student.ispis();
}
```
Kod vraća
```
moje ime je marko
```
# 10. Agregacija
U ovom primjeru prikazuje se agregacija, pri kojoj objekt klase Student sadrži referencu na već stvoreni objekt klase Osoba.
```
class Osoba {
  String ime;

  Osoba(this.ime);
}

class Student {
  String iksica;
  Osoba osoba;

  Student(this.iksica, this.osoba);
}

void main() {
  Osoba osoba = Osoba("ivan");
  Student student = Student("00000", osoba);

  print(student.osoba.ime);
  print(student.iksica);
}
```
Kod vraća
```
ivan
00000
```
# 11. Kompozicija
U ovom primjeru prikazuje se kompozicija, pri kojoj objekt klase Student tijekom stvaranja sam kreira objekte klase Osoba i pohranjuje ih u listu.
```
class Osoba {
  String ime;

  Osoba(this.ime);
}

class Student {
  List<Osoba> osoba;

  Student() : osoba = [Osoba("ivan"),Osoba("Marko")];
}

void main() {
  Student student = Student();
  print(student.osoba[0].ime);
  print(student.osoba[1].ime);
}
```
Kod vraća
```
ivan
marko
```

# 12. Izvori
```
Dart - https://dart.dev/
Dart uvod u jezik - https://dart.dev/language
Geeksforgeeks - https://www.geeksforgeeks.org/dart/dart-tutorial/
Learn The Dart Programming Language - Complete Free Course! - https://www.youtube.com/watch?v=JZukfxvc7Mc
```