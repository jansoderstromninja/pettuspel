# Hinn till Pettufärjan

Ett litet 3D-körspel i webbläsaren. Du kör på Pettus riktiga vägar och försöker hinna till färjan innan den går.

- **Hinn till färjan:** kör ombord före nästa avgång enligt tidtabellen.
- **Kör fritt i riktig tid:** klockan, ljuset, årstiden, vädret och färjan följer verkligheten på Pettu.
- **Min stuga:** välj ditt eget hus på kartan och starta därifrån. Valet sparas bara i din egen webbläsare.

## Styrning

| | Dator | Telefon och surfplatta |
|---|---|---|
| Köra | Piltangenter eller WASD | Styrplatta till vänster, gas och broms till höger |
| Handbroms | Mellanslag | |
| Tuta | H | Tuta |
| Till vägen | R | Till vägen |
| Byt kamera | C | Kamera |

## Filer

- `index.html`: hela spelet
- `pettu.json`: vägar, hus, stränder och bryggor
- `hojd.json`: höjder i ett 8-metersrutnät
- `version.json`: senaste versionsnumret, så att spelet kan säga till när det finns en nyare version

Spelet behöver ingen byggprocess. Öppna det via en webbserver, till exempel tillägget Live Server i VS Code. Om du öppnar filen direkt från disken kan kartan inte läsas in.

## Versioner

Höj numret både i `VERSION` i `index.html` och i `version.json` vid varje uppdatering.

- **3** (27/12/2026): versionsnummer i menyn och besked när en ny version finns
- **2** (27/12/2026): färjans klaffar rör sig, gatlampor vid båda färjfästena
- **1** (27/12/2026): första versionen på nätet

## Datakällor

- Karta: © OpenStreetMaps bidragsgivare, [ODbL](https://www.openstreetmap.org/copyright)
- Höjder: Lantmäteriverket, Höjdmodell 2 m, 12/2026, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), omräknade till ett glesare rutnät
- Väder: [Open-Meteo](https://open-meteo.com/)
- Tidtabell: [petunlossi.com](https://petunlossi.com/), kompletterad för hand

Det här är ett hobbyprojekt och har ingen koppling till färjans drift. Kolla alltid den riktiga tidtabellen.
