# Sisäänkirjautuminen
## Testitapaus ID: TT001
- Testitapauksen suunnittelija: HHep
- Testitapauksen hyväksyjä: HHep
- Luontipvm : 28.3.2017
## Päivityshistoria
- versio 0.1 - 28.03.2017 - HHep - Testitapaus luotu
## Testin kuvaus
Otetaan selvää siitä, että toimiiko kirjautuminen vai tuleeko sen yhteydessä jonkin sortin virheitä.
## Testin tavoite
Sisäänkirjautuminen ei saa epäonnistua millään tavalla. Jos se kuitenkin epäonnistuu, on otettava selvää, mistä se johtuu. Testin tavoitteena on katsoa, toimiiko sisäänkirjautuminen luotettavasti sekä turvallisesti (katsotaan, että käyttäjä ei pääse esim. toisen käyttäjän tunnuksilla sisään ilman syöttämättä salasanaa).
## Alkutilanne (Pre-state):
Kirjautumisruudussa, tästä voidaan edetä kirjoittamalla jotain sähköposti- tai salasanakenttään, tai painamalla jotain sivulla olevaa näppäintä.
## Testiaskeleet (Test Steps)
- Askel 1: Kirjoita sähköpostiosoite kenttään. Odotettu tulos on, että sähköpostikenttään pystyy kirjoittamaan.
- Askel 2: Kirjoita salasana kenttään. Odotettu tulos on, että salasanakenttään pystyy kirjoittamaan.
- Askel 3: Kirjaudu sisään. Odotettu tulos on, että sisäänkirjautuminen onnistuu, ja käyttäjä päätyy oikeille tunnuksille.
- Askel 4: Kirjaudu ulos palvelusta. Odotettu tulos on, että palataan kirjautumisruutuun, eikä siitä voida enää palata takaisin palveluun ilman kirjautumalla sisään uudestaan esimerkiksi linkin kautta.
- Askel 5: Toista useita kertoja. Odotettu tulos on, että sovellus ei mene sekaisin useasta kirjautumisyrityksestä.
## Huomioitava testin aikana
- Sekä oikeilla että väärillä tunnuksilla kirjautumista
- Kulkeeko tieto verkon läpi salaisesti? (Wireshark)
## Testin lopputilanne (End-State)
- Oikean sähköpostin ja salasanan syötettyä kirjautumiset onnistuvat, ja väärin syötettyjen tietojen kirjautumiset epäonnistuvat.
## Testin "tuomio"/tulos (Pass/Fail Criteria):
Kaikki oikeat kirjautumiset onnistuvat, virheelliset kirjautumiset eivät onnistu ja salasanaa ei voi urkkia esimerkiksi Wiresharkin avulla.