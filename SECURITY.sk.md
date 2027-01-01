# Pravidlá zabezpečenia

> **NÁVRH PREKLADU**  
> Tento preklad bol pripravený s pomocou umelej inteligencie.  
> Na posúdenie rodenými hovoriacimi a odborníkmi v príslušných oblastiach sa ešte čaká.  
> [Rozhodujúci je dokument v štandardnom anglickom znení.](SECURITY.md)  
> Tento preklad nie je schválený na používanie pri vykonávaní humanitárnej činnosti.

[Úvod](README.sk.md) · [Jednoduchá angličtina](SECURITY.simple.md)

**Verzia:** 0.1  
**Stav:** Prvý návrh, postupy na podávanie oznámení zatiaľ neboli zavedené

## Rozsah pôsobnosti
Tieto pravidlá sa týkajú problémov so zabezpečením kódu, repozitárov, webových stránok, nástrojov a technických prototypov IAH. Nenahrádzajú tiesňové služby ani neposkytujú kanál na oznamovanie naliehavých ohrození života.

## Zodpovedné oznamovanie zraniteľností
Nezverejňujte, prosím, heslá, prístupové tokeny, súkromné kľúče, osobné údaje ani podrobné návody, ktoré by iným umožnili zneužiť zraniteľnosť.

Skôr než IAH vyzve verejnosť na oznamovanie zraniteľností alebo začne prevádzkovať systémy, ktoré spracúvajú citlivé informácie, musí sa zaviesť a otestovať neverejný spôsob podávania oznámení. Kým tu nebude uvedený spôsob podávania oznámení, pri ktorom niekto sleduje prichádzajúce oznámenia, IAH nemôže sľúbiť dôverné prijatie oznámenia, potvrdenie jeho prijatia, prešetrenie ani lehotu na odpoveď.

Verejné diskusie, hlásenia problémov ani súbory v repozitári neslúžia na neverejné podávanie oznámení. Neuverejňujte tam podrobnosti o zraniteľnostiach ani citlivé informácie.

Kontaktnú adresu si nevymýšľajte ani ju neodhadujte. Keď bude zriadená vhodná adresa alebo kanál na podávanie oznámení, uveďte ich tu a vysvetlite, kto bude mať k oznámeniam prístup a ako sa budú vybavovať.

## Čo uviesť v oznámení
Keď bude k dispozícii bezpečný spôsob podávania oznámení, v oznámení môže byť užitočné uviesť:
- Stručný opis problému a jeho možného vplyvu.
- Dotknutý repozitár, komponent alebo verziu.
- Postup na zopakovanie problému bez prístupu k údajom iných ľudí, ich zmeny či odhalenia.
- Všetky známe obmedzenia alebo okolnosti zmierňujúce riziko.

Bez oprávnenia nevykonávajte testy na systémoch ani údajoch. Vyhnite sa činnostiam, ktoré by mohli narušiť poskytovanie služieb, zničiť údaje, zasiahnuť do súkromia alebo ohroziť ľudí.

## Zásady reakcie a nápravy
Ak to možnosti IAH dovoľujú, mala by posudzovať oznámené problémy podľa závažnosti a možnej ujmy, obmedziť prístup k oznámeniam, vyhnúť sa zbytočnému zhromažďovaniu informácií o oznamovateľoch, dokumentovať rozhodnutia a informovať o náprave či iných výsledkoch, keď je to bezpečné.

Ak závažná zraniteľnosť vytvára neprijateľné riziko a nie je k dispozícii primeraný spôsob jeho zmiernenia, IAH musí príslušnú funkciu pozastaviť, obmedziť alebo odstaviť. Zverejnenie informácií by sa malo koordinovať s ohľadom na bezpečnosť a nemalo by ľudí vystaviť ďalšej ujme.

## Súčasné obmedzenia
IAH je v počiatočnom štádiu vývoja. Jej súčasná práca sa zameriava na dokumentáciu a výskum. Zatiaľ nemá osobitný tím pre zabezpečenie, monitorovaný kanál na oznamovanie zraniteľností, službu na riešenie incidentov ani zaručené lehoty na odpoveď. S prácou, ktorá si vyžaduje ochranné opatrenia alebo postupy na riešenie incidentov, ktoré IAH nedokáže zabezpečiť, sa nesmie začať ani v nej pokračovať. Systémy, ktoré spracúvajú citlivé informácie, plnia funkcie kľúčové pre zabezpečenie alebo pre bezpečnosť či inak predstavujú vysoké riziko, sa nesmú nasadiť, kým nebudú zavedené primerané opatrenia na zabezpečenie a riešenie incidentov.

Širšie požiadavky na ochranu pred ujmou a riadenie rizík nájdete v [Rámci správy a riadenia](GOVERNANCE.sk.md) a aktuálne možnosti zapojenia v [úvode](README.sk.md).
