# Varnostna politika

> **OSNUTEK PREVODA**  
> Ta prevod je bil pripravljen s pomočjo umetne inteligence.  
> Besedilo morajo pregledati še materni govorci in strokovnjaki z ustreznih področij.  
> [Merodajen je dokument v standardni angleščini.](SECURITY.md)  
> Ta prevod ni odobren za operativno uporabo pri humanitarnem delu.

[Domov](README.sl.md) · [Preprosta angleščina](SECURITY.simple.md)

**Različica:** 0.1  
**Stanje:** Prvi osnutek, postopki za prijavljanje še niso vzpostavljeni

## Področje uporabe
Ta politika obravnava varnostna vprašanja, ki zadevajo kodo, repozitorije, spletna mesta, orodja in tehnične prototipe pobude IAH. Ne nadomešča služb za nujno pomoč in ne zagotavlja kanala za prijavo neposrednih nevarnosti za življenje.

## Odgovorno razkritje
Prosimo, ne objavljajte gesel, dostopnih žetonov, zasebnih ključev, osebnih podatkov ali podrobnih navodil, ki bi drugim omogočila izkoristiti ranljivost.

Preden IAH javnost povabi k prijavljanju ranljivosti ali začne upravljati sisteme, ki obdelujejo občutljive informacije, je treba vzpostaviti in preizkusiti zaseben način prijave. Dokler tukaj ni naveden način prijave, pri katerem nekdo spremlja prejete prijave, IAH ne more obljubiti zaupnega prejema, potrditve prejema, preiskave ali odziva v določenem roku.

Javne razprave, zapisi o težavah v repozitoriju in datoteke repozitorija niso zasebni načini prijave. V njih ne objavljajte podrobnosti o ranljivostih ali občutljivih informacij.

Ne izmišljajte si kontaktnega naslova in ne ugibajte, kateri je pravi. Ko bo vzpostavljen ustrezen naslov ali kanal za prijave, ga dodajte sem in pojasnite, kdo lahko dostopa do prijav in kako bodo obravnavane.

## Kaj vključiti v prijavo
Ko bo na voljo varen način prijave, so v prijavi lahko koristni naslednji podatki:
- Kratek opis težave in njenih morebitnih posledic.
- Prizadeti repozitorij, sestavni del ali različica.
- Koraki za ponovitev težave brez dostopanja do podatkov drugih ljudi, njihovega spreminjanja ali razkrivanja.
- Vse znane omejitve ali dejavniki, ki zmanjšujejo tveganje.

Brez dovoljenja ne izvajajte preizkusov na sistemih ali podatkih. Izogibajte se dejanjem, ki bi lahko motila delovanje storitev, uničila podatke, posegla v zasebnost ali ogrozila ljudi.

## Načela odzivanja in odpravljanja težav
Kolikor dopuščajo zmogljivosti, naj bi IAH prijavljene težave presojala glede na resnost in morebitno škodo, omejila dostop do prijav, se izogibala nepotrebnemu zbiranju podatkov o prijaviteljih, dokumentirala odločitve ter obveščala o odpravi težav ali drugih izidih, kadar je to varno.

Če resna ranljivost povzroči nesprejemljivo tveganje, ki ga ni mogoče ustrezno zmanjšati, mora IAH prizadeto funkcijo začasno ustaviti, jo omejiti ali onemogočiti dostop do nje prek omrežja. Javno razkritje naj bi bilo usklajeno ob upoštevanju varnosti in naj ne bi ljudi izpostavilo dodatni škodi.

## Trenutne omejitve
IAH je na začetni stopnji razvoja. Trenutno se pri delu osredotoča na dokumentacijo in raziskave. Za zdaj nima posebne skupine za varnost, kanala za prijavljanje ranljivosti, na katerem bi spremljali prijave, službe za odzivanje na incidente ali zajamčenih odzivnih časov. Dela, ki zahteva zaščitne ukrepe ali ureditev odzivanja na incidente, ki jih IAH ne more zagotoviti, ni dovoljeno začeti ali nadaljevati. Sistemov, ki obdelujejo občutljive informacije, izvajajo funkcije, ključne za zaščito pred varnostnimi grožnjami ali za preprečevanje poškodb in druge škode, ali so kako drugače povezani z velikimi tveganji, ni dovoljeno uvesti v uporabo, dokler niso vzpostavljeni ustrezni varnostni ukrepi in postopki za obravnavo incidentov.

Širše zahteve glede zaščite pred škodo in obvladovanja tveganj so opisane v [Okviru upravljanja](GOVERNANCE.sl.md), trenutna ureditev sodelovanja pa v [uvodnem dokumentu](README.sl.md).
