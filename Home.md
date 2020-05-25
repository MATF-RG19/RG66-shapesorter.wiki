# Wiki stranica za RG66-shapesorter


Dodata mogucnost nasumicnog genersanja figura na x ili y osi. Za sada, figure nestanu kada stignu do koordinatnog pocetka. U planu je da centralna kocka ima razlicite oblike(ili boje) na stranicama, i potrebno je poklopiti odgovarajuce stranice sa generisanom figurom.

![Inicijalna verzija ShapeSorter-a](https://github.com/MATF-RG19/RG66-shapesorter/blob/master/images/rg1.png)

Naredni ciljevi
* Srediti stranice centralne kocke
* refaktorisati kod
* proveriti poklapanja kada figura stigne do koordinatnog pocetka

----------------------------------------------------------------------------------
* Dodati razni 2D oblici na stranicama centralne kocke
* Promenjena struktura projekta
* Dodata delimicna provera(samo za jedan oblik) poklapanja figura sa centralnom kockom

![update1](https://github.com/MATF-RG19/RG66-shapesorter/blob/master/images/rg2.png)

Dodata je funkcionalnost da ako imamo, npr, kocku koja se spusta duz pozitivne y-ose, i ako se na stranici centralne kocke cija je normala pozitivna y-osa nalazi kvadrat, program se prekida(radi testiranja, ove ce se primenjivati ako se oblici ne poklapaju).
Naredni plan je:
* Dodatno refaktorisanje koda
* Uvodjenje osvetljenja

----------------------------------------------------------------------------------
* Dodate razne figure radi ispunjavanja prostora
* Ispravljena provera "kolizije" sa glavnom kockom, samim tim, osnovna funkcionalnost igrice je gotova

Potrebno je jos ukljuciti osvetljenje.

![update2](https://github.com/MATF-RG19/RG66-shapesorter/blob/master/images/rg3.png)


----------------------------------------------------------------------------------
* Ukljuceno je osvetljenje
* Refaktorisan main.cpp radi postizanja preglednosti

![update3](https://github.com/MATF-RG19/RG66-shapesorter/blob/master/images/rg4.png)

Projekat je spreman za pregledanje.