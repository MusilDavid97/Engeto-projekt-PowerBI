# Engeto projekt Power BI
Zdravím, mé jméno je David Musil a tohle je můj Power BI projekt pro získání certifikátu pro akademii Engeto. Cílem projektu je vybrat vlastní předpřipravený dataset a vytvořit z něj zajímavou a přehlednou prezentaci dat pomocí Power BI. 
Pro svůj projekt jsem si vybral dataset zaměřený na závody MotoGP v letech 2020–2025.

## Obsah projektu
Výsledný report obsahuje čtyři stránky:
- **Úvod** - úvodní stránka s možností přechodu do reportu
- **Dashboard** - celkový přehled závodů, jezdců, získaných bodů a vítězství
- **Jezdci** - podrobnější analýza výsledků jezdců, jejich startovních a cílových pozic
- **Okruhy** - přehled závodních okruhů, vítězů a průměrných startovních pozic vítězů

Jednotlivé stránky obsahují interaktivní filtry, které umožňují zobrazovat výsledky podle vybraných sezón, jezdců a okruhů.

## Použité výpočty
V projektu jsem pomocí DAX vytvořil vlastní míry pro výpočet počtu jezdců, závodů, vítězství, vítězů a pódiových umístění.

Dále jsem vytvořil dva kalkulované sloupce:
- **Posun pozic** - rozdíl mezi startovní a cílovou pozicí jezdce
- **Kategorie výsledku** - rozdělení výsledků na vítězství, pódia a ostatní umístění

## Použité prvky Power BI
- Propojení tří datových tabulek (Jezdci, Výsledky, Závody)
- Využití různých typů vizualizací, například grafů, tabulek, matic a karet
- Interaktivní filtrování pomocí slicerů
- Navigace mezi jednotlivými stránkami pomocí tlačítek
