# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina](https://github.com/k2764/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/wiki/vaatimusmaarittely#asiakastarina)
* [Sidosryhmät ja profiilikuvaukset](https://github.com/k2764/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/wiki/vaatimusmaarittely#sidosryhm%C3%A4t-stakeholders-ja-profiilikuvaukset-profile-descriptions)
* [Sidosryhmäkuva](https://github.com/k2764/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/wiki/vaatimusmaarittely#sidosryhm%C3%A4kuva-stakeholder-map)
* [Asiakaspolku](https://github.com/k2764/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/wiki/vaatimusmaarittely#asiakaspolku-customer-journey)
* [Yleinen käyttötapaus](https://github.com/k2764/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/wiki/vaatimusmaarittely#yleiset-k%C3%A4ytt%C3%B6tapaukset-general-use-cases)
* [Yleiset toiminnalliset vaatimukset](https://github.com/k2764/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/wiki/vaatimusmaarittely#palveluun-liittyv%C3%A4t-toiminnalliset-vaatimukset-functional-requirements)
* [Yleiset ei-toiminnalliset vaatimukset](https://github.com/k2764/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/wiki/vaatimusmaarittely#suorituskyky-performance)
* [Palvelu MockUp](https://github.com/k2764/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/wiki/vaatimusmaarittely#palvelu-mockup-prototyyppi)
* [Tärkeimmät ominaisuudet](https://github.com/k2764/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/wiki/vaatimusmaarittely#t%C3%A4rkeimm%C3%A4t-tunnistetut-ominaisuudet-features)
* [Lähteet]()

## Johdatus
Dokumentin tarkoituksena on määritellä opinnäytetyön arviointityökalun keskeisimmät vaatimukset.


### Palvelukuvaus
Opinnäytetyön arviointityökalu tarjoaa digitaalisen käytettävän ja nopean tavan opinnäytetyön arviointiin. Palvelun avulla eri sidosryhmät voivat sähköisesti arvioida opiskelijan tekemän opinnäytetyön.

### Vaatimusmäärittelytyön tilaaja
Karo Saharinen.

### Vaatimusmäärittelyn toimittaja
Timo Aaltonen

## Asiakastarina

Insinööriopiskelija Iivari Outolampi aikoo tehdä opinnäytetyön Googlelle jossa hän oli harjottelussa 9kk ja sopii aiheen yrityksen opiskelijavastaavan kanssa. Tämän jälkeen hän päivittää opinnäytetyön aiheen arviointijärjestelmään. Koulutusvastaava tarkistaa aiheen ja hän hyväksyy sen ja hän osoittaa työlle kaksi ohjaajaa. Iivari tekee opinnäytetyötä 12 kuukautta ja sitä arvioidaan versio versiolta valmiinpaan suuntaan. Työn valmistuttua 0.99 versioon hän lisää sen järjestelmään, jonka jälkeen se arvioidaan lopullisemmin. Opinnäytetyön arviointiin kuuluu itsearviointi, vertaisarviointi, tilaajayrityksen arviointi, ohjaaja 1 arvioi ja ohjaaja2 arvioi työn. Kun työ on hyväksytysti arvioitu ja kieliasu on tarkastattu Iivari voi valmistua.

## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)
Opiskelija    
Tekee opinnäytetyön joka järjestelmässä arvioidaan

Opinnäytetyön ohjaaja 1 Opinnäytetyön ohjaaja 2       
Ohjaavat opiskelijaa opinnäytetyön tekemisessä sekä arvioivat työtä    
 
Opinnäytetyön tilaajayritys   
Arvioi työtä yrityksen perspektiivistä ja antaa palautetta    

Pahat hakkerit uhka    
Mahdolliset uhkaajat jotka haluavat murtautua järjestelmään ja varastaa dataa

Vertaisarvioija opiskelija    
Opiskelija-arvioija on toinen opiskeljia joka arvioi opinnäytetyön    

Koulutusvastaava    
Määrää opinnäytetyön ohjaajat ja hyväksyy opinnäytetyön aiheen    

## Sidosryhmäkuva (Stakeholder map)

Sidosryhmät arviointityökalulle

![Sidosryhmäkuva](https://raw.githubusercontent.com/k2764/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/master/sidosryhmakartta.png)

## Asiakaspolku (Customer Journey)



![](https://github.com/k2764/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/aasiakaspolkuopiskelija.png)


## Tuotteen yleisiä vaatimuksia ja rajoituksia (General Requirements and restrictions)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Järjestelmän tulee olla aina käytettävissä vähintään työaikoina | Mikä osa-alue | Kuka vastaa | 
| REQ002 | Järjestelmän tietoturvan tulee olla riittävän hyvä (kirjautuminen ainoastaan JAMK-verkosta ja VPN) | Mikä osa-alue | Kuka vastaa | 
| REQ003 | Järjestelmän tulee olla käytettävyydeltään helppo | Mikä osa-alue | Kuka vastaa | 
| REQ004 | Opinnäytetöitä saavat nähdä vain tahot jotka ovat oikeutettuja siihen | Mikä osa-alue | Kuka vastaa | 
| REQ005 | Arvioinnin tulee olla suoraviivaista käyttöliittymässä | Mikä osa-alue | Kuka vastaa | 
| REQ006 | Palvelun tulee tukea eri tiedostomuotoja (docx, pdf...) | Mikä osa-alue| Kuka vastaa | 





## Yleiset käyttötapaukset (General Use Cases)

[Käyttötapaus1](K%C3%A4ytt%C3%B6tapaus-1)
[Käyttötapaus2](K%C3%A4ytt%C3%B6tapaus-2)

## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)
Palvelun toiminnallisia vaatimuksia.

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| GENREQ001 | Käyttäjän tunnuksilla kirjautuminen | kirjautuminen | JAMK-it | 
| GENREQ002 | Opinnäytetyö pitää pystyä lähettämään järjestelmään | tiedostonsiirto | Kuka vastaa | 
| GENREQ003 | Arvioijien määritteleminen opinnäytetyölle | arviointi | Kuka vastaa | 
| GENREQ004 | Arviointien kirjaaminen järjestelmään | arviointi | Kuka vastaa | 
| GENREQ005 | Viestien lähetys käyttäjien kesken | Mikä osa-alue | Kuka vastaa | 
| GENREQ006 | Palvelu ilmoittaa opinnäytetyön lisäämisestä järjestelmään | Mikä osa-alue | Kuka vastaa | 
| GENREQ007 | Opinnäytetyö pitää pystyä poistamaan järjestelmästä | Mikä osa-alue | Kuka vastaa | 
| GENREQ008 | Ohjaajia pitää pystyä myös vaihtamaan | Mikä osa-alue | Kuka vastaa |
| GENREQ009 | Ilmoitus arvioinnin loppuunsaattamisesta | Mikä osa-alue | Kuka vastaa |  
| GENREQ010 | Palvelusta tulee voida tulostaa helposti dokumentteja | Luotettavuus | Kuka vastaa | 




## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)


### Suorituskyky? (Performance)

Palvelun tulee toimia käytettävällä nopeudella vaikka samanaikaisia käyttäjiä olisi paljon.

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Palveluun tulee voida kirjautua nopeasti n. 5 sek. | Suorituskyky | Kuka vastaa | 
| REQ002 | Palvelun tulee toimia tarpeeksi nopeasti usealla yhtäaikaisella käyttäjällä | Suorituskyky | Kuka vastaa | 
| REQ003 | Tiedostojen siirron tulee toimia tarpeeksi nopeasti | Suorituskyky | Kuka vastaa | 




### Luotettavuus?

Arviointityökalun tulee olla luotettava ja käytettävä.

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Kirjautujan varmistaminen käyttäjätunnuksilla | Luotettavuus | Kuka vastaa | 
| REQ002 | Palvelun toiminta tulee varmistaa ainakin Firefox, Chrome, Edge ja Safari selaimilla | Luotettavuus | Kuka vastaa | 
| REQ003 | Palvelun tulee säilyttää varmuuskopiot datasta | Luotettavuus | Kuka vastaa | 
| REQ004 | Palvelu voidaan kahdentaa jotta se on käytettävissä verkon virhetilanteissa | Luotettavuus | Kuka vastaa | 



### Tietoturva?
Palvelun tulee olla hyvin tietoturvallinen koska se saattaa sisältää yritysten liiketoimintakriittistä materiaalia sekä henkilötietoja.

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Salatut viestit e-maileissa| Tietoturva | Kuka vastaa | 
| REQ002 | Ainoastaan oikeutetut henkilöt saavat muokata ja nähdä arviointeja, sekä töitä| Tietoturva | Kuka vastaa | 
| REQ003 | Tulee toimia HTTPS-yteydellä | Tietoturva | Kuka vastaa | 
| REQ004 | Väliaikaiset tunnukset vertais- ja tilaaja-arvoijille | Tietoturva | Kuka vastaa |    
| REQ005 | Palvelun tietoturvapäivitykset ajan tasalla | Suorituskyky | Kuka vastaa | 
| REQ006 | Session aikakatkaisu järkevässä ajassa (15 min.) | Tietoturva | Kuka vastaa | 

### Käytettävyys
Palvelussa käytettävyys on tärkeää.

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Palvelu tulee toimia eri kielillä (Englanti ja Suomi) | Käytettävyys | Kuka vastaa | 
| REQ002 | Palvelussa tulee ottaa huomioon helppokäyttöisyys | Käytettävyys | Kuka vastaa | 
| REQ003 | Käyttöliittymän tulee tukea värisokeita käyttäjiä | Käytettävyys | Kuka vastaa | 
| REQ004 | Palvelun käyttöliittymän tulee olla selkeä ja yksiselitteinen | Käytettävyys | Kuka vastaa | 
| REQ005 | Palvelussa tulee olla selkeät ohjeet käyttäjille | Käytettävyys | Kuka vastaa | 
| REQ006 | Palvelu tukee yleisimpiä mobiililaitteita | Luotettavuus | Kuka vastaa | 



## Palvelu MockUp-prototyyppi

![Mockup](https://raw.githubusercontent.com/k2764/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/master/mockupall.JPG)
Prototyyppinäkymiä Fluidui:ssa
https://www.fluidui.com/editor/live/livePreview/cF9ob1d3N0tIVDRrejNJSlRUQUlDSEc4UWg1VkUzQTVzdg==


## Tärkeimmät tunnistetut ominaisuudet (Features)


| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| [Ominaisuus 1](https://github.com/k2764/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/wiki/Ominaisuus-1) | | |
| [Ominaisuus 2](https://github.com/k2764/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/wiki/Ominaisuus-2) | | |
| [Ominaisuus 3](https://github.com/k2764/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/wiki/Ominaisuus-3) | | |




### Dokumentit, standardit ja lähteet



*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
| - | -  | - | 
| - | -  | - | 
| - | -  | - | 


