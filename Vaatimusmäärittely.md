https://atlas.mindmup.com/2017/01/75db4820d19b11e6bf616fb3dfe733e7/_vaatimusm_rittely_/index.html
jaa-a


# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina]()
* [Sidosryhmät ja profiilikuvaukset]()
* [Sidosryhmäkuva]()
* [Asiakaspolku]()
* [Yleinen käyttötapaus]()
* [Yleiset toiminnalliset vaatimukset]()
* [Yleiset ei-toiminnalliset vaatimukset]()
* [Palvelu MockUp]()
* [Tärkeimmät ominaisuudet]()
* [Julkaisun suunnitelma]()
* [Palvelun/ohjelmiston arkkitehtuuri]()
* [Testaus ja laadunvarmistus]()
* [Lähteet]()

## Johdatus
Tarkoituksena on suunnitella tilaajalle ohjelmisto, joka helpottaa opiskelijan päättötyön arviointia. Tilaajalla on tällä hetkellä jo ainakin jollain tasolla toimiva sivu, ja sen pohjalta olisi tarkoitus lähteä suunnittelemaan sitä paremmaksi.


### Palvelukuvaus

Palvelu on helppokäyttöinen ja turvallinen opintotyön arviointi-ohjelma. Ohjelman käyttöön osallistuu jokainen opintotyön arviointiin oleva osapuoli omalla vuorollaan. Olettaen, että ohjelmaa voidaan käyttää nettiselaimen kautta, oppilas ensin tunnistautuu sivulla, sitten lähettää opintotyönsä ohjelmaan, ja lopulta antaa arvioijilleen tarvittavan linkin arviointisivulle. Myös arvioijien täytyy tunnistautua. Koko arviointiprosessi menee siis seuraavanlaisesti:
1) Opiskelija palauttaa sivulle päättötyöehdotuksensa.
2) Päättötyöehdotus ohjataan KV-vastaavalle.
3) KV-vastaava joko hyväksyy tai hylkää ehdotuksen
4) KV-vastaava ohjaa ehdotuksen 1. päättötyöohjaajalle
5) Opiskelija sekä 1. päättötyöohjaaja saavat ilmoituksen asiasta sähköposteihinsa ja 1. ohjaaja auttaa opiskelijaa tekemään uusia, parempia versioita päättötyöstään
6) 1. ohjaaja ohjaa päättötyön viimeisimmän version 2. ohjaajalle
7) Opiskelija sekä 2. päättötyöohjaaja saavat ilmoituksen sähköposteihinsa ja 2. ohjaaja auttaa opiskelijaa viimeistelemään lopputyönsä
8) Opiskelija voi lopulta palauttaa päättötyönsä lopullisen version
9) Arviointikone lähettää linkin sisältävän sähköpostin jokaiselle arvioijalle
10) Kaikki vastaukset saatuaan arviointikone laittaa tulokset eteenpäin

## Asiakastarina

Opiskelija lähettää lopputyöehdotuksensa KV-vastaavalle ja odottaa sähköpostia. Saadessaan sähköpostia, opiskelija tekee työtä 1. -ja 2. ohjaajien kanssa ennen kuin hän palauttaa lopullisen versionsa lopputyöstään sivulle. Opiskelijan täytyy vain odottaa arvioinnin valmistumista, jonka jälkeen hän saa sähköpostiinsa tulokset.

## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)

Opiskelija
Vertaisarvioija
KV-vastaava
Ohjaaja 1
Ohjaaja 2
Ulkopuolinen
Tilaaja

Olli Opiskelija
![](https://images.cdn.yle.fi/image/upload/fl_keep_iptc,f_auto,fl_progressive/q_80/w_1080,h_1080,c_crop,x_420,y_0/w_300/v1456234454/17-4798856cc5fb550ea7.jpg)
- Olli on 21-vuotias, nokkela tieto -ja viestintätekniikan opiskelija. Hän saa työnsä valmiiksi määräajassa eikä uusien asioiden opettelu ole hänelle hankalaa. Arviointiprosessi ei tuota hänelle minkäänlaisia hankaluuksia.

Urpo Uninen
![](https://img.clipartfest.com/020d061728be73a1d3034189e130ae4b_sleeping-student-clip-art-sleepy-student-clipart_250-197.jpeg)
- Urpo on 23-vuotias, univaikeuksista kärsivä AMK-opiskelija. Hän saa lopputyönsä nipin napin valmiiksi ajallaan, mutta on melko laiska, eikä kovin usein jaksa vilkaista sähköpostiaan. Arviointiprosessi saattaa tuottaa Urpolle pieni hankaluuksia, mutta nekään eivät ole ylitsepääsemättömiä.

Taavi Tollo
![](https://i.imgur.com/hXgJ6Pc.png)
- Taavi on 24-vuotias, välinpitämätön ja laiska opiskelija. Hän ei saa lopputyötään valmiiksi ajallaan, eikä osaa tai halua opetella uuden, vaikean arviointijärjestelmän käyttöä. Hän ei seuraa sähköpostiaan eikä häntä saa kiinni puhelimitse. Arviointiprosessi tulee takuuvarmasti tuottamaan Taaville ongelmia.

Otto Ohjaaja
- Otto on 35-vuotias ohjelmoinnin opettaja joka pyrkii parhaansa mukaan auttamaan opiskelijaa päättötyönsä viimeistelyssä. Toisaalta, hän on myös melko kiireinen oppilaitten myöhäisten tehtäväpalautusten vuoksi, joten häntä ei välttämättä saa aina heti kiinni. Otolle arviointiprosessi ei luultavasti tuota hankaluuksia.

Kalle Koulutusvastaava
- Kalle on 50-vuotias, kovasti töitä painava AMK-opettaja joka huitaisee hommat valmiiksi päivän aikana. Kallen tehtävä arviointiprosessissa ei ole sen kummoisempi, joten hän voi huoletta laittaa opiskelijan esittämän lopputyöehdotuksen/katastrofin eteenpäin ohjaajien murheenaiheiksi. Kalle on aina linjoilla, ja vastaa puheluihin sekä sähköpostiin miltei välittömästi.

Ulkopuolinen
![](http://www.koreaittimes.com/images/imagecache/large/hacker.jpg)
Ulkopuolinen voi olla kuka tahansa. Hän voi olla joku tuntematon, koko arviointiprosessiin kuulumaton henkilö, tai vaikkapa epätoivoinen opiskelija joka yrittää vaikuttaa arvioinnin tuloksiin väkisin.
Ulkopuolinen voi myös pyrkiä rikkomaan arviointitsydeemin huvin vuoksi tai henkilötietojen urkkimiseksi.

## Sidosryhmäkuva (Stakeholder map)


![](https://i.imgur.com/4G1MkjG.jpg)

## Asiakaspolku (Customer Journey)


![](https://i.imgur.com/GJbXNA6.jpg)

## Yksilöpolut

Koulutusvastaava
![](https://i.imgur.com/4CQ5qok.jpg)
Tilaaja
![](https://i.imgur.com/yOjXeQN.jpg)
Ohjaaja 1
![](https://i.imgur.com/qHfW5MY.jpg)
Ohjaaja 2
![](https://i.imgur.com/xYCwXEV.jpg)
Vertaisarvioija
![](https://i.imgur.com/bDIZ3Cb.jpg)


## Tuotteen yleisiä vaatimuksia ja rajoituksia (General Requirements and restrictions)

Nemo enim ipsam voluptatem quia voluptas sit aspernatur aut odit aut fugit, 
sed quia consequuntur magni dolores eos qui ratione voluptatem sequi nesciunt. Neque porro quisquam est, 
qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora 
incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, 


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| GENREQ001 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| GENREQ002 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| GENREQ003 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| GENREQ004 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| GENREQ005 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 



## Yleiset käyttötapaukset (General Use Cases)


![](https://i.imgur.com/3VfqzrI.jpg)
![](https://i.imgur.com/WxDNFFK.jpg)


## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)

-TV001 Arviointijärjestelmän tulee luoda profiili jokaiselle käyttäjälle (riippuen siitä, onko opiskelija vai arvioija)
-TV002 Järjestelmän tulee pystyä automaattisesti luomaan linkkejä sisältäviä sähköposteja
-TV003 Järjestelmän tulee pystyä pysymään oikeassa järjestyksessä
-TV004 Opiskelijan syöttämien tietojen tulee näkyä kaikille arviointiprosessiin kuuluville
-TV005 Opiskelijan tulee syöttää myös vertaisarvioijana toimivan ystävänsä tiedot ennen ehdotuksen lähettämistä
-TV006 Poikkeustapauksissa, joissa arvioija ei kykene arvioimaan työtä, tulee palveluun pystyä määrittämään uusi arvioija

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| REQ002 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| REQ003 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| REQ004 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| REQ005 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)

ETV001 Sähköpostiosoitteet yms. henkilötiedot tulee salata jollain tavalla ulkopuolisilta
ETV002 Selainyhteensopivuus
ETV003 Järjestelmän tulee ilmoittaa muokatuista tiedoista, esimerkiksi jonkun arvioijan muutoksesta
ETV004 Salainen yhteys

### Suorituskyky? (Performance)


### Luotettavuus?



### Tietoturva?


### Käytettävyys



## Palvelu MockUp-prototyyppi


qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora 
incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, 
quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur?

![](https://openclipart.org/image/800px/svg_to_png/236916/1452485143.png&disposition=attachment)


## Tärkeimmät tunnistetut ominaisuudet (Features)

qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora 
incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, 
quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur?

| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 5](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 6](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 7](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |



## Julkaisun suunnitelma

| Aika + Ominaisuuus | Kuvaus | Vastuu | Prioriteetti |
|:-:|:-:|:-:|:-:|
| 1.1.201x [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 1.4.201x [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 15.4.201x [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 5.5.201x [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |


# Palvelun/ohjelmiston arkkitehtuuri 

### Yleinen sijoittelunäkymä (Deployment diagram )

![](https://openclipart.org/image/800px/svg_to_png/17266/berteh-flow-diagram-symbols.png&disposition=attachment)


# Arkkitehtuuriin/teknologiaan liityvät vaatimukset

### Ylläpito (Maintenance)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Yllläpito | Kuka vastaa | 
| REQ00x | Vaatimus? | Tekninen | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 

### Yleinen tietokantakuvaus (Database ER-diagram)

ER-kaavio

![](https://openclipart.org/image/800px/svg_to_png/17266/berteh-flow-diagram-symbols.png&disposition=attachment)


# Testauksen vaatimukset (Testing requirements)

### Testattavuus

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 



# Tunnistetut riskit ja testikohteet

  * Riski -> Testaustarve
  * Vaatimus -> Testaustarve



### Dokumentit, standardit ja lähteet

qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora 
incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, 
quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur?

### Prototyyppi

https://www.fluidui.com/editor/live/livePreview/cF9zT2xQS3dtb3BpSzJPQ0xVSExtMlgwRTZUT2FwSFFPbA==

*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
| - | -  | - | 
| - | -  | - | 
| - | -  | - | 


