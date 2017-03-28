# Selainyhteensopivuus
## Testitapaus ID: TT003
- Testitapauksen suunnittelija: HHep
- Testitapauksen hyväksyjä: HHep
- Luontipvm : 28.3.2017
## Päivityshistoria
- versio 0.1 - 28.03.2017 - HHep - Testitapaus luotu
## Testin kuvaus
Otetaan selvää siitä, millä selaimilla palvelu toimii.
## Testin tavoite
Testin tavoite on ottaa selvää, tarvitseeko selainyhteensopivuutta lisätä.
## Alkutilanne (Pre-state):
Kasa eri selaimia asennettuna ja valmiina kokeilemaan arviointijärjestelmää.
Kirjautumisruudussa, tästä voidaan edetä kirjoittamalla jotain sähköposti- tai salasanakenttään, tai painamalla jotain sivulla olevaa näppäintä.
## Testiaskeleet (Test Steps)
- Askel 1: Katsotaan, pystyyko etusivulla tekemään mitään nykyisellä selaimella.
- Askel 2: Jos pystyy, kirjaudutaan sisään ja katsotaan tuleeko vastaan ongelmia sivua käytettäessä.
- Askel 3: Jos tulee ongelmia, ne kirjataan ylös.
- Askel 4: Jos ei tule ongelmia, tai ongelmat loppuvat, otetaan käyttöön seuraava selain.
## Huomioitava testin aikana
- Tarkista, että et ole asentanut minkäänlaisia lisäosia selaimiin. Käytä vain vanilla-versioita.
## Testin lopputilanne (End-State)
- Palvelu toimii selaimilla X ja ei toimi selaimilla Y. Selaimissa Y virhe johtuu mitä luultavammin ongelmasta Z.
## Testin "tuomio"/tulos (Pass/Fail Criteria):
- PASS: Palvelu toimii 80% valituista selaimista (vähintään 10)
- FAIL: Palvelu toimii vähemmällä kuin 80% valituista selaimista (vähintään 10)