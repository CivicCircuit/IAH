# Beveiligingsbeleid

> **Vertaling — CONCEPT**  
> Deze vertaling is met hulp van AI opgesteld.  
> Beoordeling door moedertaalsprekers en deskundigen op de betrokken vakgebieden moet nog plaatsvinden.  
> [De Engelse standaardversie van dit document is leidend.](SECURITY.md)  
> Deze vertaling is niet goedgekeurd voor operationeel gebruik in de humanitaire hulpverlening.

[Startpagina](README.nl.md) · [Eenvoudig Engels](SECURITY.simple.md)

**Versie:** 0.1  
**Status:** Eerste concept, meldregelingen nog niet opgezet

## Reikwijdte
Dit beleid gaat over beveiligingsproblemen met de code, repository’s, websites, hulpmiddelen en technische prototypes van IAH. Het vervangt de hulpdiensten niet en biedt geen kanaal om acuut levensgevaar te melden.

## Verantwoorde bekendmaking van kwetsbaarheden
Publiceer geen wachtwoorden, toegangstokens, privésleutels, persoonsgegevens of gedetailleerde instructies waarmee anderen een kwetsbaarheid zouden kunnen misbruiken.

Voordat IAH het publiek uitnodigt om kwetsbaarheden te melden of systemen gebruikt die gevoelige informatie verwerken, moet een niet-openbaar meldkanaal zijn ingericht en getest. Zolang hier geen meldkanaal staat dat actief wordt bijgehouden, kan IAH geen vertrouwelijke ontvangst, ontvangstbevestiging, onderzoek of reactietermijn toezeggen.

Openbare discussies, issues en bestanden in de repository zijn geen besloten meldkanalen. Plaats daar geen details over kwetsbaarheden of gevoelige informatie.

Verzin geen contactadres en ga er ook niet zomaar van uit dat een bepaald adres juist is. Voeg hier een geschikt adres of meldkanaal toe zodra het is ingesteld en leg uit wie toegang heeft tot de meldingen en hoe ze worden behandeld.

## Wat je in een melding kunt opnemen
Zodra er een veilige manier is om meldingen te doen, kan een nuttige melding het volgende bevatten:
- Een korte beschrijving van het probleem en de mogelijke gevolgen.
- De betrokken repository, component of versie.
- Stappen om het probleem te reproduceren zonder toegang te krijgen tot gegevens van anderen en zonder die te wijzigen of bloot te leggen.
- Eventuele bekende beperkingen of factoren die het risico verminderen.

Voer zonder toestemming geen tests uit op systemen of gegevens. Vermijd handelingen die diensten kunnen verstoren, gegevens kunnen vernietigen, de privacy kunnen schenden of mensen in gevaar kunnen brengen.

## Uitgangspunten voor de reactie op problemen en het herstel
Voor zover de capaciteit dat toelaat, zou IAH gemelde problemen moeten beoordelen op ernst en mogelijke schade, de toegang tot meldingen moeten beperken, onnodige verzameling van gegevens over de melder moeten vermijden, beslissingen moeten vastleggen en informatie over herstelmaatregelen of andere uitkomsten moeten delen wanneer dat veilig kan.

Als een ernstige kwetsbaarheid een onaanvaardbaar risico oplevert dat niet afdoende kan worden beperkt, moet IAH de betrokken functie onderbreken, beperken of offline halen. Openbaarmaking zou met het oog op de veiligheid moeten worden afgestemd en zou mensen niet aan extra schade mogen blootstellen.

## Huidige beperkingen
IAH staat nog aan het begin van zijn ontwikkeling. Het werk richt zich nu op documentatie en onderzoek. Het initiatief heeft momenteel geen speciaal beveiligingsteam, geen actief bijgehouden meldkanaal voor kwetsbaarheden, geen dienst voor incidentrespons en geen gegarandeerde reactietermijnen. Werk waarvoor waarborgen of regelingen voor incidentrespons nodig zijn die IAH niet kan bieden, mag niet beginnen of worden voortgezet. Systemen die gevoelige informatie verwerken, functies vervullen die essentieel zijn voor de beveiliging of de veiligheid, of anderszins hoge risico’s meebrengen, mogen pas worden ingezet als er passende regelingen zijn voor beveiliging en de afhandeling van incidenten.

Zie het [Bestuurskader](GOVERNANCE.nl.md) voor de bredere vereisten voor bescherming tegen misbruik en schade en voor risicobeheersing, en het [overzicht](README.nl.md) voor de huidige regelingen voor deelname.
