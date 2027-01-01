# Pravidla zabezpečení

> **NÁVRH PŘEKLADU**  
> Tento překlad byl připraven s pomocí umělé inteligence.  
> Posouzení rodilými mluvčími a odborníky z příslušných oborů dosud neproběhlo.  
> [Rozhodující je standardní anglické znění dokumentu.](SECURITY.md)  
> Tento překlad není schválen pro použití v humanitární praxi.

[Úvod](README.cs.md) · [Jednoduchá angličtina](SECURITY.simple.md)

**Verze:** 0.1  
**Stav:** První návrh, postupy pro podávání hlášení zatím nebyly zavedeny

## Působnost
Tato pravidla se týkají problémů se zabezpečením kódu, repozitářů, webových stránek, nástrojů a technických prototypů IAH. Nenahrazují tísňové služby ani neposkytují možnost hlásit bezprostřední ohrožení života.

## Odpovědné zveřejňování informací o zranitelnostech
Nezveřejňujte prosím hesla, přístupové tokeny, soukromé klíče, osobní údaje ani podrobné návody, které by jiným umožnily zneužít zranitelnost.

Než IAH vyzve veřejnost k hlášení zranitelností nebo začne provozovat systémy pracující s citlivými informacemi, musí být zaveden a otestován způsob neveřejného podávání hlášení. Dokud zde nebude uveden kanál, který někdo průběžně sleduje, nemůže IAH slíbit důvěrné přijetí hlášení, potvrzení o přijetí, prošetření ani lhůtu pro odpověď.

Veřejné diskuse, položky v systému pro evidenci problémů ani soubory v repozitáři neslouží k neveřejnému hlášení. Nevkládejte do nich podrobnosti o zranitelnostech ani citlivé informace.

Kontaktní adresu si nevymýšlejte ani ji neodhadujte. Jakmile bude zřízena vhodná adresa nebo kanál pro hlášení, uveďte je zde a vysvětlete, kdo bude mít k hlášením přístup a jak se s nimi bude nakládat.

## Co uvést v hlášení
Až bude k dispozici bezpečný způsob hlášení, může být užitečné uvést:
- Stručný popis problému a jeho možného dopadu.
- Dotčený repozitář, součást nebo verzi.
- Postup, jak problém zopakovat bez přístupu k údajům jiných lidí, jejich změny nebo odhalení.
- Veškerá známá omezení nebo okolnosti, které zmírňují riziko.

Bez oprávnění neprovádějte testy na systémech ani datech. Vyhněte se krokům, které by mohly narušit služby, zničit data, zasáhnout do soukromí nebo ohrozit lidi.

## Zásady reakce a nápravy
Pokud to její možnosti dovolí, měla by IAH posuzovat nahlášené problémy podle závažnosti a možné újmy, omezovat přístup k hlášením, neshromažďovat zbytečné údaje o oznamovatelích, zaznamenávat rozhodnutí a informovat o nápravě či jiných výsledcích, když je to bezpečné.

Pokud závažná zranitelnost představuje nepřijatelné riziko a není k dispozici dostatečný způsob jeho zmírnění, musí IAH dotčenou funkci pozastavit, omezit nebo odpojit od sítě. Zveřejnění informací by se mělo koordinovat s ohledem na bezpečí lidí a nemělo by je vystavit další újmě.

## Současná omezení
IAH je v rané fázi vývoje. Její současná práce se zaměřuje na dokumentaci a výzkum. V současnosti nemá vyčleněný tým pro zabezpečení, průběžně sledovaný kanál pro hlášení zranitelností ani službu pro řešení incidentů a nezaručuje lhůty pro odpověď. Pokud práce vyžaduje ochranná opatření nebo postupy pro reakci na incidenty, které IAH nemůže zajistit, nesmí taková práce začít ani pokračovat. Systémy, které zpracovávají citlivé informace, plní funkce zásadní pro zabezpečení nebo pro bezpečí či jinak představují vysoká rizika, se nesmějí nasadit, dokud nebudou zavedena odpovídající opatření pro zabezpečení a řešení incidentů.

Širší požadavky na ochranu před újmou a řízení rizik najdete v [Rámci správy a řízení](GOVERNANCE.cs.md) a současné podmínky zapojení v [úvodním dokumentu](README.cs.md).
