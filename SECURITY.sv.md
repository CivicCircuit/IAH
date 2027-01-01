# Säkerhetspolicy

> **Översättningsutkast**  
> Den här översättningen har tagits fram med hjälp av AI.  
> Granskning av personer med svenska som modersmål och av sakkunniga inom berörda områden återstår.  
> [Det är standardversionen av dokumentet på engelska som gäller.](SECURITY.md)  
> Översättningen är inte godkänd för operativ användning i humanitärt arbete.

[Startsida](README.sv.md) · [Enkel engelska](SECURITY.simple.md)

**Version:** 0.1  
**Status:** Första utkastet. Rapporteringsrutiner har ännu inte inrättats.

## Tillämpningsområde
Denna policy gäller säkerhetsfrågor som berör IAH:s kod, kodarkiv, webbplatser, verktyg och tekniska prototyper. Den ersätter inte akuttjänster och erbjuder ingen kanal för att rapportera akuta hot mot människoliv.

## Ansvarsfullt offentliggörande
Publicera inte lösenord, åtkomsttoken, privata nycklar, personuppgifter eller detaljerade anvisningar som skulle göra det möjligt för andra att utnyttja en sårbarhet.

En privat rapporteringsväg måste inrättas och testas innan IAH uppmanar allmänheten att rapportera sårbarheter eller driver system som hanterar känsliga uppgifter. Innan en bevakad rapporteringsväg anges här kan IAH inte utlova konfidentiellt mottagande, mottagningsbekräftelse, utredning eller någon viss svarstid.

Offentliga diskussioner, ärenden och filer i kodarkiv är inte privata rapporteringsvägar. Lägg inte ut detaljer om sårbarheter eller känsliga uppgifter där.

Hitta inte på en kontaktadress och gissa inte vilken adress som gäller. Ange en lämplig adress eller rapporteringskanal här när den har inrättats och förklara vilka som kan ta del av rapporterna och hur de kommer att hanteras.

## Vad en rapport kan innehålla
När det finns en trygg rapporteringsväg kan en användbar rapport innehålla följande.
- En kort beskrivning av problemet och dess möjliga konsekvenser.
- Vilket kodarkiv, vilken komponent eller vilken version som berörs.
- Steg för att återskapa problemet utan att komma åt, ändra eller röja andras data.
- Eventuella kända begränsningar eller faktorer som minskar risken.

Testa inte system eller data utan tillstånd. Undvik att göra något som kan störa tjänster, förstöra data, inkräkta på den personliga integriteten eller utsätta människor för risk.

## Principer för hantering och åtgärder
I den mån kapaciteten medger bör IAH bedöma rapporterade problem utifrån hur allvarliga de är och vilken skada de kan orsaka, begränsa åtkomsten till rapporter, undvika att i onödan samla in uppgifter om den som rapporterar, dokumentera beslut och informera om åtgärder eller andra resultat när det är säkert.

Om en allvarlig sårbarhet skapar en oacceptabel risk och det inte går att minska risken tillräckligt måste IAH pausa, begränsa eller stänga av den berörda funktionen. Offentliggörande bör samordnas med hänsyn till säkerheten och bör inte utsätta människor för ytterligare skada.

## Nuvarande begränsningar
IAH befinner sig i ett tidigt utvecklingsskede. Arbetet är för närvarande inriktat på dokumentation och forskning. I nuläget finns ingen särskild säkerhetsgrupp, ingen bevakad kanal för rapportering av sårbarheter, ingen tjänst för incidenthantering och inga garanterade svarstider. Arbete som kräver skyddsåtgärder eller rutiner för incidenthantering som IAH inte kan tillhandahålla får varken påbörjas eller fortsätta. System som hanterar känsliga uppgifter, utför funktioner som är kritiska för skyddet mot säkerhetshot eller för säkerheten mot olyckor och skador eller som på annat sätt medför höga risker får inte tas i bruk förrän lämpliga säkerhetsåtgärder och rutiner för incidenthantering är på plats.

Se [ramverket för styrning](GOVERNANCE.sv.md) för de övergripande kraven på skyddsarbete och riskhantering och [startsidan](README.sv.md) för information om hur deltagandet är ordnat i nuläget.
