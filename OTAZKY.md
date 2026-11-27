# Otázky pro majitele GCAR

Seznam věcí, které jsem při předělávce webu nedokázal ověřit. Dokud na ně
nebude odpověď, není na webu žádné tvrzení, které by je předjímalo.

---

## A. Tvrzení, která jsem z webu SMAZAL, protože je nemám ověřená

Napsal jsem je do dřívější verze sám. Nejsou nikde na gcar.cz.
Pokud platí, vrátíme je zpět — a budou to nejsilnější argumenty, které web má.

| # | Tvrzení | Otázka |
|---|---|---|
| A1 | ~~Vlastní rozvoz~~ | **VYŘEŠENO 24. 9. 2026** — vlastní rozvoz, objednávka **do 17:00** = zboží **druhý den**. Kroměříž: okruh cca 20 km (Holešov, Kojetín, Zdounky). Staré Město: okruh cca 30 km (Koryčany, Strážnice, Hluk, Uherský Brod). **Cena 40 Kč s DPH.** Trasy jsou "sporadické, dle zákazníků" — na webu formulováno tak, že za okruhem se dá domluvit. Na homepage je z toho samostatná sekce. |
| A2 | ~~Dojezd~~ | **VYŘEŠENO** — viz A1. |
| A3 | ~~Deadline~~ | **VYŘEŠENO** — do 17:00 na druhý den (ne týž den, to jsem předpokládal špatně). |
| A4 | Autoservis | **PRAVDĚPODOBNĚ VYŘEŠENO** — katalogy (ekatalog.cz, firmy.cz) vedou autoservis, pneuservis i montáže LPG/CNG pod stejným IČO **26946840**, tedy pod GCAR services, s.r.o. Nechat potvrdit. |
| A5 | Autoskla a tažná zařízení | **UZAVŘENO** — tažná zařízení **montujete** (v ceníku servisu, klasická elektroinstalace i check control). **Autoskla se neřeší** — majitel si není jistý, na webu tedy nejsou zmíněná vůbec. Kdyby se to vyjasnilo, dá se doplnit. |
| A6 | „Přezutí a vyvážení pneumatik u nás" | Děláte pneuservis? |
| A10 | ~~„Najdeme díl podle VIN"~~ | **OVĚŘENO** — e-shop má „VIN + ACI katalog" a vyhledávání podle KÓD / TEXT / VOZIDLO. Můžeme to na webu tvrdit. |
| A7 | ~~Podmínky půjčovny~~ | **VYŘEŠENO 24. 9. 2026** — půjčují **jen střešní autoboxy**, auta ne. Čtyři kusy: 2 úzké a 2 široké, všechny cca 230 cm. **400 Kč/týden, 80 Kč/den** při kratším zapůjčení. Telefonická dohoda + **zápůjční smlouva**. O kauci a dokladu totožnosti se nezmínil, tak to na webu není. |
| A8 | Podmínky výprodeje (záruka, trvalá sleva) | Platí u výprodejového zboží standardní záruka? |
| A9 | „Velkoobchod i prodej koncovým zákazníkům" | Prodáváte i běžným lidem z ulice, nebo jen firmám? |

---

## B. Věci, které na webu chybí a měly by tam být

| # | Co | Proč |
|---|---|---|
| B1 | ~~Loga dodavatelských značek~~ | **SCHVÁLENO majitelem 24. 9. 2026** — loga mohou být všechna. Právní opora: § 10 zákona o ochranných známkách (použití známky k označení výrobku), vyčerpání práv u originálního zboží uvedeného na trh v EU/EHP, stanovisko EUIPO k použití známky na webu při nabídce příslušných výrobků. **Podmínka: logo smí označovat skutečně prodávané zboží, ne sloužit jako dekorace ani naznačovat status „oficiálního prodejce".** Na webu je pruh značek u katalogu zboží, což tomu odpovídá. Soubory log patří do `assets/img/znacky/` — viz README v té složce. |
| B8 | **TecDoc** | E-shop běží na databázi TecDoc. To je pro mechanika silný signál (kompletní katalog dílů podle vozu). Na prezentačním webu o tom není ani slovo — může tam být? |
| B9 | ~~Katalogy výrobců~~ | E-shop odkazuje na Mazací plán CASTROL, katalog chemie BOLL, katalog startérů a alternátorů a tažná zařízení. Servisy tyhle PDF používají — patří i na web? **HOTOVO 24. 9. 2026** — Castrol (výběr oleje podle vozu) a BOLL jsou na /sortiment/chemie/, AS-PL (startéry a alternátory) a tažná zařízení na /sortiment/nahradni-dily/. |
| B11 | **ROZBITÝ ODKAZ V E-SHOPU** | Odkaz „TAŽNÁ ZAŘÍZENÍ" v patičce e-shopu vede na `https://eshop.gcar.cz/eshop.gcar.cz/cs/katalog/univerzalni-dily` — má tam zdvojenou doménu, takže nefunguje. Na novém webu je opravená verze bez toho zdvojení, ale **v e-shopu to zůstává rozbité** a stojí za opravu. |
| B10 | **Souhlas s použitím log značek** | Na webu je zatím jen textový výpis značek. Loga bych přidal, ale u některých výrobců je jejich použití vázané na smlouvu s distributorem. Máte to ošetřené? |
| B2 | **Konkrétní čísla o rozvozu** | Viz A1–A3. Tohle je jediná věc, kterou e-shop z internetu nedokáže nabídnout. |
| B3 | ~~Vlastní fotky~~ | **ČÁSTEČNĚ VYŘEŠENO 29. 9. 2026** — z videa vytaženy snímky prodejny, dílny a areálu. Vlastní fotka skladu udělá pro důvěru víc než jakýkoli text. Stocková fotka rozmazaného motoru je horší než žádná. |
| B4 | **Jak dlouho firma existuje, kolik má lidí** | Nic z toho na webu není. |
| B5 | **Kdo je ten „obchodní partner jedné z největších firem na evropském trhu"** | Když to jde napsat jménem, je to desetkrát silnější než anonymní věta. |
| B6 | **Hlavní sklad** | E-shop rozlišuje dostupnost KM / Pobočky / **Hlavní sklad**. Kde je hlavní sklad a co to znamená pro dodací dobu? Na webu o něm není ani slovo. |
| B7 | **Ceny na webu byly zastaralé** | Stahovák pružin ENG NE00016: gcar.cz uváděl 4 846 Kč, e-shop má 2 900,80 Kč bez DPH. Proto na novém webu ceny nejsou vůbec a odkazuje se do e-shopu. |

---

## C. Technické věci k ověření

### Nesrovnalosti mezi gcar.cz a e-shopem

| # | Co | Otázka |
|---|---|---|
| C9 | ~~Dva různé e-maily~~ | **ZODPOVĚZENO 16. 9. 2026** — hlavní je `gcar@gcar.cz`. (`info@gcar.cz` v e-shopu zůstává, na web nedáváme.) |
| C10 | ~~602 721 994 telefon nebo fax?~~ | **ZODPOVĚZENO** — je to **telefon**. Patička e-shopu ho označuje jako fax chybně; stojí za to ji opravit. |
| C11 | ~~Adresa~~ | **ZODPOVĚZENO** — správně je **Hulínská 2351/28E**. Na starém gcar.cz je překlep (298E) — opravit i tam, než se web vypne. |
| C12 | ~~Právní stránky~~ | E-shop má Obchodní podmínky, Reklamační řád, Ochranu osobních údajů a Cookies. Nový prezentační web nemá nic. **HOTOVO 24. 9. 2026** — obchodní podmínky, reklamační řád, ochrana osobních údajů a cookies jsou odkázané z patičky každé stránky. |
| C13 | ~~Fonty z Google~~ | **VYŘEŠENO** — písma se hostují z `/assets/fonts/`, web už nikam ven nesahá. |
| C14 | **Newsletter** | E-shop sbírá e-maily na akční nabídky. Má být přihlášení i na webu? |


| # | Co | Stav |
|---|---|---|
| C0 | **Doménu gcar.cz drží AUTOMOBILA s.r.o., ne GCAR services** | Podle WHOIS je držitelem domény **VIA-AUTOMOBILA / AUTOMOBILA s.r.o.** Je to sesterská firma, nebo starý stav? Právně to znamená, že GCAR svou doménu nedrží a nemůže s ní sám nakládat. Doporučuju převést držitele na GCAR services, s.r.o. |
| C1 | ~~URL vyhledávání~~ | **VYŘEŠENO** — `/cs/hledani/5/-1/{dotaz}`. Vyhledávací pole na webu je napojené. |
| C2 | ~~Ceny s DPH nebo bez?~~ | **ZODPOVĚZENO** — e-shop ukazuje obojí, hlavní cena bez DPH, pod ní s DPH. |
| C3 | **Logo v SVG** | Mám jen PNG 200×65. Na retina displeji je měkké. Potřebuju i inverzní variantu pro tmavé pozadí (teď ji generuju přebarvením pixelů, což není ideální). |
| C4 | **Odkazy na mapy** obou poboček | Na mapy.cz najít pobočku → Sdílet → Vložit na web. Styl `.maps` v CSS je hotový, chybí jen odkazy. |
| C5 | **Kontaktní formulář nikam neodesílá** | Otevře poštovní klienta přes `mailto`. Na ostro potřebuje endpoint (Formspree nebo serverless funkce). Na který e-mail mají poptávky chodit? |
| C6 | ~~Otevírací doba~~ | **ČÁSTEČNĚ** — majitel potvrdil **8:00–17:00**. Portál řidiče má 7:00–17:30 chybně, nechat opravit. **VYŘEŠENO** — Firmy.cz má rozepsáno Po–Pá 8:00–17:00, **So 9:00–10:00**, Ne zavřeno. Na webu upraveno. |
| C7 | **Sociální sítě** | Na současném webu jsou v patičce tři ikony s prázdným odkazem (`href="#"`). Máte Facebook/Instagram, nebo je vypustit? |
| C8a | ~~Texty podstránek — doplněno odborným obsahem~~ | **Pneumatiky, chemie a oleje, ochranné prostředky, akce, výprodej, o nás a půjčovna mají teď plný text.** Je to ale **odborný obsah o oboru**, ne o firmě: jak se čte rozměr pneumatiky, proč u oleje rozhoduje schválení výrobce, co znamenají normy EN u rukavic a obuvi, kdy jsou zimní gumy povinné. **Nic z toho neslibuje, co má GCAR skladem nebo jak rychle to dodá.** Přesto to nechte majitele přečíst — kdyby s něčím nesouhlasil, přepíšeme. |
| C8 | **Původní texty podstránek** | gcar.cz blokuje automatické stahování (robots.txt), takže jsem podstránky nikdy neviděl. Zkopíruj mi prosím text z `/o-nas/`, `/sortiment/*`, `/akce/`, `/vyprodej/`, `/pujcovna/`. |

---

## E. Nové zjištění: firma dělá víc, než co je na webu

> **ZMĚNA KONCEPCE (16. 9. 2026):** GCAR není prodejna dílů se službami navrch —
> je to střecha nad vším: autodíly, autoservis i LPG/CNG. Web je proto
> přestavěný na tři rovnocenné pilíře na první obrazovce a servis i LPG
> mají vlastní stránky **/autoservis/** a **/lpg/**.
>
> **POZOR:** Text těch stránek s autoservisem, pneuservisem
> a montážemi LPG/CNG. Ten text je poskládaný z veřejných katalogů, **ne od
> firmy**. Než web pustíme ven, musí ho majitel přečíst slovo po slovu —
> **Servis klimatizací a 3D geometrie POTVRZENY** — mají je na
> autoserviskromeriz.cz. Stránka /autoservis/ je teď přepsaná podle
> skutečné nabídky servisu (oleje, brzdy, převodovky, pneumatiky a 3D
> geometrie, klimatizace a dezinfekce, sezónní prohlídky).
>
> **VŠE VYŘEŠENO 24. 9. 2026.** Náhradní vozidlo po dobu přestavby se
> nepůjčuje — z webu odstraněno. Splátky na montáž LPG taktéž.
> Na webu už nezůstalo žádné neověřené tvrzení o službách.

Z veřejných katalogů (firmy.cz, ekatalog.cz, zivefirmy.cz) vychází, že pod
IČO **26946840** běží toho podstatně víc, než co gcar.cz zmiňuje. Ověřit
u majitele a rozhodnout, co z toho na web patří.

| # | Co | Otázka |
|---|---|---|
| E1 | **Montáže LPG a CNG — UŽ JE NA WEBU, POTVRDIT TEXT** | Samostatný web **lpg-kromeriz.cz**, montáže, přestavby, revize, servis a diagnostika LPG/CNG, LPG na splátky, roční revize, výměny nádrží, náhradní vozidlo po dobu montáže. Na gcar.cz o tom není ani slovo. Má to tam být, nebo to má zůstat oddělené? |
| E2 | ~~Pneuservis, klimatizace, geometrie~~ | **POTVRZENO z autoserviskromeriz.cz** — mají pneumatiky a 3D geometrii, klimatizaci a dezinfekci, opravy převodovek, brzdy, výměny oleje, sezónní prohlídky. |
| E3 | **Pevná linka 573 334 052** | Na webu není. Má tam být? |
| E4 | **Firma vznikla v roce 2004** | Na webu bylo teď „Od roku 2004" — potvrdit, ať tam nemáme špatný rok. |
| E5 | **Jednatel Vladimír Hauk** | Je to majitel, se kterým se řeší tento web? |
| E9 | ~~Ceník servisních prací~~ | **VYŘEŠENO** — na gcar.cz ceník **nekopírujeme** (číslo na dvou místech časem lhát začne, viz zastaralé ceny na starém webu). Na /autoservis/ je výrazný odkaz na ceník servisu. |
| E10 | **Ceník obsahuje víc, než co je v nabídce** | Z ceníku vyplynuly služby, které v seznamu na webu servisu chybí: karosářské a elektrikářské práce, zjištění závady, montáž tažného zařízení, plnění klimatizace R134A i R1234YF, čištění ozonem, zjištění úniku vodíkovou metodou. Doplnil jsem je na /autoservis/ — potvrdit, že je děláte pořád. |
| E8 | **Mají se weby sloučit?** | Teď jsou tři: gcar.cz, autoserviskromeriz.cz, lpg-kromeriz.cz. gcar.cz na zbylé dva odkazuje. Má to tak zůstat, nebo mají obsah těch dvou postupně přejít pod gcar.cz a domény se jen přesměrovat? Tři weby znamenají trojí údržbu a rozdrobené pozice ve vyhledávání. |
| E6 | ~~Adresa ve Starém Městě~~ | **POTVRZENO** — **Brněnská 1395**. Údaj „Za Špicí 1798" na ekatalog.cz je špatně, nechat opravit. |
| E7 | **Záznamy na Firmy.cz** | Firma tam má **několik samostatných zápisů** („GCAR services", „LPG - GCAR", „Prodej náhradních dílů - GCAR", „GCAR"), každý s jinými údaji a jinou otevírací dobou. Stojí za to je pročistit — pro místní vyhledávání to má větší dopad než půlka webu. |

---

## D. Co jsem z původního webu vyhodil schválně

| # | Co | Proč |
|---|---|---|
| D1 | Sekce **„Proč s námi? 01–04"** | Čtyři obecné fráze bez jediného konkrétního údaje. Nikoho nepřesvědčí. Nahradit fakty z bodů A1–A3 a B1–B4. |
| D2 | `© 2020` v patičce | Působí jako opuštěný web. Teď se doplňuje automaticky. |
| D3 | Ikony sociálních sítí vedoucí na `#` | Viz C7. |


---

## F. Doména a nasazení — co víme z WHOIS (16. 9. 2026)

| Údaj | Hodnota |
|---|---|
| Registrována od | 7. 10. 2000 |
| Expirace | 9. 10. 2028 |
| **Držitel** | **AUTOMOBILA s.r.o.** — ne GCAR services! Viz C0 |
| Registrátor | INTERNET CZ, a.s. (Forpsi) |
| Jmenné servery | ns.forpsi.cz / .it / .net |
| Technický kontakt | **ViaMedia s.r.o.** — sem se žádá o změnu DNS |
| DNSSEC | **zapnutý** (klíč RSA/SHA-512) |
| Poslední změna | 18. 9. 2020 |

### Postup nasazení — a jedna věc, která se nesmí udělat

**NIKDY neměnit jmenné servery na Vercel.** Doména má zapnutý DNSSEC. Kdyby
se NS přehodily a DS záznam zůstal v registru, doména přestane fungovat
úplně — web, **e-mail i eshop.gcar.cz**. Servery ji budou aktivně odmítat,
ne jen „nenačítat".

Správný postup je u Forpsi změnit **jen dva záznamy v existující zóně**:

1. `A` záznam pro `gcar.cz` (@) → IP, kterou zobrazí Vercel
2. `CNAME` pro `www` → adresa, kterou zobrazí Vercel
3. **MX záznamy nechat beze změny** (jinak přestane chodit pošta)
4. **Záznam pro `eshop` nechat beze změny** (jinak spadne e-shop)

Zóna zůstane stejná, DNSSEC zůstane platný.

### Co je potřeba sehnat
- Přístup do Forpsi, nebo kontakt na ViaMedia s.r.o., aby ty dva záznamy změnili
- Rozhodnutí: běžet na Vercelu (pak výše uvedené), nebo nahrát web na stávající hosting přes FTP (pak se DNS nemění vůbec)


---

## H. Přání do budoucna

| # | Co | Poznámka |
|---|---|---|
| H1 | **Kalendář obsazenosti půjčovny** | Majitel to zmínil sám: chtěl by u půjčovny vidět, které termíny jsou volné. Jde to udělat, ale potřebuje to někde držet data — buď jednoduchý sdílený kalendář, nebo malou aplikaci. Není to práce na statický web. Stojí za samostatnou domluvu. |

---

## G. Co na webu ještě chybí k "hotovo" (stav 16. 9. 2026)

### Hotovo
- [x] Strukturovaná data (JSON-LD) — Google uvidí adresu, otevírací dobu a telefon obou poboček
- [x] Náhledový obrázek pro sdílení na sítích (1200×630)
- [x] Vlastní hostování písem, žádný Google Fonts
- [x] Responzivní layout, mobilní menu, lišta pro volání
- [x] Cache-busting, sitemap.xml, robots.txt, chybová stránka 404
- [x] Živý stav otevírací doby

### Chybí a čeká na podklady
- [x] ~~Fotky~~ — 5 snímků vytaženo z firemního videa (viz níže). Lepší fotoaparát by pomohl, ale tohle je vlastní a pravdivé.
- [ ] **Logo ve vektoru** (SVG) + inverzní varianta od grafika
- [ ] **Mapy** obou poboček
- [x] ~~Texty podstránek~~ — napsané, ale jako odborný obsah o oboru (viz C8a). Původní znění z gcar.cz stále nemám.
- [x] ~~Čísla o rozvozu~~ — doplněno
- [ ] **Soubory log značek** — 27. 11. 2026 pruh rozšířen na 11 značek, 9 log nahráno. Chybí **ATAS** a **Energy** (který výrobce to přesně je?)
- [ ] **Odkazy na obchodní podmínky a ochranu osobních údajů**
- [ ] **Sociální sítě** — existují účty?

### Chybí a je to rozhodnutí, ne podklad
- [ ] **Měření návštěvnosti.** Bez něj se nedozvíte, jestli nový web funguje líp než starý. Doporučuju Plausible nebo Simple Analytics — na rozdíl od Google Analytics nesbírají osobní údaje, takže nepotřebují cookie lištu. Google Analytics by znamenal souhlas s cookies a otravné okno pro každého návštěvníka.
- [ ] **Google Search Console** — po nasazení zaregistrovat a poslat sitemap.xml
- [ ] **Firemní profil na Googlu** — vyplněný profil má na to, kolik lidí firmu najde, větší vliv než většina změn na webu
- [ ] **Kontaktní formulář zatím nikam neodesílá** (otevře poštovního klienta) — potřebuje endpoint


---

## I. Video a fotky (29. 9. 2026)

David dodal firemní video `video-gcar.m4v` (1920×1080, 50 s, 14,3 MB).

**Co se s ním stalo**
- Překódováno na `.mp4` H.264, 1280×720, 7,8 MB. Původní `.m4v` půlka
  prohlížečů nepřehraje, a adresa na starém webu po přesměrování domény
  zanikne.
- Na homepage je sekce „Podívejte se k nám", hned pod třemi pilíři.
  Video se **stahuje až po kliknutí** — jinak by si každý návštěvník
  stáhl 7,8 MB, i kdyby ho nepustil.
- Přehrávač startuje **ztlumený**, ovládání je vidět, takže si zvuk
  může kdokoli zapnout.

**POZOR — ve videu JE zvuk.** David tvrdil, že ne. Měření ukazuje
průměrnou hlasitost −15 dB se špičkami na 0 dB a rovnoměrné rozložení
frekvencí, což odpovídá podkresové hudbě, ne hluku z jízdy.
Je potřeba si poslechnout a rozhodnout:
- když je to hudba, kterou firma smí používat → nechat, případně
  spouštět nahlas
- když ne → zvukovou stopu odstranit (ušetří ~1 MB)

**Fotky z videa** — vytaženy v 1400 px z předlohy v 1080p:

| soubor | co je na něm | kde je použitý |
|---|---|---|
| `prodejna-zvenku.jpg` | areál s cedulí AUTODÍLY / GCAR | /o-nas/ |
| `prodejna.jpg` | prodejna zevnitř, regály, pult | /o-nas/ |
| `dilna.jpg` | dílna se zvedáky a vozem | /o-nas/, /autoservis/ |
| `oleje.jpg` | regály s oleji a chemií | /sortiment/chemie/ |
| `prijezd.jpg` | příjezd od hlavní silnice | zatím nepoužitý |
| `poster.jpg` | plakát k videu | sekce s videem |

Jsou to snímky z pohybující se kamery, takže nejsou tak ostré jako
fotky z fotoaparátu. Pro web ale stačí a hlavně jsou vlastní a pravdivé.
Až vzniknou pořádné fotky, stačí soubory nahradit — názvy zůstanou.

---

## G. Nový vzhled (22. 11. 2026) — co se NEZMĚNILO, i když poznámky říkají jinak

Vzhled webu byl přepsán podle návrhu A (tmavý, průmyslový, úzké nadpisy).
**Texty, odkazy ani pořadí sekcí se nezměnily** — web zůstal přesně takový,
jaký schválil majitel. Při té příležitosti vyšly najevo dvě místa, kde se
web liší od poznámek majitele z 1. 10. 2026:

| # | Co | Stav |
|---|---|---|
| G1 | Úvodní text na homepage zmiňuje **„autoskel"** | V poznámkách majitele je text „…včetně pneumatik a autodoplňků" bez autoskel. Autoskla se navíc neřeší (A5). Nechat, nebo vyškrtnout? Je to jedno slovo v `HOME` v `build.py`. |
| G2 | Sekce **„Katalogy v e-shopu"** na homepage zůstala | Poznámky majitele ji označují jako „pryč". Pozor: návod na /sortiment/vybaveni-servisu/ na ni odkazuje („Na úvodní stránce v části Katalogy v e-shopu…") — kdyby se sekce smazala, musí se přepsat i ten návod. |

Do vzhledu přibyly jen tři ryze dekorativní prvky z návrhu: číslování pilířů
(01, 02, 03), velký obrysový nápis „1997" v sekci „Kdo jsme" a červená dlaždice
„LPG" u třetího pilíře. Žádný z nich nenese novou informaci.
