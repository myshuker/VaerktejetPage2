# Cookmedical – Værktøjs status

En enkel webside, der tjekker status for et værktøj: om det er **SW Valid** og **Process Valid**. Hvis der findes et billede af værktøjet, bliver det også vist.

## Sådan bruges siden

1. Åbn `index.html` i en browser. Der kræves ingen server eller internetforbindelse.
2. Skriv i feltet **Værktøjet nummer eller navn**:
   - **Et nummer**, fx `EQ00011597`, `52580`, `52580-C` eller et Asset-nummer som `1006378`. Resultatet vises mens du skriver.
   - **En del af navnet**, fx `balloon` eller `ballonmaskine ø2`. Der vises forslag med værktøjets navn. Vælg et forslag med musen eller med piletasterne og Enter. Trykker du **Søg** uden at vælge, bruges det første forslag.
3. **Scan en stregkode** med Asset-nummeret:
   - **Håndscanner (USB/Bluetooth):** Markøren står i søgefeltet, når siden åbnes. Scan stregkoden, så søges der med det samme. Efter hver søgning er teksten markeret, så næste scanning erstatter den.
   - **Kamera på telefon/tablet:** Tryk på **Scan** og ret kameraet mod stregkoden. Knappen vises kun på telefon og tablet (iPhone og Android), ikke på pc. Browserens egen stregkodelæser bruges, hvis den findes, ellers ZXing-biblioteket (`zxing.min.js`). Kameraet virker kun, når siden åbnes fra en webserver med **https** (ikke som fil).
4. **Lys eller mørk tilstand:** Tryk på knappen øverst til højre (**☾ Mørk** / **☀ Lys**). Valget huskes i browseren. Første gang følger siden systemets indstilling.
5. **Reservedele:** Tryk på knappen **Reservedele** under **Søg**. Den åbner `reservedele.html`. Søg med ét eller flere af felterne **Description**, **Bin** og **Part**. Resultatet vises mens du skriver: **Description**, **Bin**, **Part** og **Store Quantity**. Udfylder du flere felter, skal alle passe. I Description skal alle ord indgå, i vilkårlig rækkefølge. Der vises højst 100 resultater ad gangen. Tryk på **← Værktøjs status** for at gå tilbage.

## Hvad viser siden

| Resultat | Kilde |
|---|---|
| **Equipment name** | Kolonnen **Description** i `ASSET_DATA` i `asset-data.js` (fra værktøj.xlsx). Dækker nummeret flere rækker, vises navnet uden "(...)" og uden gentagelser, fx `Pulling machine - Nedtrækningsmaskine`. Hvis nummeret ikke findes dér: navnet fra `SW_TOOL_DATA` |
| **SW Valid / Not SW Valid** | `SW_TOOL_DATA` i `data.js` (fra D00174522-Rev105.xlsx) |
| `Active` → "SW Valid" (grøn) | |
| `Obsolete` → "Not SW Valid" (rød) | |
| **Quality Risk Group**, **Status (værktøj)** og **Location** | `ASSET_DATA` i `asset-data.js` (fra værktøj.xlsx) |
| **Process Valid / Not process Valid** | `PROCESS_TOOL_DATA` i `data.js` (fra D00018073-Rev075.xlsx) |
| **Billede** (billede af værktøjet) | Mappen `images/tools/` |

Nummersøgningen bruger disse kolonner:

- I SW-data: `eq` (EQ-Number), `dnum` (D-number) og `legacy` (Legacy number).
- I værktøj.xlsx: **Alias**, **Asset** og **Category** (EQ-nummer). Findes intet, sammenlignes med Alias-nummeret før den første "-", fx `154071` finder `154071-∞_ID3980`.

Navnesøgningen bruger kolonnen **Description** i værktøj.xlsx. Alle indtastede ord skal indgå i navnet, i vilkårlig rækkefølge.

Hvis et Asset-nummer ikke findes i SW-data, bruger siden værktøjets Alias og EQ-nummer fra værktøj.xlsx i stedet. Når et EQ-nummer dækker flere assets, vises alle de forskellige værdier, fx "Installed, Retired".

Findes nummeret stadig ikke, søger siden med nummeret før den første "-", fx `154426-1,30-∞_ID5247` → `154426`. Det gælder SW-status, Process Valid og billedet.

**Flere versioner:** Søger du på et nummer uden endelse, fx `154573`, og findes der flere versioner i D00174522 (`154573-A`, `154573-B`), vises hver version på sin egen linje med **SW Valid / Not SW Valid** og **Process Valid / Not process Valid**. Det samme gælder et EQ-nummer, der dækker flere versioner. En version er Process Valid, når dens Legacy- eller D-nummer står i D00018073, eller når det søgte nummer selv står dér.

Søgningen skelner ikke mellem store og små bogstaver.

Hvis værktøjet kun findes i værktøj.xlsx, vises Equipment name sammen med "Værktøjet ikke på SW Valid list". Findes nummeret slet ikke, vises beskeden: "Please check input or Værktøjet ikke på SW Valid list".

## Filer

```
index.html        Sidens struktur
style.css         Design (skrifttypen er indlejret i filen)
script.js         Søgning og visning af resultater og billeder
common.js         Dato og knappen lys/mørk (bruges af begge sider)
data.js           Data fra D00174522 og D00018073
asset-data.js     Data fra værktøj.xlsx
zxing.min.js      ZXing 0.23.0 (Apache-2.0-licens) til at læse stregkoder med kameraet
reservedele.html  Siden Reservedele (søgning i reservedele)
reservedele.js    Søgning og visning på siden Reservedele
reservedele-data.js  Data fra Reservedele.xlsx
images/           Logo og ikoner
images/tools/     Billeder af værktøjer
```

## Billeder af værktøjer

En browser kan ikke se, hvilke filer der ligger i en mappe. Derfor prøver siden mulige filnavne i rækkefølge, indtil den finder et billede. Understøttede filtyper: `png`, `jpg`, `jpeg`, `webp`, `gif`.

Rækkefølgen for billedsøgningen:

1. **Det fulde nummer** som indtastet, derefter værktøjets andre numre fra data. Eksempel: `153916-A.jpg`
2. **Nummeret uden bogstav-endelsen**, derefter **nummeret før den første "-"**. Eksempel: `52827-A` → `52827.jpg`, `153227-∞` → `153227.jpg`. Derefter værktøjets **Asset-numre** fra værktøj.xlsx, fx `1007404.jpg`
3. **Et alias** fra listen `NAME_IMAGE_ALIASES` i `script.js`. Eksempel: `Balloon Machine` → `Ballonmaskine.jpg`
4. **Navnet fra SW-data** (D00174522) skrevet på flere måder. Eksempel: `Laser welder.jpg`
5. **Description fra værktøj.xlsx**: hele teksten, hver del omkring " - " og hver del uden "(...)". Eksempel: `Laser welder - Lasersvejser` → `Laser welder` → alias `Lasersvejser.jpg`. Trin 3 og 4 bruges også på hver af disse navne.

**Sådan tilføjer du et billede:** Læg filen i `images/tools/` og navngiv den efter værktøjets nummer, fx `52580.jpg`.
Hvis filnavnet er forskelligt fra Equipment name, skal du tilføje en linje i `NAME_IMAGE_ALIASES`:

```js
"balloon machine": "Ballonmaskine.jpg",
```

> Bemærk: Hvis der findes to filer med samme navn men forskellig filtype, vises `.png`-filen, fordi siden prøver `.png` før `.jpg`.

## Opdatering af data

1. Erstat indholdet af `SW_TOOL_DATA` eller `PROCESS_TOOL_DATA` i `data.js` med de nye data fra Excel-filerne.
   For værktøj.xlsx: Erstat rækkerne i `ASSET_DATA` i `asset-data.js`. Hver række er `[Category, Alias, Asset, Description, Status, Quality Risk Group, Location]`.
   For Reservedele.xlsx: Erstat rækkerne i `PARTS_DATA` i `reservedele-data.js`. Hver række er `[Part, Description, Bin, Store Quantity]`.
2. Opdater filnavnene (Rev) i footeren i `index.html` (og `reservedele.html`).
3. **Hæv versionsnummeret** `?v=46` i `index.html` og `reservedele.html` (fx til `?v=47`). Ellers kan browsere blive ved med at vise de gamle filer fra deres cache.
