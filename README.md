# Kuura

**Kevyt ja kaunis työpöytä Windowsille.** Kuura tuo koneeseen siistin telakan, widgetit, yläreunan saaren,
ohjauskeskuksen ja oman aloitusvalikon, ja se pysyy silti niin kevyenä, ettei sitä huomaa taustalla.

![Kuura työpöydällä](kuvat/tyopoyta.jpg)

### [⬇ Lataa Kuura](https://github.com/US213/Kuura/releases/latest/download/Kuura.exe)

Linkistä tulee aina uusin versio. Ilmainen, ei mainoksia, ei tiliä.

---

## Asennus

1. **Lataa** `Kuura.exe` yllä olevasta linkistä.
2. **Kaksoisklikkaa** sitä. Kuura asentaa itsensä omaan kansioonsa ja käynnistyy. Järjestelmänvalvojan
   oikeuksia ei tarvita.
3. Jos Windows sanoo *"Windows suojasi tietokoneesi"*, valitse **Lisätietoja** → **Suorita silti**.
   Ilmoitus tulee, koska Kuura on pieni oma ohjelma, jolla ei ole maksullista allekirjoitusta.

Haluatko, että Kuura on päällä aina kun avaat koneen? Ota käyttöön **Asetukset → Yleiset → Käynnistä
Windowsin mukana**.

## Mitä Kuurassa on

![Telakka](kuvat/telakka.png)

- **Telakka** – lempiohjelmat näytön alareunaan. Kuvakkeet suurenevat hiiren alla, avoimet ohjelmat näkyvät
  pisteenä, ja telakka voi piiloutua itsestään. Tiedoston tai kansion saa telakkaan Resurssienhallinnan
  hiiren oikean painikkeen valikosta. Kuura voi korvata Windowsin tehtäväpalkin kokonaan.
- **Widgetit** – kello, kalenteri, sää, maailmankello, päivälaskuri, ajastin, muistiinpano, tehtävät,
  musiikki, kuva, järjestelmä, verkko, levyt, pikakuvakkeet, pelit, viimeisimmät tiedostot ja maapallo.
  Jokaisessa on kolme kokoa, ja ne asettuvat siististi ruudukkoon.
- **Yläreunan saari** – soiva musiikki, äänenvoimakkuuden ja kirkkauden muutokset sekä kello näytön
  yläreunassa.
- **Aloitusvalikko** – haku sovelluksiin, asetuksiin ja tiedostoihin. Win-näppäin avaa Kuuran valikon tai
  halutessa koko näytön sovellusruudukon.
- **Ohjauskeskus** – Wi-Fi, Bluetooth, ääni, tumma tila, näyttökuva ja lukitus yhdellä klikkauksella.
- **Taustakuvat** – päivän kuva vaihtuu halutessa itsestään, valittavana on aiheita (luonto, avaruus,
  vuoret…), tai voit käyttää omaa kuvaa. Lukitusnäyttö saa saman tyylin ilman Windowsin mainoksia.
- **Valot ja tuulettimet** – jos koneessa on RGB-valoja tai ohjattavia tuulettimia, Kuura löytää ne ja niitä
  voi säätää suoraan ohjauskeskuksesta. Jos ei ole, kohtaa ei näytetä ollenkaan.
- **Peli- ja videotila** – Kuura väistyy, kun peli tai video on koko näytöllä.
- **Kevennä Windowsia** – halutessa Kuura sulkee Windowsin raskaita osia, kuten Windowsin omat widgetit
  ja turhan taustatoiminnan.
- **Kolme kieltä** – suomi, svenska ja English.

| Aloitusvalikko | Ohjauskeskus |
|---|---|
| ![Aloitusvalikko](kuvat/aloitus.jpg) | ![Ohjauskeskus](kuvat/ohjauskeskus.jpg) |

| Widgetit | Asetukset |
|---|---|
| ![Widgettigalleria](kuvat/widgetit.png) | ![Asetukset](kuvat/asetukset.jpg) |

## Kevyt

Kuura on tehty Windowsin omilla työkaluilla. Siinä ei ole selainmoottoria eikä ylimääräisiä taustaohjelmia.
Testikoneella se käynnistyy noin puolessa sekunnissa ja käyttää noin 70 Mt muistia. Widget tekee työtä
vain silloin, kun se on työpöydällä.

## Päivittyy itsestään

Kuura katsoo tältä sivulta muutaman tunnin välein, onko uutta versiota. Uusi versio ladataan taustalla ja
otetaan käyttöön huomaamatta, kun et käytä konetta. Kaikki asetukset säilyvät. Jos uusi versio ei jostain
syystä käynnistyisi, Kuura palaa itse edelliseen versioon.

Päivityksen voi tarkistaa myös käsin: **Asetukset → Tietoja → Tarkista päivitykset**.

## Yksityisyys

Kuura ei kerää tietojasi eikä lähetä niitä minnekään. Se ottaa yhteyttä verkkoon vain näissä tilanteissa:

| Mihin | Miksi |
|---|---|
| GitHub | päivitysten tarkistus |
| Open-Meteo | sää, jos sääwidget on käytössä |
| Bing ja wallhaven | taustakuvat, jos valitset niitä |
| NASA | maapallowidgetin kuva, jos widget on käytössä |
| ipapi.co / ipinfo.io | maa kielen valintaan, kerran ensimmäisellä käynnistyskerralla |

Asetukset ovat vain omalla koneellasi kansiossa `%APPDATA%\Kuura`.

## Poistaminen

1. Ota pois **Asetukset → Yleiset → Käynnistä Windowsin mukana**.
2. Paina **Asetukset → Tietoja → Lopeta Kuura**. Windowsin tehtäväpalkki palaa.
3. Poista kansiot `%LOCALAPPDATA%\Programs\Kuura` ja `%APPDATA%\Kuura`.

## Vaatimukset

Windows 10 tai 11. Muuta ei tarvita.

---

Taustakuva kuvissa on tehty Kuuralle. [Lataa se itsellesi](kuvat/kuura-taustakuva.jpg).
