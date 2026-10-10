this is what i wrote in my wiki folder in github. How can I make my code act normally aka vertically

# Dart

# Sadržaj
## 1. [Varijable](#1-Varijable)
### 1.1 [Static varijable](#11-Static-varijable)
### 1.2 [Dynamic i var](#12-Dynamic-i-var)
### 1.3 [Final](#13-Final)
### 1.4 [Const](#14-Const)
## 2. [Operatori](#2-Operatori)
### 2.1 [Aritmetički operatori](#21-Aritmetički-operatori)
### 2.2 [Usporedni operatori](#22-Usporedni-operatori)
### 2.3 [Logički operator](#23-Logički-operator)
### 2.4 [Operator dodjeljivanja](#24-Operator-dodjeljivanja)
### 2.5 [Inkrement-i-dekrement](#25-Inkrement-i-dekrement)
### 2.6 [Null operatori](#26-Null-operatori)
## 3. [Grananje](#3-Grananje)
## 4. [Petlje](#4-Petlje)
## 5. [Funkcije](#5-Funkcije)
## 6. [Liste,Setovi,Mape](#6-Liste,Setovi,Mape)
## 7. [Klase](#7-Klase)
## 8. [Nasljeđivanje](#8-Nasljeđivanje)
## 9. [Interface](#9-Interface)
## 10. [Agregacija](#10-Agregacija)
## 11. [Kompozicija](#11-Kompozicija)


***


# 1. Varijable

### 1.1 Static varijable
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
### Const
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
# Operatori

### Aritmetički operatori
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
### Usporedni operatori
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
3x false
3x true
```
### Logički operator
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
### Operator dodjeljivanja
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
### Inkrement i dekrement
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
### Null operatori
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
# Grananje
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
# Petlje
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
# Funkcije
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
# Liste,Setovi,Mape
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
# Klasa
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
# Nasljeđivanje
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
# Interface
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
# Agregacija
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
# Kompozicija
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