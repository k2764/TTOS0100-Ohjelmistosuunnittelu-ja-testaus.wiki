### Testitapaus ID  : TCID1

  * Testitapauksen suunnittelija: Timo Aaltonen
  * Testitapauksen hyväksyjä: Rainer Bugson
  * Luontipvm : 25.03.2017

### Päivityshistoria

* versio 0.1 - 26.03.2017 - Timo- testitapaus luotu

### Testitapauksen kuvaus

Testataan opinnäytetyön siirtämistä palveluun.

### Lähde testille

[ominaisuus 1](https://github.com/k2764/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/wiki/Ominaisuus-1)

### Alkutilanne (Pre-state): 

* Tulee olla kirjautuneena sisään palveluun.
* Tulee olla dokumentti joka lähettää.
* Tulee olla internetyhteys
* Tulee olla nettiselain

### Testiaskeleet (Test Steps)


Askel ja odotettu tulos

 1. Käyttäjä navigoi järjestelmän kirjautumissivulle selaimella
 2. Käyttäjä kirjautuu sisään käyttäjätunnuksella ja salasanalla
 3. Käyttäjä siirtyy valikosta dokumentin lähettämiseen
 4. Käyttäjä painaa lähetä dokumentti painiketta
 5. Käyttäjä valitsee dokumentin jonka lähettää järjestelmään
 6. Järjestelmä näyttää tiedostonsiirron etenemisen ja kerttoo onnistuneesta lähetyksestä
 7. Lähetetty dokumentti näkyy järjestelmässä
 
 
### Huomioitava testin aikana

* Tiedoston on oltava dokumentti. 
* Tiedoston koko ei saa olla liian iso
* 

### Testin lopputilanne (End-State)

* Dokumentti on onnistuneesti lähetetty järjestelmään

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Dokumentin lähetys onnistuu 
* FAIL: Dokumentin lähetys järjestelmään ei onnistu 
