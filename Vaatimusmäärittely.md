# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina](#asiakastarina)
* [Sidosryhmät ja profiilikuvaukset](#sidosryhmät-stakeholders-ja-profiilikuvaukset-profile-descriptions)
* [Sidosryhmäkuva](#sidosryhmäkuva-stakeholder-map)
* [Asiakaspolku](#asiakaspolku-customer-journey)
* [Touchpoint](#touchpoint)
* [Yleinen käyttötapaus](#yleiset-käyttötapaukset-general-use-cases)
* [Yleiset toiminnalliset vaatimukset](#palveluun-liittyvät-toiminnalliset-vaatimukset-functional-requirements)
* [Yleiset ei-toiminnalliset vaatimukset](#palveluun-liittyvät-ei-toiminnalliset-vaatimukset-non-functional-requirements)
* [Palvelu MockUp](#palvelu-mockup-prototyyppi)
* [Tärkeimmät ominaisuudet](#tärkeimmät-tunnistetut-ominaisuudet-features)
* [Testaus ja laadunvarmistus](#testauksen-vaatimukset-testing-requirements)
* [Lähteet](#dokumentit-standardit-ja-lähteet)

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

### Opiskelija
Olli Opiskelija
![](https://images.cdn.yle.fi/image/upload/fl_keep_iptc,f_auto,fl_progressive/q_80/w_1080,h_1080,c_crop,x_420,y_0/w_300/v1456234454/17-4798856cc5fb550ea7.jpg)
- Olli on 21-vuotias, nokkela tieto -ja viestintätekniikan opiskelija. Hän saa työnsä valmiiksi määräajassa eikä uusien asioiden opettelu ole hänelle hankalaa. Arviointiprosessi ei tuota hänelle minkäänlaisia hankaluuksia.
### Opiskelija
Urpo Uninen
![](https://img.clipartfest.com/020d061728be73a1d3034189e130ae4b_sleeping-student-clip-art-sleepy-student-clipart_250-197.jpeg)
- Urpo on 23-vuotias, univaikeuksista kärsivä AMK-opiskelija. Hän saa lopputyönsä nipin napin valmiiksi ajallaan, mutta on melko laiska, eikä kovin usein jaksa vilkaista sähköpostiaan. Arviointiprosessi saattaa tuottaa Urpolle pieni hankaluuksia, mutta nekään eivät ole ylitsepääsemättömiä.
### Opiskelija
Taavi Tollo
![](https://i.imgur.com/hXgJ6Pc.png)
- Taavi on 24-vuotias, välinpitämätön ja laiska opiskelija. Hän ei saa lopputyötään valmiiksi ajallaan, eikä osaa tai halua opetella uuden, vaikean arviointijärjestelmän käyttöä. Hän ei seuraa sähköpostiaan eikä häntä saa kiinni puhelimitse. Arviointiprosessi tulee takuuvarmasti tuottamaan Taaville ongelmia.
### Ohjaaja
Otto Ohjaaja
- Otto on 35-vuotias ohjelmoinnin opettaja joka pyrkii parhaansa mukaan auttamaan opiskelijaa päättötyönsä viimeistelyssä. Toisaalta, hän on myös melko kiireinen oppilaitten myöhäisten tehtäväpalautusten vuoksi, joten häntä ei välttämättä saa aina heti kiinni. Otolle arviointiprosessi ei luultavasti tuota hankaluuksia.
### Koulutusvastaava
Kalle Koulutusvastaava
- Kalle on 50-vuotias, kovasti töitä painava AMK-opettaja joka huitaisee hommat valmiiksi päivän aikana. Kallen tehtävä arviointiprosessissa ei ole sen kummoisempi, joten hän voi huoletta laittaa opiskelijan esittämän lopputyöehdotuksen/katastrofin eteenpäin ohjaajien murheenaiheiksi. Kalle on aina linjoilla, ja vastaa puheluihin sekä sähköpostiin miltei välittömästi.
### Ulkopuolinen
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

## Touchpoint

![](https://i.imgur.com/i3saRDy.jpg)


## Yleiset käyttötapaukset (General Use Cases)


![](https://i.imgur.com/3VfqzrI.jpg)
![](https://i.imgur.com/WxDNFFK.jpg)


## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)

| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| TV001 | Arviointijärjestelmän tulee luoda profiili jokaiselle käyttäjälle | 
| TV002 | Järjestelmän tulee pystyä automaattisesti luomaan linkkejä sisältäviä sähköposteja |
| TV003 | Järjestelmän tulee pystyä pysymään oikeassa järjestyksessä |
| TV004 | Opiskelijan syöttämien tietojen tulee näkyä kaikille arviointiprosessiin kuuluville |
| TV005 | Opiskelijan tulee syöttää myös vertaisarvioijana toimivan ystävänsä tiedot ennen ehdotuksen lähettämistä |
| TV006 | Poikkeustapauksissa, joissa arvioija ei kykene arvioimaan työtä, tulee palveluun pystyä määrittämään uusi arvioija | 
| TV007 | Arviointijärjestelmän tulee pystyä erottamaan opiskelija sekä arvioija toisistaan |
| TV008 | Opinnäytetyön pitää olla luettavissa mahdollisimman monen selaimen kautta |
| TV009 | Arviointijärjestelmän tulee ilmoittaa jos tarkastuksessa kestää liian kauan aikaa |
| TV010 | Arvioitava työ tulee pystyä poistamaan ja korvaamaan |


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)

| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| ETV001 | Sähköpostiosoitteet yms. henkilötiedot tulee salata jollain tavalla ulkopuolisilta | 
| ETV002 | Järjestelmän tulee ilmoittaa muokatuista tiedoista, esimerkiksi jonkun arvioijan muutoksesta |
| ETV003 | Salainen yhteys |
| ETV004 | Arviointijärjestelmällä tulee olla pääsy JAMKin tietokantaan ja sitä kautta opiskelijoiden tietoihin |
| ETV005 | Sovelluksen tulee ilmoittaa muokatuista raporteista, uusista kommenteista yms. |


### Suorituskyky? (Performance)

| Id | Vaatimuksen kuvaus | Kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| SK001 | Ruuhkanhallinta, anti-DOS | Suorituskyky | HHep |
| SK002 | Kevyt sivurakenne, sivuanimaatiot yms. pois | Suorituskyky | HHep |

### Luotettavuus?

| Id | Vaatimuksen kuvaus | Kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| LU001 | Varmuuskopiot | Luotettavuus | HHep |

### Tietoturva?

| Id | Vaatimuksen kuvaus | Kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| TT001 | Salattu yhteys | Tietoturva | HHep |
| TT002 | 2-vaiheinen todennus | Tietoturva | HHep |
| TT003 | Käyttäjätietojen muokkaus onnistuu vain JAMKin sisäverkossa | Tietoturva | HHep |


## Palvelu MockUp-prototyyppi

https://www.fluidui.com/editor/live/livePreview/cF9zT2xQS3dtb3BpSzJPQ0xVSExtMlgwRTZUT2FwSFFPbA==


## Tärkeimmät tunnistetut ominaisuudet (Features)

| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| [Muistutus](https://github.com/HHep/ohjelmistosuunnittelu/wiki/Muistutus) |
| [Arviointi](https://github.com/HHep/ohjelmistosuunnittelu/wiki/Profiilin-luonti) |
| [1. tarkastus](https://github.com/HHep/ohjelmistosuunnittelu/wiki/1.-tarkastus) |
# Testauksen vaatimukset (Testing requirements)

### Testattavuus

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| [Testitapaus1](https://github.com/HHep/ohjelmistosuunnittelu/wiki/Testitapaus-1) | Sisäänkirjautuminen | Toiminnallisuus |
| [Testitapaus2](https://github.com/HHep/ohjelmistosuunnittelu/wiki/Testitapaus-2) | Ruuhkanhallinta | Suorituskyky |
| [Testitapaus3](https://github.com/HHep/ohjelmistosuunnittelu/wiki/Testitapaus-3) | Selainyhteensopivuus | Toiminnallisuus |
| [Testitapaus4](https://github.com/HHep/ohjelmistosuunnittelu/wiki/Testitapaus-4) | Opinnäytetyön upottaminen järjestelmään | Toiminnallisuus |
| [Testitapaus5](https://github.com/HHep/ohjelmistosuunnittelu/wiki/Testitapaus-5) | Opinnäytetyön poisto järjestelmästä | Toiminnallisuus | 



### Dokumentit, standardit ja lähteet

*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely