# Retningslinjer for IT-tryggleik

> **UTKAST TIL OMSETJING**  
> Denne omsetjinga er utarbeidd med hjelp frå KI.  
> Det står att å få omsetjinga vurdert av folk med nynorsk som morsmål og av relevante fagfolk.  
> [Det er den engelske standardversjonen av dokumentet som gjeld.](SECURITY.md)  
> Denne omsetjinga er ikkje godkjend for operativ bruk i humanitært arbeid.

[Heim](README.nn.md) · [Enkel engelsk](SECURITY.simple.md)

**Versjon:** 0.1  
**Status:** Første utkast. Ordningar for varsling er enno ikkje på plass.

## Verkeområde
Desse retningslinjene gjeld tryggleiksproblem som påverkar koden, kodelagera, nettstadene, verktøya og dei tekniske prototypane til IAH. Dei erstattar ikkje naudtenester og gir ingen kanal for å varsle om akutt livsfare.

## Ansvarleg varsling om sårbarheiter
Vi ber deg om ikkje å offentleggjere passord, tilgangstoken, private nøklar, personopplysningar eller detaljerte instruksjonar som ville gjere det mogleg for andre å utnytte ei sårbarheit.

Ein privat varslingskanal må opprettast og testast før IAH inviterer allmenta til å melde frå om sårbarheiter eller driv system som handterer sensitive opplysningar. Før ein kanal som blir følgd opp, er oppført her, kan ikkje IAH love fortruleg mottak, stadfesting av mottak, gransking eller ei bestemt svartid.

Offentlege diskusjonar, saker og filer i kodelager er ikkje private varslingskanalar. Ikkje legg ut detaljar om sårbarheiter eller sensitive opplysningar der.

Ikkje dikt opp eller gjett deg til ei kontaktadresse. Når ei eigna adresse eller ein eigna varslingskanal er på plass, før adressa eller kanalen opp her og forklar kven som får tilgang til meldingane, og korleis dei blir handterte.

## Kva ei melding kan innehalde
Når ein trygg varslingskanal er tilgjengeleg, kan ei nyttig melding innehalde:
- Ei kort skildring av problemet og dei moglege følgjene.
- Kva kodelager, komponent eller versjon det gjeld.
- Steg for å gjenskape problemet utan å skaffe seg tilgang til, endre eller røpe data som tilhøyrer andre.
- Eventuelle kjende avgrensingar eller forhold som reduserer risikoen.

Ikkje test system eller data utan løyve. Unngå handlingar som kan forstyrre tenester, øydeleggje data, krenkje personvernet eller setje folk i fare.

## Prinsipp for oppfølging og utbetring
Så langt kapasiteten tillet det, bør IAH vurdere innmelde problem ut frå kor alvorlege dei er og kva skade dei kan valde, avgrense tilgangen til meldingane, unngå å samle inn unødige opplysningar om den som varslar, dokumentere avgjerder og informere om utbetringar eller andre utfall når det er trygt.

Dersom ei alvorleg sårbarheit fører til uakseptabel risiko og det ikkje finst tilstrekkelege tiltak for å redusere risikoen, må IAH setje den aktuelle funksjonen på pause, avgrense han eller ta han av nettet. Offentleggjering bør samordnast med omsyn til tryggleiken og bør ikkje utsetje folk for meir skade.

## Avgrensingar i dag
IAH er i ein tidleg utviklingsfase. Arbeidet dreier seg no først og fremst om dokumentasjon og forsking. Vi har førebels korkje eit eige team som arbeider med sikring, ein kanal for varsling om sårbarheiter som blir følgd opp, ei teneste for handtering av hendingar eller garanterte svartider. Arbeid som krev vernetiltak eller ordningar for handtering av hendingar som IAH ikkje kan stille med, må korkje setjast i gang eller halde fram. System som handterer sensitive opplysningar, utfører funksjonar som er kritiske for sikring eller for tryggleik, eller på andre måtar inneber høg risiko, må ikkje takast i bruk før det finst eigna ordningar for sikring og handtering av hendingar.

Sjå [rammeverket for styring](GOVERNANCE.nn.md) for dei overordna krava til vern mot skade og risikohandtering og [framsida](README.nn.md) for dei gjeldande ordningane for deltaking.
