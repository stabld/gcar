LOGA DODAVATELSKÝCH ZNAČEK
==========================

Sem patří loga výrobců. Nahraj sem soubor se správným názvem a logo se
na webu objeví samo — NENÍ potřeba nic přegenerovávat ani spouštět
build.py. Stačí soubor nahrát na GitHub.

NÁZVY SOUBORŮ
-------------
Musí sedět přesně, jinak se logo nenačte:

    castrol      →  castrol.svg   nebo  castrol.png
    total        →  total.svg     nebo  total.png
    elf          →  elf.svg       nebo  elf.png
    ks-tools     →  ks-tools.svg  nebo  ks-tools.png
    thule        →  thule.svg     nebo  thule.png
    boll         →  boll.svg      nebo  boll.png
    as-pl        →  as-pl.svg     nebo  as-pl.png
    ath-heinl    →  ath-heinl.svg nebo  ath-heinl.png
    amtra        →  amtra.svg     nebo  amtra.png
    atas         →  atas.svg      nebo  atas.png
    energy       →  energy.svg    nebo  energy.png

STAV (27. 11. 2026): pruh rozšířen na všechny větší prodávané značky.
Nahraná loga: castrol.png, total.png, elf.svg, ks-tools.svg, thule.png,
boll.svg, as-pl.png, ath-heinl.svg, amtra.png.
CHYBÍ: atas a energy — zatím se místo loga ukazuje název (viz níže).

Web nejdřív zkusí .svg, pak .png. Když nenajde ani jedno, nechá na tom
místě název značky. Nic se tím nerozbije, takže můžeš doplňovat postupně.

JAKÝ FORMÁT
-----------
Nejlepší je SVG — je ostré v jakékoli velikosti a má pár kilobajtů.
Když SVG nemáš, PNG s PRŮHLEDNÝM pozadím a výškou aspoň 120 px.

Logo na bílém obdélníku nepoužívej — v nočním režimu by z pruhu svítily
bílé cedulky.

KDE LOGA VZÍT
-------------
Od obchodního zástupce dané značky, nebo z oficiálních stránek výrobce
v sekci pro partnery. Bývá pod názvem "Media kit", "Brand assets",
"Press" nebo "Ke stažení".

Nejrychlejší je brandfetch.com — napíšeš doménu značky (castrol.com,
thule.com, ks-tools.com, totalenergies.com, elf.com) a dostaneš oficiální
logo v SVG i PNG s průhledným pozadím.

Dál pak seeklogo.com, brandsoftheworld.com nebo brandeps.com. Bývají tam
i starší verze, tak porovnej s tím, co má výrobce na webu dnes.

Když se nic nenajde, napiš obchodnímu zástupci dané značky. Stačí jedna
věta o tom, že připravujete nový web a chcete uvést jejich sortiment —
často pošlou rovnou celý balíček.

Nestahuj loga z vyhledávače obrázků — bývají tam staré verze, rozmazané
výřezy a loga s vypáleným bílým pozadím.

PRÁVNÍ STRÁNKA
--------------
Majitel použití log schválil (24. 9. 2026). Opora: § 10 zákona
o ochranných známkách, vyčerpání práv u originálního zboží uvedeného
na trh v EU/EHP, stanovisko EUIPO.

Podmínka: logo smí označovat zboží, které se skutečně prodává. Nesmí
sloužit jako dekorace ani naznačovat status "oficiálního prodejce".
Na webu je pruh značek u katalogu zboží, což té podmínce odpovídá.

PŘIDÁNÍ DALŠÍ ZNAČKY
--------------------
Dopiš řádek do seznamu ZNACKY v build.py:

    ("Febi", "febi"),

a nahraj sem febi.svg. Tohle už build.py spustit vyžaduje, protože
se mění seznam, ne jen soubory.


POZNÁMKY K JEDNOTLIVÝM LOGŮM
----------------------------
thule.png   Dodaná verze byla bílá na černém (varianta pro tmavé
            pozadí). Převrácena na standardní černou verzi, jinak by
            na světlé dlaždici zmizela.

total.png   Dodaný soubor měl zapečenou šachovnici z webu, odkud
            pochází — nebyl doopravdy průhledný. Odstraněno.
            Je to STOJATÁ varianta loga (glóbus nad textem), takže
            vedle ležatých log působí menší. Kdyby se našla ležatá
            verze, bude v pruhu sedět líp.
            Pozor i na to, že Total se v roce 2021 přejmenoval na
            TotalEnergies a má nové logo — ověřit, které používat.

castrol.png Průhlednost už měl, stačil ořez. Bílý podklad uvnitř
            tahu je součást loga, ten tam patří.

boll.svg    Staženo z hlavičky boll.pl. Tam je bílé (na tmavém pozadí),
            přebarveno na firemní zelenou BOLL (#00A550).

ath-heinl.svg  Staženo z ath-heinl.de. Nápis „ATH-Heinl" byl bílý,
            přebarven na černou, aby byl vidět na světlé dlaždici.

as-pl.png   Staženo z as-pl.com. Jen 186 × 75 px — kdyby se sehnalo SVG
            nebo větší PNG, bude ostřejší.

amtra.png   Staženo z amtra.pl (logo „Grupa Amtra"). SVG na jejich webu
            je výroční varianta „30 lat", proto PNG.

atas, energy  Logo nenalezeno. Nebylo jisté, o kterého výrobce jde
            (atas.cz je ATAS elektromotory Náchod — nejspíš ne). Doplnit
            soubor sem, objeví se samo.
