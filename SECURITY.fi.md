# Tietoturvaperiaatteet

> **KÄÄNNÖSLUONNOS**  
> Tämä käännös on laadittu tekoälyn avulla.  
> Suomea äidinkielenään puhuvien ja asianomaisten alojen asiantuntijoiden arviot puuttuvat vielä.  
> [Tulkinnassa ratkaisee englannin yleiskielellä laadittu asiakirja.](SECURITY.md)  
> Tätä käännöstä ei ole hyväksytty käytettäväksi käytännön humanitaarisessa työssä.

[Etusivu](README.fi.md) · [Helpolla englannilla](SECURITY.simple.md)

**Versio:** 0.1  
**Tilanne:** Ensimmäinen luonnos, ilmoitusjärjestelyjä ei vielä ole

## Soveltamisala
Nämä periaatteet koskevat IAH:n koodiin, versionhallinnan arkistoihin, verkkosivustoihin, työkaluihin ja teknisiin prototyyppeihin vaikuttavia tietoturvaongelmia. Ne eivät korvaa hätäpalveluja eivätkä tarjoa kanavaa välitöntä hengenvaaraa aiheuttavista uhista ilmoittamiseen.

## Haavoittuvuuksista ilmoittaminen vastuullisesti
Älä julkaise salasanoja, pääsytunnisteita, yksityisiä avaimia, henkilötietoja tai yksityiskohtaisia ohjeita, joiden avulla muut voisivat hyödyntää haavoittuvuutta.

Yksityinen ilmoituskanava on perustettava ja testattava ennen kuin IAH pyytää yleisöä ilmoittamaan haavoittuvuuksista tai käyttää arkaluonteisia tietoja käsitteleviä järjestelmiä. Ennen kuin täällä on mainittu valvottu kanava, IAH ei voi luvata ilmoitusten luottamuksellista vastaanottoa, vastaanottokuittausta, asian tutkimista eikä tiettyä vastausaikaa.

Julkiset keskustelut, Issues-merkinnät ja versionhallinnan arkistojen tiedostot eivät ole yksityisiä ilmoituskanavia. Älä julkaise niissä haavoittuvuuksien yksityiskohtia tai arkaluonteisia tietoja.

Älä keksi yhteysosoitetta äläkä tee oletuksia siitä. Kun asianmukainen osoite tai ilmoituskanava on perustettu, lisää se tähän ja kerro, ketkä pääsevät lukemaan ilmoituksia ja miten ne käsitellään.

## Mitä ilmoitukseen voi sisällyttää
Kun käytettävissä on turvallinen ilmoituskanava, hyödyllinen ilmoitus voi sisältää seuraavat tiedot.
- Lyhyt kuvaus ongelmasta ja sen mahdollisista vaikutuksista.
- Versionhallinnan arkisto, komponentti tai versio, jota ongelma koskee.
- Ohjeet ongelman toistamiseen siten, ettei muiden ihmisten tietoja avata, muuteta tai paljasteta.
- Tiedossa olevat rajoitukset tai vaikutuksia lieventävät tekijät.

Älä testaa järjestelmiä tai tietoja ilman lupaa. Vältä toimia, jotka voisivat häiritä palveluja, tuhota tietoja, loukata yksityisyyttä tai vaarantaa ihmisiä.

## Toimenpiteiden ja korjausten periaatteet
Voimavarojensa salliessa IAH:n pitäisi arvioida ilmoitetut ongelmat vakavuuden ja mahdollisen vahingon perusteella, rajoittaa pääsyä ilmoituksiin, välttää ilmoittajan tietojen tarpeetonta keräämistä, kirjata päätökset ja kertoa korjauksista tai muista tuloksista, kun se on turvallista.

Jos vakava haavoittuvuus aiheuttaa riskin, jota ei voida hyväksyä, eikä riskiä voida riittävästi pienentää, IAH:n on keskeytettävä kyseisen toiminnon käyttö, rajoitettava sitä tai poistettava toiminto verkosta. Tietojen julkistaminen pitäisi koordinoida turvallisuus huomioon ottaen, eikä sen pitäisi altistaa ihmisiä lisävahingoille.

## Nykyiset rajoitukset
IAH on kehityksensä alkuvaiheessa. Sen työ keskittyy tällä hetkellä dokumentointiin ja tutkimukseen. Sillä ei toistaiseksi ole omaa tietoturvaryhmää, valvottua haavoittuvuuksien ilmoituskanavaa, palvelua tietoturvapoikkeamien käsittelyyn eikä taattuja vastausaikoja. Työtä ei saa aloittaa eikä jatkaa, jos se edellyttää suojatoimia tai poikkeamien käsittelyjärjestelyjä, joita IAH ei pysty tarjoamaan. Järjestelmiä, jotka käsittelevät arkaluonteisia tietoja, suorittavat tietoturvan tai turvallisuuden kannalta kriittisiä toimintoja tai joihin muuten liittyy suuria riskejä, ei saa ottaa käyttöön ennen kuin asianmukaiset tietoturva- ja poikkeamien käsittelyjärjestelyt ovat käytössä.

Laajemmat suojelua ja riskienhallintaa koskevat vaatimukset on kuvattu [hallinnon periaatteissa](GOVERNANCE.fi.md) ja nykyiset osallistumisjärjestelyt [etusivulla](README.fi.md).
