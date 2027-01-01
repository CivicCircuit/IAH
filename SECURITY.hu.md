# Informatikai biztonsági szabályzat

> **A fordítás állapota — TERVEZET**  
> Ez a fordítás mesterséges intelligencia segítségével készült.  
> Az anyanyelvi beszélők és az érintett szakterületek szakértői még nem végezték el a felülvizsgálatot.  
> [A standard angol nyelvű dokumentum az irányadó.](SECURITY.md)  
> A fordítást nem hagyták jóvá a humanitárius munkában való gyakorlati használatra.

[Kezdőlap](README.hu.md) · [Egyszerű angol nyelvű változat](SECURITY.simple.md)

**Verzió:** 0.1  
**Állapot:** Első tervezet, a bejelentési eljárásokat még nem alakították ki

## Hatály
Ez a szabályzat az IAH kódját, kódtárait, webhelyeit, eszközeit és műszaki prototípusait érintő informatikai biztonsági problémákra vonatkozik. Nem helyettesíti a sürgősségi szolgálatokat, és nem biztosít csatornát a közvetlen életveszély bejelentésére.

## A sérülékenységek felelős közlése
Kérjük, ne tegyél közzé jelszavakat, hozzáférési tokeneket, privát kulcsokat, személyes adatokat vagy olyan részletes utasításokat, amelyek lehetővé tennék mások számára egy sérülékenység kihasználását.

Mielőtt az IAH nyilvánosan sérülékenységek bejelentésére kérné az embereket, vagy érzékeny információkat kezelő rendszereket működtetne, nem nyilvános bejelentési csatornát kell létrehozni és tesztelni. Amíg itt nem szerepel felügyelt csatorna, az IAH nem ígérheti a bejelentések bizalmas fogadását, visszaigazolását, kivizsgálását vagy meghatározott válaszidőt.

A nyilvános beszélgetések, a hibajegyek és a kódtárak fájljai nem szolgálnak privát bejelentési csatornaként. Ne ossz meg ott sérülékenységgel kapcsolatos részleteket vagy érzékeny információkat.

Ne találj ki kapcsolattartási címet, és ne feltételezd, hogy tudod a címet. Ha létrejött a megfelelő cím vagy bejelentési csatorna, tüntesd fel itt, és ismertesd, ki férhet hozzá a bejelentésekhez, és hogyan fogják kezelni azokat.

## Mit érdemes belefoglalni egy bejelentésbe?
Amikor már rendelkezésre áll biztonságos bejelentési csatorna, egy hasznos bejelentés a következőket tartalmazhatja:
- A probléma és lehetséges hatásának tömör leírása.
- Az érintett kódtár, összetevő vagy verzió.
- A probléma előidézésének olyan lépései, amelyek során mások adataihoz nem férnek hozzá, azokat nem módosítják és nem fedik fel.
- Az ismert korlátok vagy a kockázatot mérséklő tényezők.

Engedély nélkül ne végezz teszteket rendszereken vagy adatokon. Kerüld az olyan lépéseket, amelyek megzavarhatják a szolgáltatásokat, adatokat semmisíthetnek meg, sérthetik a magánéletet vagy veszélybe sodorhatnak embereket.

## Az intézkedések és a hibajavítás alapelvei
Amennyiben lehetőségei engedik, az IAH-nak ajánlott a bejelentett problémákat súlyosságuk és a lehetséges ártalom alapján értékelnie, korlátoznia a bejelentésekhez való hozzáférést, kerülnie a bejelentőre vonatkozó információk szükségtelen gyűjtését, dokumentálnia a döntéseket, és ha ez biztonságos, tájékoztatást adnia a hibajavításról vagy más eredményekről.

Ha egy súlyos sérülékenység elfogadhatatlan kockázatot jelent, és nincs mód a kockázat megfelelő mérséklésére, az IAH-nak szüneteltetnie vagy korlátoznia kell az érintett funkció működését, vagy meg kell szüntetnie a funkció hálózati elérhetőségét. A nyilvánosságra hozatalt a biztonság szem előtt tartásával ajánlott összehangolni, és ügyelni kellene arra, hogy az ne tegye ki az embereket további ártalomnak.

## Jelenlegi korlátok
Az IAH még a fejlődésének kezdeti szakaszában jár. Munkája jelenleg a dokumentációra és a kutatásra összpontosul. Jelenleg nincs külön informatikai biztonsági csapat, felügyelt csatorna a sérülékenységek bejelentésére, incidenskezelő szolgálat vagy garantált válaszidő. Az olyan munkát, amelyhez az IAH nem tudja biztosítani a szükséges védelmi intézkedéseket vagy incidenskezelési feltételeket, sem megkezdeni, sem folytatni nem szabad. Amíg nincsenek meg a megfelelő biztonsági és incidenskezelési feltételek, tilos olyan rendszereket üzembe helyezni, amelyek érzékeny információkat kezelnek, a biztonsági fenyegetések elleni védelem vagy az ártalmak megelőzése szempontjából kritikus funkciókat látnak el, vagy más okból nagy kockázattal járnak.

Az érintettek védelmére és a kockázatkezelésre vonatkozó tágabb követelményeket az [Irányítási keretrendszer](GOVERNANCE.hu.md) ismerteti. A részvétel jelenlegi feltételeiről a [kezdőlapon](README.hu.md) tájékozódhatsz.
