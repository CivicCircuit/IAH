# Turbepõhimõtted

> **TÕLKEKAVAND**  
> See tõlge on koostatud tehisintellekti abiga.  
> Eesti keelt emakeelena kõnelevad inimesed ja asjaomased spetsialistid peavad tõlke veel üle vaatama.  
> [Määrav on dokumendi ingliskeelne standardversioon.](SECURITY.md)  
> Seda tõlget ei ole heaks kiidetud kasutamiseks praktilises humanitaartöös.

[Avaleht](README.et.md) · [Lihtne inglise keel](SECURITY.simple.md)

**Versioon** 0.1  
**Seis.** Esialgne kavand, teavitamiskorda pole veel kehtestatud

## Kohaldamisala
Need põhimõtted puudutavad IAH koodi, koodihoidlaid, veebisaite, tööriistu ja tehnilisi prototüüpe mõjutavaid turbeprobleeme. Need ei asenda hädaabiteenistusi ega paku kanalit kiireloomulisest eluohust teatamiseks.

## Vastutustundlik avalikustamine
Palun ära avalda paroole, pääsutõendeid, privaatvõtmeid, isikuandmeid ega üksikasjalikke juhiseid, mis võimaldaksid teistel turvanõrkust ära kasutada.

Enne kui IAH kutsub avalikkust üles teatama turvanõrkustest või käitab tundlikku teavet töötlevaid süsteeme, tuleb luua privaatne teavituskanal ja seda katsetada. Kuni siin ei ole kirjas jälgitavat kanalit, ei saa IAH lubada teate konfidentsiaalset vastuvõtmist, kättesaamise kinnitamist, uurimist ega kindlat vastamisaega.

Avalikud arutelud, probleemipiletid ja koodihoidla failid ei ole privaatsed teavituskanalid. Ära postita sinna turvanõrkuse üksikasju ega tundlikku teavet.

Ära mõtle kontaktaadressi välja ega oleta, mis see võiks olla. Kui sobiv aadress või teavituskanal on loodud, lisa see siia ja selgita, kellel on teadetele juurdepääs ja kuidas neid käsitletakse.

## Mida teatesse lisada
Kui ohutu teavituskanal on olemas, võib kasulik teade sisaldada järgmist.
- Probleemi ja selle võimaliku mõju lühikirjeldus.
- Mõjutatud koodihoidla, komponent või versioon.
- Sammud probleemi kordamiseks, millega välditakse teiste inimeste andmetele juurdepääsu, nende muutmist ja avalikustamist.
- Teadaolevad piirangud või riski vähendavad asjaolud.

Ära testi ilma loata süsteeme ega kasuta testimisel loata andmeid. Väldi tegevusi, mis võivad häirida teenuseid, hävitada andmeid, rikkuda privaatsust või seada inimesi ohtu.

## Reageerimise ja puuduste kõrvaldamise põhimõtted
Kui võimalused lubavad, peaks IAH hindama teatatud probleeme nende tõsiduse ja võimaliku kahju järgi, piirama teadetele juurdepääsu, vältima teataja kohta tarbetu teabe kogumist, dokumenteerima otsused ja andma teada parandustest või muudest tulemustest, kui see on ohutu.

Kui tõsine turvanõrkus tekitab vastuvõetamatu riski ja seda ei saa piisavalt maandada, peab IAH asjaomase funktsiooni töö peatama, selle kasutamist piirama või selle võrgust eemaldama. Avalikustamine tuleks ohutust silmas pidades kooskõlastada ning see ei tohiks tekitada inimestele lisakahju ohtu.

## Praegused piirangud
IAH on arengu algusjärgus. Praegu keskendutakse dokumentatsioonile ja uurimistööle. Praegu puuduvad eraldi turbemeeskond, jälgitav turvanõrkustest teatamise kanal, intsidentidele reageerimise teenus ja tagatud vastamisajad. Tööd, mis nõuab kaitsemeetmeid või intsidentidele reageerimise korraldust, mida IAH ei suuda tagada, ei tohi alustada ega jätkata. Süsteeme, mis töötlevad tundlikku teavet, täidavad turbe või ohutuse seisukohalt kriitilisi funktsioone või millega muul viisil kaasnevad suured riskid, ei tohi kasutusele võtta enne, kui on tagatud asjakohane turbe ja intsidentide käsitlemise korraldus.

Laiemate turvalisuse tagamise ja riskijuhtimise nõuete kohta loe [juhtimisraamistikust](GOVERNANCE.et.md) ning praeguse osalemiskorra kohta [avalehelt](README.et.md).
