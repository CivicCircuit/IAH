# Sigurnosna politika

> **NACRT — Napomena o prijevodu**  
> Ovaj je prijevod pripremljen uz pomoć umjetne inteligencije.  
> Prijevod još trebaju pregledati izvorni govornici hrvatskog jezika i stručnjaci za odgovarajuća područja.  
> [Mjerodavna je standardna engleska inačica dokumenta.](SECURITY.md)  
> Ovaj prijevod nije odobren za operativnu uporabu u humanitarnom radu.

[Početna stranica](README.hr.md) · [Jednostavni engleski](SECURITY.simple.md)

**Inačica:** 0.1  
**Status:** Početni nacrt. Postupci za prijavljivanje još nisu uspostavljeni.

## Područje primjene
Ova se politika odnosi na sigurnosne probleme koji utječu na programski kod, repozitorije, mrežne stranice, alate i tehničke prototipove inicijative IAH. Ne zamjenjuje hitne službe i ne pruža kanal za prijavljivanje neposrednih prijetnji životu.

## Odgovorno otkrivanje ranjivosti
Molimo vas da ne objavljujete lozinke, pristupne tokene, privatne ključeve, osobne podatke ni detaljne upute koje bi drugima omogućile iskorištavanje ranjivosti.

Prije nego što IAH pozove javnost na prijavljivanje ranjivosti ili počne upravljati sustavima koji obrađuju osjetljive informacije, mora se uspostaviti i ispitati način za privatno prijavljivanje. Dok ovdje ne bude naveden način prijavljivanja koji se nadzire, IAH ne može obećati povjerljiv primitak prijave, potvrdu primitka, istragu ni rok za odgovor.

Javne rasprave, prijave problema i datoteke u repozitoriju ne služe za privatno prijavljivanje. Nemojte ondje objavljivati pojedinosti o ranjivostima ni osjetljive informacije.

Nemojte izmišljati ni pretpostavljati adresu za kontakt. Kada se uspostavi odgovarajuća adresa ili kanal za prijavljivanje, navedite te podatke ovdje i objasnite tko može pristupiti prijavama i kako će se s njima postupati.

## Što navesti u prijavi
Kada bude dostupan siguran način prijavljivanja, u prijavu može biti korisno uključiti:
- Kratak opis problema i njegova mogućeg učinka.
- Repozitorij, komponentu ili inačicu na koju problem utječe.
- Korake za ponavljanje problema kojima se izbjegava pristup tuđim podacima, njihovo mijenjanje ili otkrivanje.
- Sva poznata ograničenja ili čimbenike koji ublažavaju rizik.

Nemojte provoditi ispitivanja na sustavima ili podacima bez odobrenja. Izbjegavajte postupke koji bi mogli poremetiti rad usluga, uništiti podatke, narušiti privatnost ili izložiti ljude riziku.

## Načela odgovora na probleme i njihova otklanjanja
Kada mu to mogućnosti dopuštaju, IAH bi trebao procjenjivati prijavljene probleme prema ozbiljnosti i mogućoj šteti, ograničiti pristup prijavama, izbjegavati nepotrebno prikupljanje podataka o prijaviteljima, dokumentirati odluke te obavijestiti o otklanjanju problema ili drugim ishodima kada je to sigurno.

Ako ozbiljna ranjivost stvara neprihvatljiv rizik, a nema odgovarajućeg načina da se on ublaži, IAH mora privremeno obustaviti ili ograničiti rad zahvaćene funkcije ili je isključiti iz mreže. Javnu objavu trebalo bi koordinirati vodeći računa o sigurnosti i njome ne bi trebalo ljude izlagati dodatnoj šteti.

## Trenutačna ograničenja
IAH je u ranoj fazi razvoja. Trenutačno se bavi dokumentacijom i istraživanjem. Zasad nema poseban tim za sigurnost, nadzirani kanal za prijavljivanje ranjivosti, službu za odgovor na incidente ni zajamčene rokove za odgovor. Rad koji zahtijeva zaštitne mjere ili postupke za odgovor na incidente koje IAH ne može osigurati ne smije započeti ni nastaviti se. Sustavi koji obrađuju osjetljive informacije, obavljaju funkcije ključne za zaštitu sustava ili za sigurnost ljudi ili na drugi način uključuju visoke rizike ne smiju se pustiti u rad dok se ne uspostave odgovarajuće sigurnosne mjere i postupci za rješavanje incidenata.

Šire zahtjeve za zaštitu od štetnog postupanja i upravljanje rizicima potražite u [Okviru upravljanja](GOVERNANCE.hr.md), a trenutačne mogućnosti sudjelovanja na [početnoj stranici](README.hr.md).
