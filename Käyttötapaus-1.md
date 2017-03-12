#Käyttötapaus 1 opinnäytetyön lataaminen järjestelmään


Yleiskuvaus	Opinnäytetyö ladataan järjestelmään

## Kuva

![](https://raw.githubusercontent.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/master/images/Actor%20ja%20case.png)




###Laatija	Timo Aaltonen.

  * Päiväys / Versio	12.3.2017 V0.01.
  * Prosessi	Opinnäytetyön lataaminen järjestelmään.
  
	
### Käyttäjäroolit	Kuvataan käyttötapauksen käyttäjäroolit	Roolin oikeudet

  * rooli 1	Opiskelija	Poisto, luku ja kirjoitusoikeus, oikeus lukea opettajien arvioinnit
  * rooli 2	Opettaja arvioija 1 ja 2	Luku- ja arvioinnin kirjoitusoikeus
  * rooli 3	Vertaisarvioija		Luku ja arvioinnin kirjoitusoikeus

### Esitiedot/ehdot	

Opiskelijan tarvitsee ensin olla kirjautuneena palveluun. Opiskelija painaa palauta opinnäytetyö nappia ja hänen tulee

### Käyttötapauksen kuvaus

  * 1	Opiskelija kirjautuu järjestelmään.
  * 2	Järjestelmä autentikoi opiskelijan.
  * 3	Opiskelija valitsee lähetä opinnäytetyö linkin.    
  * 4	Opiskelija saa valikon josta voi valita lähetettävän tiedoston.
  * 5	Järjestelmä tarkistaa että lähetetty tiedosto on tullut perille ja kertoo siitä käyttäjälle.

### Poikkeukset
 
  * P1  Tiedoston siirto keskeytyy.

  * P2  Tiedosto on väärää tyyppiä.

  * P3  Tiedosto on liian suuri.
	
### Lopputulos	
 
Opiskelijan lähettämä työ on tallennettu onnistuneesti tietokantaan. Järjestelmä ilmoittaa onnistuneesta siirrosta käyttäjälle.

### Käyttötiheys	

Opiskelija käyttää vähintään kerran opinnäytetyön lähetystoimintoa. Tiheys noin 200/kk

### Muuta




# Lähde

Tämä wiki-dokumentin runko pohjautuu [Julkisenhallinnon suosituksiin](http://www.jhs-suositukset.fi/web/guest/jhs/recommendations/173)


