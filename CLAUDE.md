# PianoNuotit

Selaimessa toimiva sovellus pianonuottien lukemisen harjoitteluun. Käyttäjä on Mikko, ja käyttöliittymän kieli on suomi.

## Rakenne

- Koko sovellus on yhdessä tiedostossa `index.html`: HTML, CSS ja JS samassa paketissa. Build-vaihetta tai riippuvuuksia ei ole.
- Ulkoisena resurssina ladataan vain Google Fonts: Familjen Grotesk (teksti) ja Noto Music (nuottiavaimet 𝄞 𝄢 sekä merkit ♯ ♭).
- Julkaisu tapahtuu GitHub Pagesilla main-haarasta.
- Kehityksen aikana sovelluksen voi avata suoraan selaimessa tai ajaa esim. komennolla `python3 -m http.server`.

## Harjoittelumuodot

- **A – Tunnista nuotti:** viivastolla näkyy nuotti, ja käyttäjä vastaa sävelnimellä (napit C D E F G A H tai näppäimistö). Tasolla 8 valitaan ensin etumerkki (♭ ♮ ♯).
- **B – Soita kosketin:** viivastolla näkyy nuotti, ja käyttäjä painaa ruudun koskettimistolla oikeaa kosketinta oikeasta oktaavista. Vertailu tehdään MIDI-numeroilla, joten enharmoniset vastineet hyväksytään. Halutessaan käyttäjä voi yhdistää MIDI-koskettimen Web MIDI -rajapinnalla.
- **X – Tutki viivastoa:** ei pisteitä. Viivaston klikkaus (tai raahaus nappi pohjassa) näyttää nuotin nimen ja korostaa koskettimen; koskettimen klikkaus näyttää nuotin viivastolla.
- **K – Selaa sointuja** ja **C – Sointuharjoitus** ovat Soinnut-välilehden alla. Soinnut (`CT`, `chord()`) kirjoitetaan teoreettisesti oikein, joten niissä voi esiintyä myös Eis, His, Ces, Fes ja tuplaetumerkit. Harjoituksessa hyväksytään mikä tahansa käännös (vertailu sävelluokilla). Sointutasot ovat `CLEVELS`, edistyminen avaimella `C`+taso.
- Kaikki koskettimistoa käyttävät tilat jakavat saman `.piano`-elementin, joka siirretään tilan `ans`-osioon.

## Käsitteet ja nimeäminen

- Sävelnimet ovat suomalaisia: H tarkoittaa englannin B:tä, ja B tarkoittaa H♭:tä. Ylennetyt sävelet ovat Cis, Dis, Fis, Gis ja Ais, alennetut Des, Es, Ges, As ja B (`nm()`). Englanninkielinen merkintä näytetään toissijaisena, esim. `C♯4` (`sci()`).
- Nuotti on olio `{clef:'G'|'F', d, acc}`:
  - `d` on diatoninen indeksi `oktaavi*7 + kirjainindeksi` (C=0 … H=6), eli keski-C = C4 = 28.
  - `acc` saa arvon -1, 0 tai 1.
  - `midi(n)` laskee MIDI-numeron.
- Viivaston alin viiva on diskanttiavaimella E4 (d=30) ja bassoavaimella G2 (d=18), ks. `base()`.
- Etumerkkejä käytetään vain tavallisissa kohdissa: ylennys C D F G A ja alennus D E G A H. Muotoja Eis, His, Ces tai Fes ei käytetä.

## Tasot (`LEVELS`)

1. Diskantti C4–G4
2. Diskantti C4–C5
3. Diskantti C4–G5
4. Basso C3–C4
5. Basso E2–C4
6. Molemmat avaimet
7. Apuviivat: diskantti A3–C6, basso C2–E4
8. Ylennys- ja alennusmerkit

Tasot ovat yhteiset molemmille harjoittelumuodoille, mutta edistyminen seurataan kummallekin erikseen (avain `mode+taso`, esim. `A3`).

## Logiikka

- **Läpäisy:** taso on läpäisty, kun viimeisistä 20 vastauksesta vähintään 18 on oikein. Jos `S.auto` on päällä, sovellus siirtyy seuraavalle tasolle.
- **Painotettu arvonta:** väärä vastaus kasvattaa nuotin painoa 2:lla (enintään 8) ja oikea pienentää sitä 0,5:llä (vähintään 1). Sama nuotti ei tule kahdesti peräkkäin.
- **Tallennus:** tila `S` tallennetaan localStorageen avaimella `pianonuotit.v1` (vanha avain `nuottitreeni.v1` luetaan varalla, jotta aiempi edistyminen säilyy). Jos tallenteen rakenne muuttuu, avaimen versio pitää nostaa.
- **Ääni:** Web Audio -syntetisaattori, jossa on kolme osasäveltä ja eksponentiaalinen vaimeneminen (`play()`). Äänen saa soittaa vain klikkauksen käsittelijästä.

## Viivaston piirto (SVG)

- viewBox on 300×168. Viivaväli `SP=14`, ylin viiva on kohdassa y=56 ja nuotin x-koordinaatti on 196.
- Avainten sijainnit on tarkistettu Noto Music -fontilla, joten älä muuta niitä ilman visuaalista tarkistusta:
  - 𝄞 asetetaan kohtaan `y=BOT`, jolloin kiemura kiertää G-viivaa.
  - 𝄢 asetetaan kohtaan `y=TOP+SP*3.2`, jolloin pisteet ovat F-viivan ympärillä.
- Varsi osoittaa ylös, kun nuotti on keskiviivan alapuolella.

## Tyyli

- Visuaalinen idea on piano: lakanmusta yläpalkki, punainen huopaviiva (#b3122e) ja norsunluunväriset koskettimet.
- Tuettuina ovat vaalea ja tumma teema (`light-dark()` sekä `data-theme` juuressa).
- Ensisijainen käyttöympäristö on puhelin, noin 390 px leveä. Kosketusalueiden on oltava vähintään 44 px, ja koskettimisto vierittyy vaakasuunnassa.
- Kaikki käyttöliittymän tekstit kirjoitetaan suomeksi.

## Kehitysideoita

- Nuotin soittaminen kuulonvaraisesti eli nuottikuulo-harjoitus
- Aikarajoitettu haastetila
- Usean nuotin sarjat; soinnut bassoavaimella ja käännöksinä viivastolla
- Tilastot nuoteittain: mitkä menevät useimmin väärin
- Tiedoston pilkkominen erillisiksi `style.css`- ja `app.js`-tiedostoiksi, jos koodi kasvaa paljon
