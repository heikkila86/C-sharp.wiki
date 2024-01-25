# C#
C# on C-kielten perheeseen kuuluva käännettävä ohjelmointikieli. Se on rakennettu alunperin Microsoftin ekosysteemiä ajatellen. Alkuperäisenä ajatuksena on ollut luoda perus C-kieltä joustavampi, mutta C++-kieltä yksinkertaisempi ohjelmointikieli kaupallishallinnollisten sovellusten rakentamiseen. Nykyisin kielellä voi tehdä myös pelejä. 

Kielellä voi luoda konsolisovelluksia (console application) ja graafisen käyttöliittymän omaavia ohjelmia. Windows-ekosysteemissä käytetään kahta eri työvälinettä (Windows Forms) perinteisiin toimistosovelluksiin Windows-alustalle ja Windows Presentation Foundation (WPF).

C# on oliokieli (Object Oriented Programming, OOP). Siinä kaikki ohjelmointi tehdään luokkien (class) avulla. Ne ovat myöhemmin muodostettavien olioiden malleja. Olioilla on ominaisuuksia (property) ja metodeja (method). Esim. voimme määritellä luokan ihmiselle  ja määritellä, että hänellä on ominaisuuksia, kuten:

* Ikä
* Pituus
* Paino
* Silmien väri

Terminologisesti luokassa ominaisuuksia kutsutaan kentiksi (field) ja vasta luokasta johdetussa (instantiated) oliossa niitä kutsutaan ominaisuuksiksi. Luokkaan voidaan määritellä funktioita, joita olio-ohjelmoinnissa kutsutaan metodeiksi (method). Metodien avulla olio tekee jotain: suorittaa laskutoimituksen, tallentaa tietoja tiedostoon tms.

Kun luokkaan tai ylipäänsä C#-ohjelmaan määritellään ominaisuuksia ne ovat muuttujia (variable). Käännettävissä ohjelmointikielissä muuttujien tietotyyppi on määriteltävä (type defination) ennen kuin muuttujalle annetaan arvo. Useimmissa tulkkikielissä tyyppi määräytyy silloin, kun muuttujalle annetaan arvo.

| Englanti | Suomi | Käyttötarkoitus
|---|---|---|
int | kokonaisluku | Numerot ilman desimaaliosaa esim. 5
char | kirjain | Yksittäinen merkki, esim. "k" 