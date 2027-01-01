# Sikkerhedspolitik

> **Udkast til oversættelse**  
> Denne oversættelse er udarbejdet med hjælp fra kunstig intelligens.  
> Den afventer gennemgang af personer med dansk som modersmål og relevante fagfolk.  
> [Det er den almindelige engelske udgave af dokumentet, der er gældende.](SECURITY.md)  
> Oversættelsen er ikke godkendt til brug i praktisk humanitært arbejde.

[Forside](README.da.md) · [Let engelsk](SECURITY.simple.md)

**Version:** 0.1  
**Status:** Første udkast. Der er endnu ikke etableret ordninger for indberetning

## Anvendelsesområde
Denne politik omhandler sikkerhedsproblemer, der berører IAH’s kode, projektarkiver, websteder, værktøjer og tekniske prototyper. Den erstatter ikke nødtjenester og giver ikke adgang til en kanal, hvor man kan indberette akut livsfare.

## Ansvarlig videregivelse af oplysninger
Undlad at offentliggøre adgangskoder, adgangstokens, private nøgler, personoplysninger eller detaljerede anvisninger, som vil gøre andre i stand til at udnytte en sårbarhed.

Der skal etableres og afprøves en privat indberetningsvej, før IAH opfordrer offentligheden til at indberette sårbarheder eller driver systemer, der behandler følsomme oplysninger. Indtil der her er angivet en indberetningsvej, som nogen holder øje med, kan IAH ikke love fortrolig modtagelse, kvittering for modtagelsen, en undersøgelse eller en bestemt svartid.

Offentlige diskussioner, sager i projektets sagssystem og filer i projektarkivet er ikke private indberetningsveje. Læg ikke detaljer om sårbarheder eller følsomme oplysninger dér.

Find ikke selv på en kontaktadresse, og gå ikke ud fra, at en bestemt adresse er den rigtige. Når en egnet adresse eller indberetningskanal er etableret, skal du tilføje den her og forklare, hvem der har adgang til indberetningerne, og hvordan de vil blive behandlet.

## Hvad kan en indberetning indeholde?
Når der findes en sikker indberetningsvej, kan en nyttig indberetning indeholde følgende:
- En kort beskrivelse af problemet og dets mulige konsekvenser.
- Det berørte projektarkiv, den berørte komponent eller version.
- Trin til at genskabe problemet uden at tilgå, ændre eller blotlægge andres data.
- Eventuelle kendte begrænsninger eller forhold, der mindsker risikoen.

Foretag ikke test på systemer eller data uden tilladelse. Undgå handlinger, der kan forstyrre tjenester, ødelægge data, krænke privatlivets fred eller udsætte mennesker for fare.

## Principper for håndtering og afhjælpning
I det omfang kapaciteten tillader det, bør IAH vurdere indberettede problemer ud fra deres alvor og mulige skadevirkninger, begrænse adgangen til indberetninger, undgå unødig indsamling af oplysninger om den, der indberetter, dokumentere beslutninger og oplyse om afhjælpning eller andre resultater, når det er sikkert.

Hvis en alvorlig sårbarhed medfører en uacceptabel risiko, og der ikke er mulighed for at begrænse risikoen tilstrækkeligt, skal IAH sætte den berørte funktion på pause, begrænse den eller tage den ud af drift. Offentliggørelse bør koordineres med hensyn til sikkerheden og bør ikke udsætte mennesker for yderligere skade.

## Nuværende begrænsninger
IAH er i en tidlig udviklingsfase. Arbejdet fokuserer i øjeblikket på dokumentation og forskning. Der er endnu ikke et særskilt sikkerhedsteam, en overvåget kanal til indberetning af sårbarheder, en tjeneste til håndtering af sikkerhedshændelser eller garanterede svartider. Arbejde, der kræver beskyttelsesforanstaltninger eller ordninger for håndtering af hændelser, som IAH ikke kan stille til rådighed, må hverken påbegyndes eller fortsættes. Systemer, der behandler følsomme oplysninger, udfører funktioner, der er afgørende for beskyttelse mod sikkerhedstrusler eller for forebyggelse af skade, eller som på anden måde indebærer store risici, må ikke tages i brug, før der er indført passende ordninger for sikkerhed og håndtering af hændelser.

Se [rammerne for ledelse](GOVERNANCE.da.md) for de bredere krav til beskyttelse mod skade og risikostyring og [forsiden](README.da.md) for de gældende muligheder for deltagelse.
