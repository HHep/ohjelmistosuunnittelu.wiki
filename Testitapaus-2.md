# Ruuhkanhallinta
## Testitapaus ID: TT002
- Testitapauksen suunnittelija: HHep
- Testitapauksen hyväksyjä: HHep
- Luontipvm : 28.3.2017
## Päivityshistoria
- versio 0.1 - 28.03.2017 - HHep - Testitapaus luotu
## Testin kuvaus
Otetaan selvää siitä, minkälaista ruuhkaa järjestelmä kestää.
## Testin tavoite
Testin tavoite on saada tarkka arvio siitä, kuinka monta samanaikaista kirjautumista riittää ruuhkauttamaan tai kaatamaan järjestelmän.
## Alkutilanne (Pre-state):
Kirjautumisruudussa, tästä voidaan edetä kirjoittamalla jotain sähköposti- tai salasanakenttään, tai painamalla jotain sivulla olevaa näppäintä.
## Testiaskeleet (Test Steps)
- Askel 1: Laitetaan kymmenen bottia kirjautumaan palveluun samanaikaisesti.
- Askel 2: Seurataan palvelun nopeutta ja toimivuutta.
- Askel 3: Toistetaan useita kertoja, aina lisäämällä kymmenen lisää bottia.
## Huomioitava testin aikana
- Kuinka kauan kirjautumisessa kestää minkäkinlaisen ruuhkan alla?
- Missä vaiheessa palvelu kaatuu?
- Onnistuvatko kaikki kirjautumiset?
## Testin lopputilanne (End-State)
- Palvelu on täynnä käyttäjiä, tai se on kaatunut.
## Testin "tuomio"/tulos (Pass/Fail Criteria):
- PASS: 90% sisäänkirjautumisista onnistuu.
- FAIL: Alle 90% sisäänkirjautumisista onnistuu.