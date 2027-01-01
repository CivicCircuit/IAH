# Retningslinjer for sikkerhet

> **UTKAST TIL OVERSETTELSE**  
> Oversettelsen er utarbeidet med hjelp fra KI.  
> Det gjenstår å få oversettelsen gjennomgått av morsmålsbrukere og relevante fagpersoner.  
> [Det er dokumentet på standardengelsk som gjelder.](SECURITY.md)  
> Oversettelsen er ikke godkjent for operativ bruk i humanitært arbeid.

[Forside](README.nb.md) · [Enkel engelsk](SECURITY.simple.md)

**Versjon:** 0.1  
**Status:** Første utkast. Varslingsordninger er ennå ikke på plass.

## Virkeområde
Disse retningslinjene gjelder sikkerhetsproblemer som berører kode, kodelagre, nettsteder, verktøy og tekniske prototyper hos IAH. De erstatter ikke nødtjenester og gir ingen kanal for å melde fra om akutt livsfare.

## Ansvarlig varsling om sårbarheter
Ikke publiser passord, tilgangstokener, private nøkler, personopplysninger eller detaljerte instruksjoner som vil gjøre det mulig for andre å utnytte en sårbarhet.

En privat varslingskanal må være opprettet og testet før IAH inviterer allmennheten til å sende inn meldinger om sårbarheter eller driver systemer som behandler sensitive opplysninger. Før en kanal som følges opp, er oppført her, kan IAH ikke love konfidensielt mottak, bekreftelse på mottak, undersøkelse eller noen bestemt svartid.

Offentlige diskusjoner, saker og filer i kodelageret er ikke private varslingskanaler. Ikke legg ut detaljer om sårbarheter eller sensitive opplysninger der.

Ikke finn på eller gjett deg til en kontaktadresse. Legg til en egnet adresse eller varslingskanal her når den er opprettet, og forklar hvem som har tilgang til meldingene, og hvordan de vil bli håndtert.

## Hva bør en melding inneholde?
Når en trygg varslingskanal er tilgjengelig, kan en nyttig melding inneholde:
- En kort beskrivelse av problemet og hvilke følger det kan få.
- Hvilket kodelager, hvilken komponent eller hvilken versjon som er berørt.
- Trinn for å gjenskape problemet uten å få tilgang til, endre eller eksponere andres data.
- Eventuelle kjente begrensninger eller forhold som reduserer risikoen.

Ikke utfør tester på systemer eller data uten tillatelse. Unngå handlinger som kan forstyrre tjenester, ødelegge data, krenke personvernet eller sette folk i fare.

## Prinsipper for oppfølging og utbedring
Når kapasiteten tillater det, bør IAH vurdere innmeldte problemer ut fra alvorlighetsgrad og mulig skade, begrense tilgangen til meldingene, unngå å samle inn unødvendige opplysninger om den som melder fra, dokumentere beslutninger og informere om utbedringer eller andre utfall når det er trygt.

Hvis en alvorlig sårbarhet medfører uakseptabel risiko og det ikke finnes tilstrekkelige tiltak for å redusere risikoen, må IAH sette den berørte funksjonen på pause, begrense den eller koble den fra nettet. Offentliggjøring bør samordnes med tanke på trygghet og bør ikke utsette folk for ytterligere skade.

## Begrensninger i dag
IAH er i en tidlig utviklingsfase. Arbeidet dreier seg nå om dokumentasjon og forskning. Initiativet har for tiden verken en egen sikkerhetsgruppe, en kanal der meldinger om sårbarheter følges opp, en tjeneste for håndtering av hendelser eller garanterte svartider. Hvis IAH ikke kan sørge for beskyttelsestiltak eller ordninger for håndtering av hendelser som arbeidet krever, må arbeidet verken startes eller videreføres. Systemer som behandler sensitive opplysninger, utfører funksjoner som er kritiske for sikring eller for trygghet, eller på annen måte innebærer høy risiko, må ikke tas i bruk før egnede ordninger for sikkerhet og hendelseshåndtering er på plass.

Se [rammeverket for styring](GOVERNANCE.nb.md) for de overordnede kravene til beskyttelse og risikohåndtering og [forsiden](README.nb.md) for oppdatert informasjon om ordningene for deltakelse.
