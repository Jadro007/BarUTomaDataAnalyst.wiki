# BarUTomaDataAnalyst wiki!

### Zadání:
Úkolem je vypracovat aplikaci na analýzu exportovaných dat z projektu "Bar management and ordering" - tento projekt poskytuje REST API (JSON výstup) s informacemi o barech, událostech, drincích, ingrediencích, uživatelích a uskutečněných objednávkách. Vytvořená desktopová aplikace se musí autentizovat (údaji zadanými uživatelem do aplikace) a JSON převést do vhodně strukturovaného XML formátu (předem definovaného pomocí formálního modelu) a dále ho zpracovat do přehledných a zajímavých grafů a statistik (např. statistika o nejvíce objednávaném drinku, vývoj prodeje drinků v čase, porovnávání dvou barů/drinků atd.).

### Rozdělení úkolu:
* Tomáš Schmidl - Databáza, Schema, Pomoc s GUI
* Eva Šmijáková - Grafické rozhraní
* Martina Minátová, Benjamin Varga - Zpracování dat z API, transformace do schématu, Autentizace

### Dokumentace:
* Tomáš Schmidl - [DocBook](https://github.com/Jadro007/BarUTomaDataAnalyst/blob/master/docbook/410087.pdf)
* Eva Šmijáková -  [DocBook] (https://github.com/Jadro007/BarUTomaDataAnalyst/blob/master/docbook/433478.pdf)
* Martina Minátová - [DocBook] (https://github.com/Jadro007/BarUTomaDataAnalyst/blob/master/docbook/422188.pdf)
* Benjamin Varga - [DocBook] (https://github.com/Jadro007/BarUTomaDataAnalyst/blob/master/docbook/410371.pdf)
* [prezentace] (https://github.com/Jadro007/BarUTomaDataAnalyst/blob/master/docbook/prezentace.pdf) 
* JavaDoc dokumentaci lze nalézt ve složce _docbook/javadoc_.

### Orientace:
Vygenerový jar soubor i se všemi knihovnami a resources lze nalézt ve složce _jar_ v archivu _BarUTomaDataAnalyst.zip_. Po vyextrahování se program spouští přes _BarUTomaDataAnalyst.jar_. 