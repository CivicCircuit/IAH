# Politika tehničke sigurnosti

> **NACRT — Napomena o prijevodu**  
> Ovaj prijevod pripremljen je uz pomoć vještačke inteligencije.  
> Još se čeka da prijevod pregledaju izvorni govornici i stručnjaci iz odgovarajućih oblasti.  
> [Mjerodavna je standardna engleska verzija dokumenta.](SECURITY.md)  
> Ovaj prijevod nije odobren za operativnu upotrebu u humanitarnom radu.

[Početna stranica](README.bs.md) · [Jednostavni engleski](SECURITY.simple.md)

**Verzija:** 0.1  
**Status:** Početni nacrt. Postupci prijavljivanja još nisu uspostavljeni.

## Područje primjene
Ova politika odnosi se na sigurnosne probleme koji utiču na kod, repozitorije, internetske stranice, alate i tehničke prototipe inicijative IAH. Ona ne zamjenjuje hitne službe niti pruža kanal za prijavljivanje neposrednih prijetnji životu.

## Odgovorno otkrivanje ranjivosti
Molimo vas da ne objavljujete lozinke, pristupne tokene, privatne ključeve, lične podatke ili detaljne upute koje bi drugima omogućile da iskoriste ranjivost.

Prije nego što IAH pozove javnost da prijavljuje ranjivosti ili počne upravljati sistemima koji obrađuju osjetljive informacije, mora se uspostaviti i ispitati način privatnog prijavljivanja. Dok se ovdje ne navede kanal za prijavljivanje koji se prati, IAH ne može obećati povjerljiv prijem prijave, potvrdu prijema, istragu ni rok za odgovor.

Javne rasprave, prijave problema i datoteke repozitorija nisu privatni kanali za prijavljivanje. Nemojte tamo objavljivati pojedinosti o ranjivostima ni osjetljive informacije.

Nemojte izmišljati adresu za kontakt niti pretpostavljati koja je. Kada se uspostavi odgovarajuća adresa ili kanal za prijavljivanje, navedite ih ovdje i objasnite ko može pristupiti prijavama i kako će se s njima postupati.

## Šta uključiti u prijavu
Kada bude dostupan siguran način prijavljivanja, korisna prijava može uključivati:
- Sažet opis problema i njegovog mogućeg uticaja.
- Repozitorij, komponentu ili verziju na koju problem utiče.
- Korake za ponavljanje problema bez pristupanja tuđim podacima, njihovog mijenjanja ili otkrivanja.
- Sva poznata ograničenja ili faktore koji ublažavaju rizik.

Ne provodite testove na sistemima ili podacima bez ovlaštenja. Izbjegavajte radnje koje bi mogle poremetiti pružanje usluga, uništiti podatke, narušiti privatnost ili izložiti ljude riziku.

## Načela reagovanja i otklanjanja problema
Kada mu kapaciteti to dopuštaju, IAH bi trebao procijeniti prijavljene probleme prema ozbiljnosti i mogućoj šteti, ograničiti pristup prijavama, izbjegavati nepotrebno prikupljanje podataka o osobi koja prijavljuje problem, dokumentovati odluke i obavijestiti o otklanjanju problema ili drugim ishodima kada je to sigurno.

Ako ozbiljna ranjivost stvara neprihvatljiv rizik i nisu dostupne odgovarajuće mjere za njegovo ublažavanje, IAH mora privremeno obustaviti ili ograničiti rad pogođene funkcije ili je isključiti s mreže. Javno otkrivanje ranjivosti trebalo bi koordinirati vodeći računa o sigurnosti ljudi i ono ih ne bi trebalo izlagati dodatnoj šteti.

## Trenutna ograničenja
IAH je u ranoj fazi razvoja. Trenutni rad usmjeren je na dokumentaciju i istraživanje. Trenutno ne postoje poseban tim za tehničku sigurnost, kanal za prijavljivanje ranjivosti koji se prati, služba za reagovanje na incidente ni garantovani rokovi za odgovor. Rad koji zahtijeva zaštitne mjere ili postupke reagovanja na incidente koje IAH ne može osigurati ne smije se ni započeti ni nastaviti. Sistemi koji obrađuju osjetljive informacije, obavljaju funkcije ključne za tehničku sigurnost ili sigurnost ljudi ili na drugi način nose visoke rizike ne smiju se uvesti u upotrebu dok se ne uspostave odgovarajuće mjere tehničke sigurnosti i postupci za rješavanje incidenata.

Šire zahtjeve u pogledu zaštite i upravljanja rizicima potražite u [Okviru upravljanja](GOVERNANCE.bs.md), a informacije o trenutnim načinima učešća na [početnoj stranici](README.bs.md).
