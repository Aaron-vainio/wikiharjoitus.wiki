# Markdown-kieli
**Markdown** on sivunkuvauskieli, jolla tuotetaan erilaisia dokumentteja. Useimmat nykyaikaiset Web-palvelimet tukevat **html**:n lisäksi myös `.md`-tiedostoja

## Koodikatkelmat
koodikatkelmille eli snippeteille on oma merkintä, jota ei löydy painikkeista. se tehdään kolmella `-merkillä.

```python
print("moi") 
```

##Taulukot
Taulukot luodaan pystyviivojen `|` ja tavuviivojen `-` avulla. seuraavassa esimerkissä on kolmen sarakkeen taulukko:

| Englanti | Suomi | Käyttötarkoitus |
|---|---|---|
Shift | Vaihto | Iso kirjain tai näppäinhatun ylempi merkki
Backspace | Askelpalautin | Poistaa kirjaimen kursorin vasemmalta puolelta
Delete | Korjausnäppäin |  Poistaa kirjaimen kursorin oikealta puolelta
Space(bar) | Välilyönti | Tyhjä väli tai pelkkä aksenttimerkki
Tabulator (tab) | sarkausnäppäin (sarkain) | tyhjää, esim 4 väliä
Tilde | Tilde, nasaali, liudentuma | `~`-merkki
Upper mark | Hattu | `^`-merkki
Back tick | Accent grav | `-merkki Markdown: koodin alku ja loppu
Tick | Accent equ | `´`-merkki
Slash | Kauttaviiva | `/`-merkki
Back slash | Kenoviiva | `\`-merkki

### Harjoitus1
Selvitä, minkä nimisiä ovat erilaiset sulkeet (bracket) ja tee niistä taulukko, johon tulee 3 saraketta: nimi englanniksi, nimi suomeksi Symboli ja näppäinkomento

| Englanti | Suomi | Näppäinkomento | Symboli
|---|---|---|---|
Braces | Aaltosulkeet | Alt Gr + `7`/`0`-merkki | `{}`
Square brackets | Hakasulkeet | Alt Gr + `8`/`9`-merkki | `[]`
Arch brackets | Kaari sulkeet | Shift + `8`/`9`-merkki | `()`


> :warning: Githubin markdown ei tue ylä- ja alaindeksejä normaalilla tavalla, vaan joudumme käyttämään ##html""-tageja niiden tekemiseen.

## Ala- ja yläindeksit
Indeksiin tulevat kirjaimet ja numerot vaativat html-tagien käyttämistä. Yläindeksi (supercript) saadaan aikaiseksi </sup>avulla. Alaindeksi (subscript) taas tehdään `<sub> indeksi </sub>` merkinnällä.

Esimerkiksi neliömetri on m<sup>2</sup> tai veden kemiallinen kaava H<sub>2</sub>0
﻿

![image](https://github.com/user-attachments/assets/51b4b145-5258-4f72-8fc3-3e0997d24202)
