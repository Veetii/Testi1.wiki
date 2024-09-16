# Markdown-kieli
**Markdown** on sivunkuvauslausekieli, jolla tuotetaan erilaisia dokumentteja. Useimmat nykyaikaiset Web-palvelimet tukevat **html**:n lisäksi myös .md-tiedostoja

## Koodikatlekmat
Koodikatkelmille eli snippeteille on oma merkintä, jota ei löydy painikkeista. Se tehdään kolmella ´-merkillä.'

``` python ika = 18
if ika > 18:
    print("Olet aikuinen. Voit äänestää.")
else:
    print("Et voi äänestää.")
```







`##Taulukot`
Taulukot luodaan pystyviivojen | ja tavuviivojen `-`
 avulla. Seuraavassa esimerkissä on kolmen sarakkeen taulukko:

| Englanti | Suomi | Käyttötarkoitus |
|---|---|---|
Shift | Vaihto | Iso kirjain tai näppäinhatun ylempi merkki 
Backspace | Askelpalautin | Poistaa kirjaimen kursorin vasemmalta puolelta
Delete | Korjausnäppäin | Poistaa kirjaimen kursorin oikealta puolelta
Space(bar) | Välilyönti | Tyjä väli tai pelkkä aksenttimerkki
Tabulator (tab) | Sarkausnäppäin (sarkain) | Tyhjää, esim 4 väliä
Tilde | Tilde, nasaali, liudentuma | `~`-merkki
Upper mark | Hattu | `^`-merkki
Back tick | Accent grav | Markdown: koodin alku ja loppu
Tick | Accent equ | `´`-merkki
Slash | Kauttaviiva | `/`
Back slash | Kenoviiva | `\`-merkki

## Harjoitukset1
Selvitä, minkä nimisiä ovat erilaiset sulkeet (bracket) ja tee niistä taulukko, johon tulee 3 saraketta: Nimi suomeksi, Nimi englanniksi ja symboli ja näppäinkomento. Näppäinkomento koodina (harmaalla pohjalla).
| Englanti | Suomi | Käyttötarkoitus |
|---|---|---|
Brackets | Sulkeet | `()`-merkki
ampersand | ampersandi | `&`-merkki
asterisk | tähti | `*`-merkki

> :warning: Guthubin markdown ei tue ylä ja alanindeksejä normaalia tavalla, vaan joudumme käyttämään **html**-tageja niiden tekemiseen.

## Ala- ja yläindeksit
Indeksiin tulevat kirjaimet ja numerot vaativat html-tagien käyttämistä. Yläindeksi (superscript) saadaan aikaiseksi `<sup> indeksi </sup>`avulla.  Alaindeksi taas tehdään `<sub>` indeksi </sub>` merkinnällä.

Esimerkiski neilömetri on `m<sup>2>/sup>` tai veden kemiallinen kaava H<sib>2</sub>0



![image](https://github.com/user-attachments/assets/1b8236f5-3784-4cb0-85cd-d957af9a9d8d)



