# Markdown-kieli
**Markdown** on sivunkuvaus, jolla tuotetaan erilaisia dokumentteja. Useimmat nykyaikaiset Web-palvelimet tukevat **html**:n lisäksi myös `.md`-tiedostoja.

## Koodikatkelmat
Koodikatkelmille eli sniippeteille on oma merkintä, jota ei löydy painikkeista. Se tehdään kolmella ´-merkillä.

```python
syntymävuosi = input("Syntymävuotesi: ")
muutettu = int(syntymävuosi)
nykyvuosi = 2024
ikä = nykyvuosi - muutettu
print("Olet " + str(ikä) + "-vuotias" )
```
## Taulukot
Taulukot luodaan pystyviivojen `|` ja tavuviivojen `-` avulla. Seuraavassa esimerkissä on kolmen sarakkeen taulukko:

| Englanti | Suomi | Käyttötarkoitus|
|---|---|---|
Shift | Vaihto | Iso kirjain tai näppäinhatun ylempi merkki
Backspace | Askelpalautin | Poistaa kirjaimen kursorin vasemmalta puolelta
Delete | Korjausnäppäin | Poistaa kirjaimen kursorin oikealta puolelta
Space(bar) | Välilyönti | Tyhjä väli tai pelkkä aksenttimerkki
Tab (tab) | Sarkausnäppäin (sarkain) | Tyhjää, esim 4 väliä
Tilde | Tilde, nasaali, liudentuma | `~`-merkki
Upper mark | Hattu | `^`-merkki
Back tick | Accent grav | `-Markdown koodin alku ja loppu
Tick | Accent equ | `´`-merkki
Slash | Kauttaviiva | `/`-merkki
Backslash | Kenoviiva | `\`

### Harjoitus1
Selvitä, minkä nimisiä ovat erilaiset sulkeet (bracket) ja tee niistä taulukko, johon tulee 3 saraketta: Nimi suomeksi, Nimi englanniksi ja näppäinkomento. Näppäinkomento koodina (harmaalla pohjalla).

![Näyttökuva 2024-09-16 133552](https://github.com/user-attachments/assets/78494485-a58c-4814-a9fb-68de836a7413)
