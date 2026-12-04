# CLAUDE.md – pravidla projektu

# Ekonomické hry antigravity

## LOGA SÉRIE: AKTUÁLNÍ LOGA JSOU V `loga/aktualni/` — Ondřej 4. 12. 2026

Když Ondřej chce „aktuální loga“ (náhled, střih, kanál), ber je jen odtud. Které logo kam a jak ho použít:
`loga/README.md`; rozměry a barvy: `loga/aktualni/loga.json`; v Remotionu modul
`ekonomicke-hry-remotion/src/loga/aktualniLoga.ts` (načte PNG přímo z `loga/aktualni/`, nic se nekopíruje do `public/`).
- `the_economic_games_logo.png` celá série (tři medaile a nápis), `the_economic_games_znacka.png` jen tři medaile,
  `european_…`, `american_…` a `global_economic_games_logo.png` loga lig. PNG s průhledným pozadím a tmavým nápisem
  (patří na světlou plochu; verze pro tmavé pozadí zatím není).
- Starší loga (žluté hvězdy se šipkou z 5. 11. 2026 i jejich kopie v nástroji náhledů `vzory/`, podklady ze 4. 11.,
  `public/brand/eeg_logo_hq.png`) jsou nahrazená a pro novou práci se nepoužívají. Nová verze loga: dosavadní jdou
  do `loga/archiv/<datum>/`, postup v `loga/README.md`.

## DABING EPIZODY DO DALŠÍHO JAZYKA: SKILL `dabing` A NÁSTROJ `scripts/dabing.py` — Ondřej 4. 12. 2026

Ondřej: „abych já napsal, že teď chci udělat dabing pro Rumunsko, a udělá se. Hned modely budou vědět, co dělat.“
Na takovou větu (i jen se zemí) se řídí skill `.claude/skills/dabing/SKILL.md`; lidský návod `dabing/README.md`.
- Vzniká zvuková stopa celé epizody pro YouTube. Obraz se nemění. Klon hlasu mluví větu po větě v časech
  anglického hlasu, pod ním je stejná hudba a efekty a stopa je přesně stejně dlouhá jako video.
- Dva příkazy: `py -X utf8 scripts/dabing.py zacni --jazyk ro`, mezi nimi nezávislá kontrola překladu subagenty
  Claude Opus, pak `… dokonci --jazyk ro`.
  - `zacni`: překlad Gemini 4 Neon a strojová kontrola.
  - `dokonci`: hlas, posazení vět, zkrácení vět, které se nevejdou, stopa a ukázka do telefonu.
- Stopa se renderuje v režimu jen zvuk (`REMOTION_JEN_ZVUK=1`, `REMOTION_HLAS=<jazyk>` v částech střihu). Celá
  epizoda za asi 40 minut místo 7½ hodiny a zvuk bit po bitu stejný jako z plného renderu.
- Stopa a nahrané anglické video musí být ze stejné verze střihu. Stopa přebírá časovou osu videa (mezery na
  spojích dílů, v 1. epizodě 25 spojů, 1,41 s) a nepouští se při běžícím renderu.
- Česká stopa celé první epizody hotová 4. 12. 2026 (`D:/EkonomickeHry/epizoda_1_mzdy/dabing/cs/`).
- Popis epizody `dabing/epizody/<epizoda>.json`, jazyky `dabing/jazyky.json`, slovníčky `dabing/glosare/`.

## KARTU INDIKÁTORU VEDE GEMINI 4 NEON, CLAUDE JEN PŘEDÁVÁ — Ondřej 2. 12. 2026 (platí, dokud to nezmění)

Ondřej: „jakmile se spustí skill pro tvorbu karty indikátorů, tak to bude dělat Gemini 4 Neon a rychle… Nebude se tam
zbytečně nic přepočítávat, protože na webu se to taky nedělalo… ta karta indikátorů byla vytvořená dobře.“ Na webu
ji dělat nechce jen proto, že by tam musel přenášet kontext, který je tady.
- Kdykoli se staví nebo upravuje karta indikátoru (postup `indicator-card-builder-SKILL-v6.0.md`, kterákoli liga
  a epizoda), rozhovor s Ondřejem vede **Gemini 4 Neon na úrovni high** přes Antigravity, ne Claude. Nástroj:
  `10_documents/active/2026-12-01_americka_karta_pro_gemini/rozhovor_s_gemini.py` (pro jinou kartu se zkopíruje
  do nové složky se svými podklady; strop zprávy 165 tisíc znaků, jméno autora ani pořadu do služby nejde).
- Claude **předává Ondřejova slova doslova** a Gemininy odpovědi ukazuje **celé**, nic nepřepisuje ani nezkracuje.
  Do Ondřejových zpráv nepřidává vlastní výpočty, návrhy ani rozbory; Gemini nehledá na webu, pokud o to někdo
  výslovně nepožádá. Pod odpověď Claude připíše nejvýš krátké upozornění, když nějaký fakt zjevně nesedí.
- Claude **nic nepočítá**, dokud o to Gemini v postupu výslovně nepožádá (předávka kroku 4) — jako na webu.
  Kontrola karty (`validate_indicator_card.py`) až na konci, v kroku 7.

## SCÉNÁŘE REGIONŮ: FAKTICKOU VERZI, ČTIVOU VERZI I DIVÁCKÝ FILTR DĚLÁ GEMINI 4 CARBON PŘES ANTIGRAVITY, KARTY CLAUDE OPUS, KONTROLU PODSTATNOSTI CLAUDE FABLE — Ondřej 30. 11. 2026 (dřív 26. 11., 31. 10. a 17. 11. 2026)

**Stav 30. 11. 2026 večer (Ondřej po zkoušce na Západní Evropě: „perfektní… vyzkoušíme to“; nový postup se zkouší na
Západní Evropě, ostatní regiony čekají na jeho čtení):** Ondřejovi ve scénářích chyběly nejdůležitější příčiny
(„u Irska… se opomenuly velké firmy jako Google, Apple, Pfizer… a jsou tam nepodstatné věci“). Zkouška
(`10_documents/active/2026-11-30_brana_podstatnosti/ZKOUSKA_ZAPADNI_EVROPA.md`) to potvrdila: z 20 odstavců zaznělo
to, co ekonomové řadí na první místo, jako hlavní věc v osmi, a většinu chybějících věcí projekt znal, jen se ztratily
cestou do hlasu. Co se tím mění:
- **Dělba práce a modely (Ondřej 30. 11. 2026):** karty zemí (analýzu) píše Claude Opus 5.5. Kontrolu podstatnosti dělá
  Claude Fable 5.2: porovná karty a scénář s nezávislou rešerší toho, co o zemi říkají ekonomové a co si myslí lidé
  (návrh skillu `05_epizode_packs/_skills/kontrola-podstatnosti-SKILL-v0.1.md`). Faktickou verzi, čtivou verzi i divácký
  filtr dělá Gemini 4 Carbon přes Antigravity (úroveň uvažování high; vyšší Antigravity pro tento model nenabízí).
  Gemini 4 Neon jako pisatel faktické verze tím končí.
- **Tři kroky scénáře běží odsud:** faktická verze nástrojem `…/output/analyza_v2/scenare/_psani_gemini/pis_region.py`,
  čtivá verze a divácký filtr nástrojem `tri_kroky.py` ve stejné složce (skilly
  `ekonomicke-hry-ctiva-verze-SKILL-v3.12.md` a `ekonomicke-hry-divacky-filtr-SKILL-v1.2.md`). Řádky pro obraz se před
  kroky 2 a 3 oddělí a po nich vrátí, takže je model nemůže poškodit.
- **Odstavec nejdřív říká, čím země žila** (hlavní věc z karty, pole `voice_core`: i se známými jmény a s jedním
  údajem o velikosti). Rozdíl proti zemi před sebou zůstává, s váhou z karty: naplno, půlvětou, nebo jen místo
  (Ondřej: „vysvětlit to půl větou by asi stačilo… musí se to udělat chytře, protože nechci, aby to zas bylo nějak
  fádní“).
- **Co je podstatné, se posuzuje jinak:** skutečná příčina má přednost před představou lidí; známé firmy zaznívají
  jako příklady skupiny a skupina se posuzuje podle podílu na výplatách, vytvořené hodnotě a daních, ne podle počtu
  zaměstnanců jedné firmy; rozšířená představa lidí se vyvrací, neškrtá („klidně ať se ty věci vyvrací, to je právě
  zajímavé“), a smí jich být víc (nejvýš dvě položky na jeden krok); hlavní věc odstavce se neopravuje škrtem.
- **Úspory délky:** úvod kola je v regionech 2 až 6 jedna krátká věta (věta, která od 27. 11. připomínala lekci
  o výkonu, v nich už není); žádné mechanické zlomky u malých oborů; co zaznělo v kolech, se v cíli nevypráví znovu.
  **Faktická verze smí zůstat plná, krátí až čtivá verze** (Ondřej 30. 11. 2026 večer: „to zkracování by mohlo přijít
  až ve čtivé verzi a diváckém filtru“): čtivá verze vybírá z faktické verze na cílovou délku podle pevného pořadí
  škrtů a vypisuje, co odešlo; divácký filtr délku drží (skill čtivé verze 3.12 oddíl 7, nástroj `tri_kroky.py`).
  **Cílová délka od 1. 12. 2026: region s pěti zeměmi asi 2 300 slov, 15 až 16 minut** (3 země 1 500 slov, 6 zemí
  2 700). Krátká verze na 12 až 14 minut byla podle Ondřeje „strašně chladné… takové akademické“ a chyběl mu
  „rozsudek“, jestli to země udělaly dobře nebo špatně; limit proto povolil, „aby to bylo mnohem víc barvitější,
  emocionálnější“, se storytellingem.
- **Příběh a soud (Ondřej 1. 12. 2026, zkouší se na Západní Evropě):** odstavec země je malý příběh, ne výčet;
  barvité detaily mají při krácení přednost před výčty a čísly; karta země nese ke každému zastavení jednu větu soudu
  složenou z toho, co analýza dokládá (pole `voice_core.verdict_line`: dobrý tah, chyba, volba s cenou, dědictví,
  jízda proti zemím s podobným startem), a čtivá verze ji říká vlastními slovy, nejvýš jednou v odstavci a ne silněji.
  Šablona „naplnila očekávání“ zůstává zakázaná (skill čtivé verze 3.12, oddíl 2C).
- **Noční běh 1. 12. 2026 (hotovo, čeká na Ondřejovo čtení):** stejným řetězem jsou hotové Balkán (nové karty, první
  region epizody), Pobaltí, Jižní Evropa a Skandinávie s Beneluxem: karty ověřené u zdrojů, faktická verze, čtivá
  verze, divácký filtr a po každém přepisu kontrola faktů jiným modelem. Čtivé verze vznikly se zvláštním pokynem
  **„vyprávění“** (soubor `pokyn_pro_ctivou.txt` ve složce běhu, nástroj `tri_kroky.py` ho přidá k zadání: odstavec
  země jako scéna s barvitým detailem z karty, z dvojice druhá věc a představa lidí nejvýš jedna, málo čísel, soud).
  Západní Evropa je k porovnání ve dvou podobách („vyprávění“ a „úplná varianta“). **Pokyn není ve skillu čtivé verze,
  dokud ho Ondřej neschválí.** Karta země nově nese i barvitý detail (`voice_core.color`) a sportovní příběh
  (`thesis.race_story`). Stav, čísla a otevřené otázky: `PREKLADOVY_MUSTEK.md` a
  `10_documents/active/2026-12-01_nocni_beh_ctyri_regiony/STAV.md`.
- **Doba kola (Ondřej 1. 12. 2026 při ručním krácení Balkánu: „u produktivity do roku 1996 se… objevují údaje…
  k roku 2024… Tam není žádná kontrola?“):** v prvním kole (start 1996) nezazní rok po startu, „v cílovém roce“
  ani dnešní údaj o zemi (prosté srovnání „tehdy levnější než dnes“ smí); slavná věc z dneška smí zaznít jen tím,
  co platilo už tehdy, a dnešní číslo patří do obrazu s rokem nebo do cíle. Totéž platí pro pole karty, která jdou do hlasu (hlavní věc, barva, soud, rozdíl proti
  sousedovi). Hlídají to `scripts/kontrola_karty_zeme_v2.py` a `scripts/kontrola_scenare_v2.py` (nález). Opravy
  karet a sedmi vět čtivých verzí: `10_documents/active/2026-12-01_doba_kola/`.
- **Západní Evropu Ondřej přečetl (2. 12. 2026 večer: „to už je fakt hodně slušné. A těch chyb tam fakt není
  mnoho“).** Systémová oprava: **poslední region epizody nemá závěr regionu** („U posledního regionu bych závěr už
  nedával, protože se tam dost prozradí, jak to nakonec dopadlo. Pak se řekne, že teď jdeme na velké finále.“): po
  vítězi regionu jedna věta a rovnou velké finále, které poprvé ukáže konečnou tabuli. Zapsáno ve skillu hlasu 0.3,
  ve skillu velkého finále a v nástroji `novy_postup.py`. **Velké finále má od 2. 12. 2026 večer Ondřejovu stavbu**
  (po přečtení první verze: „To, jak máš pojmenované ty odstavce, to bych úplně změnil“; skill velkého finále,
  oddíl 3A): **Přepočet výsledku na body** (vždy první, ještě před tabulí: jen proč se přepočítává a krátce jak),
  **Konečné pořadí disciplíny** (jeden odstavec od 27. místa k vítězi, jen sportovní výkon: vždy tři nejhorší, kdo
  během kol hodně stoupal nebo se propadal, těsné skupinky a dvojice, celá první desítka a nakonec první tři; „tam už
  vůbec do toho nemíchej tu ekonomickou analýzu“), **Týmy** a **Konec a pozvánka** (obojí přijaté). Před první
  trojicí se předává první sada medailí (bronz, stříbro a zlato jménem, aby hlas ladil s grafikou) a vítěz je
  zároveň prvním držitelem žlutého trikotu (Ondřej týž večer: „To bude takové slavnostnější“). Do finále nepatří
  tipy z úvodu, „proč“, kdo vyhrál jaký region, medaile v samostatných odstavcích a křeslo lídra. Souboj přes
  hranice posledního regionu do finále nejde, protože je to rozbor. Složka
  `10_documents/active/2026-12-02_velke_finale/` (`velke_finale.py`, soubor ke čtení
  `VELKE_FINALE_novy_hlas_vedle_sebe.md`). Stav a otevřené otázky: `PREKLADOVY_MUSTEK.md`.
- **Balkán Ondřej přečetl (v noci na 3. 12. 2026: „už je to takové, že řešíme jenom takové drobnější věci, a fakt
  dost zabral včerejší nový skill. Je to obrovský rozdíl“) a chce z každé výtky opravu skillu, „aby se to příště
  nestávalo“; mezitím se už mohou vydávat videa.** Nová pravidla jsou ve skillu hlasu 0.3 a v `novy_postup.py`:
  - role z úvodu se v kolech říká v přítomném čase („Řecko, které patří spíše k outsiderům závodu“) a odkaz na to, co se čekalo, smí jen cíl;
  - krize a zákon dostanou rok;
  - co jde proti intuici, se vysvětlí v hlase;
  - představa lidí se vyvrací odpovědí na tutéž otázku a stejná představa zazní v epizodě jednou;
  - daně se srovnávají se zeměmi s podobnou výplatou a při malém rozdílu se řekne i to, co za ně lidé dostanou;
  - lekce o produktivitě stojí za druhou zemí prvního regionu a bere příklad z jeho zemí;
  - **závěr regionu zasadí do průběžné tabule každou zemi regionu** (Ondřej nad Skandinávií a Beneluxem);
  - nevyřízená pochybnost pisatele zastaví krok `kontrola`.

  Pobaltí, Západní Evropa, velké finále a Skandinávie a Benelux (kola z Ondřejova ručního přepisu, nový závěr) jsou schválené. Spolu s opraveným Balkánem šly do nočního střihu. **Jižní Evropu Ondřej přečetl 3. 12. 2026 večer** („jinak to je asi dobré“) se třemi výtkami k větám, které vyzní jinak, než mají („Chybí tam část věty, zkrátka“): Portugalsko „jenže převážila brzda“, Španělsko „rychleji, než rostla hodnota práce“ (vyčetl z toho, že mzdy rostly rychleji než produktivita), Itálie „přitom“ místo „ale“. Opraveno; příčiny jsou zapsané ve skillu hlasu 0.3 (oddíly 4, 5 a 10) a v `novy_postup.py` (pole `LOGIKA` bez hotového štítku „převážila“, spojka musí sedět na vztah vět, vynechává se celá věc, ne kus věty, čtení se ptá, jestli věta řekne celou myšlenku). Čisté texty všech regionů a finále k editu a současný úvod: `10_documents/active/2026-12-03_texty_k_editu/`. Stav: `PREKLADOVY_MUSTEK.md`.
- **Střední Evropu novým postupem Ondřej přečetl (2. 12. 2026: „je to fakt veliký pokrok. Je to mnohem
  pochopitelnější, srozumitelnější“), se dvěma výtkami; obě jsou zapracované ve skillu hlasu 0.3, v nástroji
  a v textech všech regionů kromě přijatého Pobaltí.** (1) **Úvod kola i cíle je mimo první region epizody jedna
  věta:** řekne, které kolo začíná, nic nevysvětluje a nic neprozrazuje („O čem to kolo je, by mělo být dobře
  vysvětleno už v úvodu a u prvního regionu. Navíc dost často se tam zbytečně spoilovalo, takže tam stačí fakt
  jenom jedna věta, že státy vstupují do dalšího kola nebo tak“). První region dál říká, co kolo měří, ale
  neprozrazuje, jak dopadne. Strojová kontrola (`novy_postup.py kontrola`) hlásí delší úvod jako nález. Pravidlo
  platilo už od 30. 11. a do nového postupu se nepřeneslo; druhý průchod porovnání starších skillů s novým
  postupem je v `10_documents/active/2026-12-02_nocni_beh_novy_postup/POROVNANI_PRAVIDEL_druhy_pruchod.md`.
  (2) **Představa lidí, ze které část platí a část ne, zazní celá a hned po ní rovnou, co neplatí a co ano**
  (bez razítka „sedí napůl“, které je od 21. 11. zakázaný obrat): u Česka ve druhém kole odstavec nejdřív
  „vyvrátil“ řeči o montovnách a na konci řekl, že české firmy zůstávají dodavateli na nižších patrech výroby,
  „což jsou, jinými slovy, montovny“. Výtka pisateli říká logiku, ne hotové věty, a po opravě se odstavec čte
  celý. **Z druhého průchodu porovnání:** hlavní věc z karty země musí v odstavci zaznít (v Západní Evropě
  chyběla u Německa ve druhém kole a u Irska v cíli; doplněno) a krok `kontrola` na její chybění upozorňuje. **K obrazu (zkouška, ne pravidlo):** řádky pro obraz Ondřejovi v novém postupu
  nechybí; ve střihu mu vadí přehlcení čísly v panelu vpravo dole („místo toho, aby byly assety v panoramatické
  mapě, tak se to dost často spláchlo tou dolní kolonkou“) a chce zkusit, aby se o jiné zemi, než o které je
  scéna, mluvilo nad obrázkem Evropy z výšky s předměty na mapě („u thumbnailu to funguje docela dobře“). Stav
  a otevřená otázka (úvody Pobaltí): `PREKLADOVY_MUSTEK.md`.
- **Všechny regiony novým postupem hlasu (noční běh 2. 12. 2026; hotovo, čeká na Ondřejovo čtení).** Ondřej
  1. 12. 2026 před půlnocí po přečtení cíle Pobaltí: „toto je už super. Neměnil bych to a kdyby se takto tvořily
  všechny regiony, tak jsem spokojený“; požádal o všechny regiony kromě Pobaltí a tří kol Skandinávie a Beneluxu
  (tam jen cíl). Hotové jsou Balkán (první region, s lekcí o produktivitě), Střední Evropa (karty předtím
  doplněné pro hlas a ověřené u zdrojů), Jižní Evropa, Západní Evropa a cíl Skandinávie a Beneluxu: zadání
  odstavců a psaní Gemini 4 Neon, čtení a výtky koordinující sezení, nezávislá kontrola faktů Claude Opus 5.5,
  strojová kontrola. Soubory ke čtení: `10_documents/active/2026-12-01_zlaty_vzor/<REGION>_novy_hlas_neon_vedle_sebe.md`.
  **Čtivá verze a divácký filtr se pro hlas nepoužívají** (nový postup je nahrazuje; devět věcí, které měly
  navíc, je doplněných ve skillu hlasu 0.3 a v nástroji). Strojová kontrola už nehlásí ceny jako důvod pořadí
  jako nález (jen upozorní, když zazní u víc než poloviny zemí regionu). Celý řetěz regionu pouští
  `10_documents/active/2026-12-02_nocni_beh_novy_postup/beh_regionu.py`. Otevřené: řádky pro obraz nový postup
  nevyrábí (úkol před střihem); jestli má rozdíl proti zemi před sebou zaznít u každé země (26. a 30. 11. rozhodl,
  že ano; v přijatém Pobaltí a v jeho přepisech u každé země není). Stav a čísla: `PREKLADOVY_MUSTEK.md`
  a `10_documents/active/2026-12-02_nocni_beh_novy_postup/STAV.md`.
- **Pobaltí novým postupem Ondřej přijal (1. 12. 2026 večer: „musím říct, že toto už se povedlo… fakt přijde jako
  dobré zlepšení“).** Jak hlas vzniká: zadání odstavce z karty země a dat ligy (dramaturg Gemini 4 Neon; podklady
  nesou i seznam tvrzení, která analýza zakazuje) → psaní od nuly (Gemini 4 Neon; Ondřej: „přirozenější než ten
  Carbon“, levnější a rychlejší) → Claude text přečte Ondřejovýma očima a vadné odstavce vrátí pisateli s konkrétní
  výtkou (`oprava_odstavcu.py`) → nezávislá kontrola faktů modelem, který text nepsal (nález je jen nepravda,
  oprava škrt nebo jednodušší pravdivá věta) → strojová kontrola (`novy_postup.py kontrola`). Slepý posluchač při
  seřízení neprošel (shoda s Ondřejem 5 z 12) a o odeslání nerozhoduje. Z Ondřejových drobností: neznámé slovo
  vysvětlit („nevím, co to jsou kolchozy“), u dobrého výkonu nadšení a živější úvod kola, u daní říct, co za ně
  lidé dostávají (karta země: `judgment.what_state_returns`; zatím ho mají jen karty Pobaltí), konkrétní podniky
  smí dořešit obraz (logo, cedule města). **Cíl regionu se píše stejně** (kroky `podklady-cil`, `brief-cil`,
  `pis-cil`; modul „Cíl“ ve skillu 0.3); vzor od Ondřeje pro cíl zatím není, jeho opravy cíle Pobaltí jím budou.
  Starší kroky a skilly se nemění. Stav a další krok: `PREKLADOVY_MUSTEK.md`.
- **V cíli se říká, co o výsledku rozhodlo, podle velikosti (Ondřej 1. 12. 2026 pozdě večer nad cílem Pobaltí).**
  K Estonsku: „hlavní příčinou toho, proč je Estonsko za Litvou, je i to, že je v Estonsku mnohem dráž. V čisté mzdě
  bez parity kupní síly by klidně mohlo vyhrát. Navíc daně nehrají takovou roli… špatné vyhodnocení příčiny
  výsledku.“ Chybu vyrobilo pravidlo z 21. 11. 2026 „výplata, eura ani ceny nejsou důvod pořadí“ (skill Kontrola
  váhy důvodů, zkouška A): text hledal důvod v kolech a vydával za něj rozdíl jednoho eura ze sta v daních.
  **Ceny zakázaný důvod nejsou** (Ondřej týž večer: „rozhodně jsem nechtěl, aby se to zakázalo, protože jsou prostě
  případy, kde to hraje zásadní roli, jako to Estonsko“; vadilo by mu jen, kdyby se u každé země říkalo, jak velký
  rozdíl dělá cenová hladina). Zákaz z nich udělal Claude 21. 11.: Ondřej tehdy řekl jen to, že „vyšší výplata“
  není důvod a že ceny patří k penězům na začátek odstavce; ve Střední Evropě, kde zákaz vznikl, je pořadí podle
  eur stejné jako podle kupní síly, a tak tam nevadil. **Platí:** ceny patří do věty o penězích; jako důvod výsledku
  se říkají naplno tam, kde rozhodují, hlavně když je pořadí dvojice podle eur opačné než podle toho, co si lidé
  koupí; rozdíl v kole pod asi tři procenta se za důvod výsledku nevydává; karta země ceny nezakazuje. Velikost
  rozdílů (peněženka: eura a ceny; závod: tři kola) počítá `novy_postup.py` do podkladů cíle.
  Z téhož čtení: fakt ze života země do hlasu jen s tím, co znamená („chybí kontext, proč Lotyšsku pomohlo nebo
  uškodilo to, že lidé odcházeli“). **Souboj přes hranice regionu zazní** („ty přeshraniční rozdíly jsou velmi
  zajímavé. Jen si to protiřečilo“): říká, v čem si jedna země vedla lépe, podle největšího dílu z rozkladu dvojice
  (počítá nástroj), ne podle startu, který mezitím smazal růst. Litva a Rumunsko: Rumunsko rostlo rychleji a Litvu
  skoro dohnalo; rozdíl dnes dělá hlavně to, že litevské firmy dávají zaměstnancům 58 a rumunské 48 eur ze sta,
  která vytvoří. Zapsáno ve skillu hlasu 0.3 (modul cíle), ve skillu Kontrola váhy důvodů (zkouška A, i s tím, jak
  zákaz vznikl), ve skillu scénáře 3.0 a v kartách Estonska, Litvy a Lotyšska.
- **Nový postup hlasu, zkouší se na Pobaltí (Ondřej 1. 12. 2026 v noci: „Potřeboval bych to ale vidět na nějakém
  jiném regionu. To, co Gemini s tebou vymyslíte“).** Po revizi třetího kola („plynulejší, ale co se týká
  srozumitelnosti… posun nevidím“) Ondřej požádal o nezávislý rozbor celého řetězu skillů od Gemini 4 Neon
  (`10_documents/active/2026-12-01_zlaty_vzor/rozbor_neon/`). Z něj a z posouzení Clauda: o obsahu odstavce se
  rozhoduje před psaním v krátkém zadání odstavce z karty země a dat ligy (pointa, co převážilo, soud a co za to
  lidé mají, přidělené srovnání, nejvýš jeden detail), pisatel píše od nuly podle krátkého skillu 0.3 a sedmi
  vzorů z Ondřejových přepisů, a srozumitelnost zkouší slepý posluchač (jen hlas, čtyři otázky), seřízený na
  Ondřejových odmítnutých a přijatých odstavcích. Starší kroky se nemění, hlas je obchází. Nástroj
  `…/2026-12-01_zlaty_vzor/novy_postup.py`. Ondřej nemá nic řídit ručně; dostane až to, co projde posluchačem.
  Prohlídka starších skillů (16 míst proti jeho vzorcům) je v `…/PROHLIDKA_SKILLU_proti_vzorcum.md`; starší skilly
  jsou zatím beze změny.
- **Čtvrtý krok po Ondřejově přepisu druhého kola (1. 12. 2026 večer; návrh skillu 0.2).** První ukázku psal Gemini
  4 Carbon, ale opravoval starý text a zdědil jeho obraty; Ondřej: „pořád to je strašně divácky nepříjemné… chyby
  rozsudku… Přijde mi to takové claudovské, neohrabané.“ Jeho přepis druhého kola s poznámkami je doslova
  v `10_documents/active/2026-12-01_zlaty_vzor/PREPIS_AUTORA_kolo2_Skandinavie_a_Benelux.md`. Z něj přibyly do
  skillu pojmenované vzorce a spravedlivý soud podle dat; třetí kolo se zkouší psát od nuly z hesel
  (`zaverecny_prepis.py` v téže složce). Rozhodl také: v kolech o produktivitě se říká „produktivita“, ne „výkon“.
- **Čtvrtý krok: závěrečný přepis podle vzoru (Ondřej 1. 12. 2026; první návrh skillu).** Po ukázce
  druhého kola Ondřej: „vidím tam výrazné zlepšení“, seznam vzorců je „docela trefný a systematicky… řeší moje
  hlavní problémy“. Chce z toho čtvrtý, završující skill a raději krok přidat, než upravovat stávající skilly
  („když se upravovaly skilly, tak vypadly některé důležité věci. Teď, když se přidávají… ty důležité věci
  zůstávají“). Návrh: `ekonomicke-hry-zaverecny-prepis-SKILL-v0.3.md` se vzorem v `references/`. Ondřej přepisuje
  i druhé kolo; po něm se vzor doplní a krok se zapojí do nástroje tří kroků.
- **Vzor od Ondřeje (1. 12. 2026 odpoledne):** Ondřej sám přepsal první kolo
  Skandinávie a Beneluxu a ke každému odstavci napsal, co mu vadilo („řeší se tam podstatné věci… jen se o nich
  mluví úplně hloupým způsobem… krkolomné“). Doslovný zápis:
  `10_documents/active/2026-12-01_zlaty_vzor/PREPIS_AUTORA_kolo1_Skandinavie_a_Benelux.md`. Zkouší se, jestli
  pisateli stačí dvojice „původní odstavec, jeho přepis, jeho poznámka“ jako hlavní zadání (ukázka druhého kola
  v téže složce). Co z přepisu plyne a co se navrhuje změnit v kartách a kontrolách: `PREKLADOVY_MUSTEK.md`.
- Zapsáno na místě ve skillu faktické verze 3.0, ve skillu analýzy zemí 2.0, ve skillu čtivé verze 3.12 a v kontrole
  karet zemí. Důvody: `voiceover-scenar-regionu-HISTORIE.md`. Co je hotové a co čeká: `PREKLADOVY_MUSTEK.md`.

**Stav 26. 11. 2026 večer (Ondřej: „ten skill verze 3… rovnou aktivuj. Už mně přijde dobrý. Možná tam přijdou ještě
úpravy“):** pro faktické verze zbývajících regionů **platí `05_epizode_packs/_skills/voiceover-scenar-regionu-SKILL-v3.0.md`**
(důvody pravidel v `voiceover-scenar-regionu-HISTORIE.md`). Faktickou verzi píše **Gemini 4 Neon s nejvyšší úrovní
uvažování přes Antigravity** (`10_documents/active/2026-11-26_skill_scenare_3_0/ukazka_tri_pisatele/spust_gemini.py`),
ve dvou oddělených krocích: výpis faktů v heslech z karet zemí a psaní jen z výpisu. Ondřej tak rozhodl po ukázce tří
pisatelů (Gemini 4 Neon, Claude Opus 5.5, Claude Fable 5.2): text od Gemini mu přišel „nejživější, nejvíc příjemná
a čtivá“ a „mnohem více sportovně vedený“. **Claude** připravuje karty zemí (analýza po zemích 2.0, rozdíl proti zemi
před sebou u každé dvojice, kontrola váhy důvodů), skládá pisateli podklady bez jména autora a projektu, pouští
kontrolní skript a nechává fakta hotového textu zkontrolovat modelem, který ho nepsal. Sportovní čtivou verzi potom
dělá Gemini na webu svým skillem (`ekonomicke-hry-ctiva-verze`). Namluvený Balkán se nepřepisuje. Odstavce níže
popisují dělbu práce do 26. 11. 2026 (podle ní vznikl Balkán) a postupy, které skill 3.0 nahradil.

**Úprava 27. 11. 2026** (Ondřej po čtení celého regionu Skandinávie a Benelux; důvody ve
`voiceover-scenar-regionu-HISTORIE.md`): skill faktické verze 3.0 je upravený na místě. V kolech nezazní věta o tom,
jestli země naplnila očekávání. Co platí pro všechny země stejně, zazní jednou: krátká lekce o výkonu na konkrétním
příkladu u první země 1. kola, v dalších regionech jedna věta v úvodu 1. kola. V cíli měla podle ranního znění zaznít
u země jedna částka (co si za výplatu koupí); odpoledne se vrátily dvě (odstavec níže). Přepočet „kdyby…, měl by
o tolik víc“ zazní jen u největšího zvratu regionu, nejvýš dvakrát za region (Ondřej odpoledne znovu: „Jen
u zvratu“). Každé srovnání říká,
s kým nebo od kdy. **První dvě kola mezd měří od 27. 11. 2026 výkon na plný úvazek, stejně jako cíl** (pravidlo
„kola měří totéž co ukazatel“ je ve skillu stavby karty ukazatele; přepočet v
`10_documents/active/2026-11-26_stejna_jednotka/`). Karty zemí se nad novými daty znovu ověřují a pět regionů mimo
Balkán se píše znovu (nástroj `…/output/analyza_v2/scenare/_psani_gemini/pis_region.py`). Skill čtivé verze pro Gemini na webu
byl s tím sladěný ve verzi 3.10; od večera 27. 11. platí verze 3.11 (odstavec níže).

**Úprava 27. 11. 2026 odpoledne** (Ondřej po čtivé verzi Střední Evropy, kterou zkontroloval model Gemini 4 Carbon:
„ten script je fakt dobrý… už takhle by to ve videu klidně mohlo asi být“; a po čtyřech bodech, které Carbon navrhl
pro faktickou verzi; důvody ve `voiceover-scenar-regionu-HISTORIE.md`, posouzení, Ondřejova rozhodnutí a dokument
změn v `10_documents/active/2026-11-27_doplnek_fakticke_verze_od_gemini/`): skill faktické verze 3.0 je znovu
upravený na místě. V cíli zazní u země zase dvě částky (kolik přijde na účet a co si za to koupí); ranní „jedna
částka“ neplatí. Kdo se posunul v průběžném pořadí, říká jen shrnutí na konci kola. Závěr cíle sportovně popíše, kam
se region zařadil na cílové tabuli ligy (jen zajímavá místa, bez důvodů), a souboj přes hranice regionů
s vysvětlením je nejvýš jeden až dva za region a určuje ho karta indikátoru. U země v cíli stojí mimo hlas poznámka,
kudy v regionu jela. Na koho se počítá, se u každé země neopakuje. Přepočet „kdyby“ zůstal jen u největšího zvratu
regionu. **Gemini 4 Carbon úpravu zkontroloval a přidal tři věci, které jsou zapracované:** země, která je v kole
první nebo poslední z celé ligy, to smí mít v hlase řečeno slovy, bez číslice (v datech z 27. 11. Švýcarsko na
startu, Belgie a Británie v daních; pod odstavcem to nese pole `liga:` v poznámce); čtivá verze smí jednou za region
postavit kontrast s rolí z úvodu epizody; po změně dat se před psaním prověří příčiny v kartách. Nástroj pro
podklady (`pis_region.py`) a kontrolní skript jsou sladěné a dvě věty v kartě Polska opravené. **Pět regionů mimo
Balkán má druhé znění z 27. 11. 2026** (Ondřej: „nemusí se to dělat odznova… jenom drobnější změny“): pisatel
přepsal jen shrnutí 2. a 3. kola, věty o penězích v cíli a závěr cíle, opakované měřítko a průběžné místo
v odstavci země odešly škrtem, poznámky `dráha` a `liga` vložil nástroj z dat. Soubory ke čtení končí `_v2`
(`10_documents/active/2026-11-27_pet_regionu/`). **Skill čtivé verze pro Gemini na webu je s odpolední úpravou
sladěný ve verzi 3.11** (`ekonomicke-hry-ctiva-verze-SKILL-v3.11.md`, Ondřej 27. 11. večer: „Ano, slaď ho“): v cíli
dvě částky, posuny jen ve shrnutí kola, závěr regionu se sportovním popisem cílové tabule a soubojem přes hranice
jen z faktické verze, pole `dráha` a `liga` z poznámek jako opora pro závodní oblouk a pro první nebo poslední místo
celé ligy, kontrast s rolí z úvodu nejvýš jednou za region. Do Gemini ji nahrává Ondřej.

**Úprava 28. 11. 2026** (Ondřej po zhlédnutí střihu Střední Evropy): **hlavní video je anglicky**, ostatní jazyky
vzniknou dabingem; střih Střední Evropy se převádí do angličtiny a ostatní regiony po něm také, česká verze zůstane
k pouštění. Scénáře se dál píšou a kontrolují česky, překládá se až hotová čtivá verze (nástroj
`scripts/strih_preklad.py`, mapa slov, na která čeká obraz; scény se nepřepisují). **Tabule průběžného pořadí po
kole ukazuje u každé země body** (100 = průměr všech zemí ligy, z výplaty čekané po dosavadních kolech) **a ztrátu
na zemi před sebou**; hlas je neříká (skill faktické verze 3.0, oddíly 3B a 4.1; výpočet ve skillu velkého finále,
oddíl 1.2).

Ondřej 31. 10. 2026 změnil dělbu práce („faktickou verzi by sis měl psát ty. A čtivou pak přepíše Gemini na
webu“). Důvod: Argon psal hezky, ale dělal faktické chyby, a při zákazu cokoli vypustit zůstával text hustý.

**Stav 17. 11. 2026** (Ondřej: „Ano určitě. Všechny ty body, které jsem schválil, tak [zplatni]… určitě všechno hned
commitni“): platí postup pro scénáře v1.2, postup analýzy v1.6 a postup pro úvod v1.1. Co Ondřej od 9. 11. schválil,
co čeká a k čemu se nevyjádřil: `10_documents/active/2026-11-17_co_je_schvaleno/PREHLED_SCHVALENI.md`.

**Pilot nového postupu po kartách (19. 11. 2026; NEPLATÍ, zkouší se):** Ondřej s Gemini na webu připravil tři nové
skilly ve stavu „NÁVRH K PILOTU“: stavbu karty indikátoru 6.0, analýzu příčin po zemích 2.0 a faktickou verzi scénáře
regionu 2.0 (jsou v přehledu skillů níže). Dokud neprojde zkouška kontrol úmyslnou vadou a pilot na třech zemích
a Ondřej nerozhodne o přepnutí, platí dál postupy z tohoto oddílu a podle nových skillů se nic nepřepisuje; namluvený
a sestříhaný Balkán zůstane uzavřenou výjimkou i potom. Jednotná data mezd pro pilot a popis otisku dat:
`05_epizode_packs/ep_001_prumerna_mzda_pps_v18/output/analyza_v2/README.md`. Skill čtivé verze pro Gemini na webu:
`05_epizode_packs/_skills/ekonomicke-hry-ctiva-verze-SKILL-v3.0.md` (od Ondřeje) a verze 3.1 s doplňky z 21. 11. 2026,
kterou Ondřej nahrává do Gemini. 21. 11. 2026 Ondřej schválil doplňky všech čtyř pilotních skillů ze tří posudků
(účetní rozdíl v cíli do hlasu nepatří, strop délky jen upozornění, soud nad jízdou a tahy s váhou, sousedé, vrácený
oddíl „Jak se staví výklad“); **pořadí práce: nejdřív doplňky do skillů a commit, teprve potom přepis textů**. Týž den
odpoledne Ondřej schválil nový skill **Kontrola váhy důvodů** (`05_epizode_packs/_skills/kontrola-vahy-duvodu-SKILL-v1.0.md`):
každý důvod pořadí v cíli stojí na rozkladu rozdílu mezi sousedy, říká dopad na výplatu a nesmí být výplatou ani cenami;
váhu důvodů kontroluje koordinující sezení, fakta jiný model než ten, který psal karty (Fable proti Opusu). Skill
čtivé verze pro Gemini je od té chvíle ve verzi 3.2, večer 3.3 (zbylé výtky z oponentur Clauda a ChatGPT: pět
dalších vzorců Claudoviny, upřesněná vlajka 4, opora ve faktické verzi v protokolu). V noci na 22. 11. Ondřej
rozhodl: v hlase „průměrná země ligy“ místo „střední země ligy“, zelený trikot dočasně zrušený, v kolech jen
pořadí v regionu (bez celoligových míst); zapsáno ve skillech scénáře, analýzy, mapy příběhu, úvodu, velkého
finále a ve skillu Gemini 3.4. Večer 22. 11. Ondřej po nepovedené čtivé verzi Západu nechal
zapsat a vyzkoušet doplňky skillu scénáře 2.0: nejdřív volné vyprávění bez karet a teprve potom karty jako
zkoušející, podmětem věty je ten, kdo jedná, představa lidí zazní celá, konec kola bez povinné věty o výplatě;
skill Gemini je ve verzi 3.7 (od Ondřeje) a 3.8 (s pravidlem o věci místo činnosti). Zkouší se na Skandinávii
a Beneluxu. **26. 11. 2026 Ondřej rozhodl, že čím se země liší od země před sebou, se vykládá u každé země v každém
kole, i když je odstup malý** („rozdíly popisovat u každé země, protože to je podle mě to kouzlo“). Hranice pěti
procent už důvod nevypíná, jen určuje slovo „těsně“; stav „těsně bez důvodu“ je v kartách zemí zrušený a kontroly
ho hlásí. Zapsáno ve skillech analýzy zemí 2.0, scénáře regionu 2.0, karty indikátoru 6.0, kontroly váhy důvodů,
ve starších platných postupech (mapa příběhu 1.2, analýza regionů 1.6) a ve skillu Gemini 3.9. V kartách zemí chybí
důvod u 28 dvojic v kolech; doplňuje je analýza, ne scénář. **26. 11. 2026 odpoledne** Ondřej poslal návrh skillu
scénáře regionu 3.0 od Gemini (čistá verze bez datovaných dodatků, s pěti metodikami, jak analýzu přeložit do lidské
řeči) a záznam jejich diskuse; připomínky Clauda a oba podklady jsou v
`10_documents/active/2026-11-26_skill_scenare_3_0/`. Ondřej připomínky schválil a Claude podle nich napsal celý návrh
`05_epizode_packs/_skills/voiceover-scenar-regionu-SKILL-v3.0.md` (důvody pravidel v
`voiceover-scenar-regionu-HISTORIE.md`). **Večer Ondřej skill 3.0 aktivoval** a po ukázce tří pisatelů (Gemini 4
Neon, Claude Opus 5.5, Claude Fable 5.2) určil pisatelem faktické verze Gemini 4 Neon; skill 2.0 a mapa příběhu 1.2
jsou tím pro faktické verze zbývajících regionů nahrazené. Karta indikátoru 6.0 a analýza po zemích 2.0 zůstávají
ve stavu návrhu k pilotu, podle kterého se pracuje. Stav
a další krok: `PREKLADOVY_MUSTEK.md`.

- **Claude** podle skillu `05_epizode_packs/_skills/voiceover-mapa-pribehu-SKILL-v1.2.md` postaví mapu příběhu
  (kostra `py scripts/kostra_mapy_pribehu.py --region "…"`) a napíše **faktickou verzi** scénáře regionu se zámkem
  faktů (tučně = pevné jádro, `{volitelné: …}`, seznam NEŘÍKEJ, rozpočet slov). Fakta nechá nezávisle zkontrolovat.
  **Výklad píše rovnou tak, aby mu napoprvé rozuměl člověk, který se o ekonomii nezajímá** (oddíl „Jak se staví
  výklad“, §3.0: nejdřív výklad nanečisto pro jednoho člověka, řetěz otázek diváka, obraz místo poměrů a procent,
  čísla do řádku `[VIZUÁL: …]`, schválené vzory); na Gemini se nespoléhá (Ondřej 17. 11. 2026).
  Důvody a jejich váhu bere z analýzy podle `analyza-pricin-regiony-SKILL-v1.6.md`, krok 2b (test se třemi výsledky,
  pořadí příčin zvlášť pro vlastní výsledek země a pro rozdíl proti sousedovi; audit výkladu, Ondřej 9. 11. 2026)
  a krok 7 bod 8 (ke každému důvodu v cíli pět věcí běžnými slovy včetně „čím to je“).
- **Ondřej** ji vloží do **Gemini na webu** spolu se skillem `05_epizode_packs/_skills/gemini-web-ctiva-verze-SKILL-v1.1.md`
  (Ondřej ho dál ladí). **Gemini od 17. 11. 2026 odpovídá za srozumitelnost:** smí výklad přestavět, nahradit odborný
  obrat obrazem, čísla přesunout do řádku VIZUÁL a dohledat a doplnit chybějící „proč“; všechno doplněné vypíše na
  konci se zdrojem. Dává textu sportovní tón. Nemění výsledky, pořadí, hodnoty čísel, váhu a směr důvodů a analýzu
  nepřepisuje (Ondřej: „aby se to nepřehnalo“).
- **Claude** hotový text zkontroluje: nejdřív ověří u zdrojů všechno, co Gemini doplnil, potom osm druhů odchylek
  (číslo, omezující slovo, směr příčiny, role a pořadí, nový fakt, váha důvodů, tvář změněná v příčinu, síla soudu;
  skill mapy příběhu oddíl 4). Mění slovo, ne stavbu, změny Ondřejovi vypíše s důvodem a styl Gemini nepřepisuje.
- Platí dál: sloh v souvislých větách, žádné „my“ o Česku, žádné kódy.

**Historie (23.–31. 10. 2026, nahrazeno):** dřív psal scénáře jen Gemini 4 Argon přes Antigravity CLI (`agy`,
`scripts/gemini_scenarista.py`) a Claude měl psaní finálních textů zakázané. Nástroj i přímá konzultace s Argonem
(`rozhovor --zprava "…"`, záznam `{REGION}/ROZHOVOR.md`) zůstávají k dispozici, když o ně Ondřej požádá; Ondřej
terminál nepoužívá, příkazy spouští Claude sám na pozadí.

## KONTEXT PRO WEBOVÉ GEMINI: VEŘEJNÝ REPOZITÁŘ A DISK GOOGLE — Ondřej 25. 10. 2026

Hlavní repozitář `economic-games` je a **zůstává soukromý** (Ondřej 25. 10. 2026), takže ho webové Gemini
(gemini.google.com) neotevře (chyba 13), a Ondřej nechce nic nahrávat ručně. Souhrnný kontext proto vzniká
**automaticky** a nahrává se do malého **veřejného** repozitáře
[economic-games-kontext](https://github.com/ondrejpilarik-coder/economic-games-kontext), jehož odkaz Ondřej dává
webovému Gemini (místní klon `%USERPROFILE%\economic-games-kontext`, commity s anonymní adresou GitHubu, ne
Ondřejovým e-mailem). Obsah: poslední scénář s kontrolou čísel a konzultací, kuchařka, podklady scénáře,
`CLAUDE.md` a aktivní skilly jako **čisté Markdowny bez PDF** (`00_CTI_NEJDRIV.md` až `05_AKTIVNI_SKILLY.md`)
a vše spojené v **`KOMPLETNI_KONTEXT.md`** (`scripts/kontext_pro_gemini_web.py`; u každého souboru nejnovější verze
z mainu a všech pracovních kopií). PDF do veřejného repozitáře nepatří: s nimi ho webové Gemini načetlo jako ZIP
a text nepřečetlo (Ondřej 25. 10. 2026); PDF vzniká jen na požádání (`--pdf`) do místní složky. Do veřejného
repozitáře nepatří nic jiného (žádná data, zvuk ani klíče). `KOMPLETNI_KONTEXT.md` leží i v kořeni hlavní pracovní
kopie projektu (`C:\Users\ondre\Desktop\Ekonomické hry Codex\KOMPLETNI_KONTEXT.md`, git ho ignoruje přes
`.git/info/exclude`) a všechny soubory i ve složce Disku Google `Můj disk/Ekonomické hry – kontext pro Gemini`
(dokud Disk Google na PC není, ve stejnojmenné složce v profilu uživatele).
- **TRVALÉ PRAVIDLO (Ondřej 25. 10. 2026):** „Pokaždé, když se změní jakýkoliv skill, kuchařka nebo se vygeneruje
  nový scénář, automaticky přegeneruj `KOMPLETNI_KONTEXT.md` a pushni změny do veřejného repozitáře
  `economic-games-kontext`, aniž by ti to Ondřej musel připomínat.“ Dělají to hooky a nástroj níže; Claude po
  každé takové změně ověří, že veřejný repozitář má novou verzi, a když ne, spustí
  `py scripts/kontext_pro_gemini_web.py` sám.
- Obnovuje se sám: git hooky `post-commit` a `post-merge` po změně skillů, `CLAUDE.md`, kuchařky nebo scénáře
  (instalace `py scripts/instaluj_hooky_gemini_web.py`, platí pro všechny pracovní kopie na Ondřejově PC) a
  `scripts/gemini_scenarista.py` po každém novém scénáři, kontrole i odpovědi Argona.
- Nový aktivní skill, který má Gemini vidět, se zapíše do přehledu skillů v tomto souboru (odrážka „- **`název.md`**“)
  nebo do seznamu `NAVIC` ve skriptu. Souborů je nejvýš 10, aby se vešly do znalostí jednoho Gemu. Návrh, který
  ještě neplatí, se navíc zapíše do seznamu `PILOTNI`; v souhrnu je pak označený jako návrh k pilotu.

> **Tempo anglického hlasu — 1. 12. 2026 (Ondřej):** angličtina, hlavní jazyk videa, se vždy namlouvá v přirozeném tempu klonu Ondřejova hlasu, asi 170 slov za minutu („v tempu, v jakém se namlouvají audioknihy, tak jak jsme vyzkoušeli u Střední Evropy“; upřesnil „Přirozené, asi 170“). Po namluvení se nezrychluje: `py scripts/strih_hlas.py <složka>/hlas_en --pomer 1.0`; už namluvený hlas se vrátí bez nového namlouvání volbou `--jen-tempo`. Zrychlení o 12 % z 28. 11. 2026 neplatí. Pravidlo je v TTS skillu `05_epizode_packs/_skills/section-14-1-elevenlabs-tts.md` (oddíl „Tempo anglického hlasu“) a ve skillu obrazů a střihu `obrazy-panorama-a-predmety-SKILL-v0.1.md` (§12.7). Dabingy se ještě dořeší.

> **Hlas a model voiceoverů — 1. 10. 2026 (Ondřej):** každý voiceover se tvoří jen klonem Ondřejova hlasu (`Cak3fRkQmNTeK1EmSkdA`) a jen modelem Eleven v4 (`eleven_v4`). Hlas a model jsou pevně ve `scripts/tts_hlas.py` a skripty, které volají ElevenLabs, jiný hlas ani model nepustí. Pravidlo je v TTS skillu `05_epizode_packs/_skills/section-14-1-elevenlabs-tts.md` (oddíl „Závazný hlas a model“). Kontrola na PC: `py scripts/tts_hlas.py --env-file <.env>`.

> **Writer v10.10, doplňky z Ondřejových připomínek — 30. 9. 2026:** Ondřej ke všem 27 zemím FINAL mezd napsal připomínky a na návrh doplňků odpověděl „určitě ano“. Writer skill §3.10 z nich dělá dvanáct mechanismů s podkladem z builderu (`live.json`) a kontrolou v detektoru (`--live`, `--measured-year`):
> - emoce podle situace na konci kola;
> - tempo u zemí s očekáváním v tempu;
> - čekaný výsledek podle kol jen proti vlastní hodnotě země („stejné se stejným“);
> - konce kol v souladu s grafikou, kroky s rokem;
> - reakce na souboje proti očekávání, napětí a návrat ke klíčovému kolu;
> - motiv osudu, vedlejší účinky a návrat k rychlým pákám;
> - srozumitelný první výklad odvodů.
>
> Kola se dál nesčítají (§3.6). FINAL mezd je podle v10.10 přepsaný; Ondřej 1. 10. potvrdil délku asi 101 s na zemi a vyhodnocení tipů 12 z 27. Podrobnosti jsou v PREKLADOVY_MUSTEK.md.

> **Writer v10.9, zlatý vzor a postup — 24. 9. 2026 večer:** Ondřej o FINAL mezd z 24. 9. napsal „A to se mi opravdu moc líbí“ a chce, aby se scénáře tvořily přesně tak. Forma tohoto FINAL je proto závazný [zlatý vzor](05_epizode_packs/_skills/references/voiceover-komentar-zlaty-vzor-2026-09-24.md): anotované ukázky, obměny formulací se stropy opakování a anti-vzory z kontrol. Writer skill §3.9 zapisuje postup, kterým FINAL vznikl:
> 1. váhy kol (`scripts/calculate_round_weights.py`);
> 2. komentátorské listy z builderu (`scripts/build_commentary_sheets.py`);
> 3. psaní po dávkách;
> 4. detektor po každé dávce;
> 5. tři kontroly faktů, slepá kontrola stylu podle šablon v `eval/prompts/` a slepé divácké čtení;
> 6. revize a regresní kontrola.
>
> Rozpočet je přepočítaný na změřené tempo hlasu: asi 230 slov na zemi, výjimky nejvýš asi 280. Vzor žádné pravidlo neuvolňuje: odchylky FINAL jsou v něm zapsané a čtyři z nich čekají na Ondřejovo rozhodnutí. Podrobnosti jsou v PREKLADOVY_MUSTEK.md.

> **Writer v10.8, komentátorská vrstva — 24. 9. 2026 (Ondřej schválil pilot Belgie):** voiceover se píše jako komentář přenosu, ne přednáška: nejvýš 90 sekund (asi 250 slov) na zemi, showcase s tipem v sedmistupňové škále bez zmínky o datech, na konci každého kola pořadí v kole a vztah k lídrovi, stupnice verdiktů, konkrétní kroky vlád a firem v dlouhodobém kole, Results jako dojezd do cíle s čekaným výsledkem podle všech tří kol (writer skill §3.8). Analýza mezd má nový oddíl „Váhy kol a čekaný výsledek podle všech tří kol“. Kontrola: `scripts/check_voiceover_commentary.py`. Stav přepisu určuje AKTUALNI_EPIZODY.md.

> **Nová metoda indexů a nová finální analýza mezd — 23. 9. 2026:** Ondřej schválil metodu po slepé kritice (výsledek = hrubá mzda, minimální mzda „čím vyšší vůči mediánu, tím lépe“). Je zapsaná bodově v hlavním analytickém skillu a výpočetním doplňku §2.2a–2.3d. Mzdová analýza je podle ní nově postavená pro všech 27 zemí (revize výběru `2026-09-23.1`) a krátkodobý index je v ní znovu bodovaný; otevřená otázka z odstavce níže je tím uzavřená. Voiceover a jeho posudky jsou proti ní zastaralé. Stav určuje AKTUALNI_EPIZODY.md.

> **Writer v10.7 — 23. 9. 2026 (zadání Ondřeje):** kola se nesčítají. V blocích kol se mluví o směru a síle podle karty kola (pomáhá, brzdí), ne o umazané ztrátě, stavu po kolech ani bodech za kolo; kola se nespojují do společného odhadu a Results smí podle nálepky výbavy říct, zda výsledek odpovídá tomu, co výbava slibovala (writer skill §3.6). Příčiny se vybírají podle mapy příčin napříč ligou a testu záměny; sdílený mechanismus se vysvětlí naplno jednou a jinde se na něj odkazuje (§3.7). Validátor pěti bloků nově odmítá aritmetiku kol a běžné užití názvu kola „potenciál“. Analýza ani voiceover se tím nepřepisují; podrobnosti v PREKLADOVY_MUSTEK.md.

> **Oprava rozsahu a autorský writer — 22. 9. 2026:** Ondřej výslovně upřesnil, že krátkodobý index nechtěl zrušit. Jeho vyřazení v mzdové revizi bylo neautorizované rozhodnutí asistenta; numerické obnovení s opravenými vstupy zůstává otevřené. Tato změna aktivuje pouze autorské doplnění hlavního writer skillu (§2–4, §10–12), sladění kontrol a uvolnění délky. Tři indexy zůstávají požadavkem. Finální analýza ani voiceover se tímto krokem nepřepisují a nezískávají nové schválení. Stav určuje AKTUALNI_EPIZODY.md.

> **Aktivní oprava relevance a výběru — 22. 9. 2026:** hlavní analytický skill §2.1a a §5.2a vyžaduje vztah faktoru k přesnému hlavnímu indikátoru, doložený přenos, období, rozsah a porovnání kandidátů. Nezpůsobilý katalog se nesmí vynuceně bodovat; jeho vada není oprávnění zrušit uživatelem požadovaný index. Daňový klín je v této epizodě vyřazen z aktivního výkladu. Historické poznámky o 196 kartách níže nejsou novou autoritou.

> **Aktivní komentátorské doplnění 21. 9. 2026:** Ondřej schválil `05_epizode_packs/_skills/analysis-voiceover-commentary-ADDENDUM-2026-09-21.md`. Společně s doplněnými hlavními skilly řídí oddělené předstartovní tipy, showcase, úsudek v každém kole, odstupňované emoce, doložené vedlejší účinky a interpretaci potenciálu vůči výsledku. Staré odvozování očekávání z hotové analýzy ustupuje tomuto kontraktu; ostatní funkční pravidla zůstávají.

> **Aktivní analytická aktualizace 2026-09-19 — všechny epizody:** Ondřej schválil všech 14 požadavků a všech pět náhrad rozporných pravidel v `05_epizode_packs/_skills/european-economy-analysis-v23-zlaty-standard.md` a jejich publikaci do mainu. Nové analýzy a revize vycházejí z vlastních tabulek, hodnotí význam nosných faktorů, rozlišují kvalitu důkazů od jejich počtu, připouštějí ohraničené nerozlišení příčin a doložené kumulativní strategické procesy. Povinný čtecí výstup má čtyři oddíly, kartu pro writera, sousední souboje a úplné interaktivní tabulky se sedmi barvami podle `05_epizode_packs/_skills/analysis-review/FORMAT_A_REPRODUKCE.md`. Mzdové konstanty nejsou univerzální; nové indikátory vyžadují adaptér přehledu. Bodování, ústava, archiv a nesouvisející kontroly se nemění. Předchozí zákaz publikace této integrace a pět čekajících otázek jsou výslovným pokynem uživatele uzavřeny. Přesný rozsah: `10_documents/active/integrace_analytickeho_skillu_2026_09_19/AKTIVACE.md`.

> **Zachovaná univerzální metoda indexů a katalogu 2026-09-18:** hlavní analytický skill `05_epizode_packs/_skills/european-economy-analysis-v23-zlaty-standard.md` a schválený doplněk `05_epizode_packs/_skills/factor-research-three-groups-ADDENDUM-2026-09-18.md` požadují obsáhlou počáteční rešerši agentů, otevřený katalog s možností uživatelských doplnění a tři skupiny: potenciál, krátkodobá strategie, dlouhodobá strategie. Žádný konkrétní faktor není povinný všude; stejný relevantní faktor se může opakovat v libovolném počtu indikátorů. Úplné společné tabulky doplňují označené odhady se zdroji a nejistotou. Výpočet řídí `05_epizode_packs/_skills/strategy-potential-capacity-ADDENDUM-v1.0.md` (průměr 100, rovné váhy, tři samostatné souhrny). Není to již návrh ani výjimka pouze pro mzdy. Historické analýzy se samotnou aktivací nepřepisují.

YouTube video serie analyzující ekonomiky evropských zemí ve stylu "tycoon game" miniature diorama.

## Společné předání mezi modely a epizodami (2026-09-18)

Na začátku každé práce přečti [AKTUALNI_EPIZODY.md](AKTUALNI_EPIZODY.md), ověř větev
a rozpracované změny a obnov přehled `origin`. Na staré větvi přečti aktuální rozcestník
přes `git show origin/main:AKTUALNI_EPIZODY.md`. Platný soubor se vybírá podle tohoto
rozcestníku a předání, nikoli podle nejvyššího čísla v názvu. Nové zadání jiné epizody
se provádí v oddělené pracovní kopii; cizí změny ani chráněný turistický běh se nepřepisují.
Předání musí být v repozitáři a obsahovat stav, kontroly, otevřené vady a další krok.
Před publikací porovnej novější main; worktree sám neřeší souběžné úpravy téhož souboru.

## Git: automatická synchronizace do mainu (trvalé svolení Ondřeje, 2026-07-12)

Práce probíhá na pracovní/session větvi, ale po **každém commitu**, který mění některou
z těchto kategorií, se změny **okamžitě a bez ptaní** dostanou do `main`:

- `05_epizode_packs/_skills/**` — nové skilly i každá předělávka/verze existujícího skillu
- finální dokumenty epizod a jejich předělávky: `FINAL_voiceover*`, `FINAL_analysis*`,
  `broll_prompts.json` (prompty pro tvorbu obrázků), `remotion_edit.json`,
  `karta_indikatoru.yaml`
- `.claude/agents/**` a `scripts/**`, pokud jsou součástí pipeline

**Postup:** `git push origin HEAD:main` (fast-forward). Když fast-forward nejde (main mezitím
uhnul), `git fetch origin main` → merge → push, případně PR + okamžitý merge. Konflikt,
který nejde vyřešit triviálně, se eskaluje Ondřejovi — nikdy neřešit force-pushem do mainu.

Toto pravidlo **nahrazuje** dřívější režim „merge do mainu jen na výslovný pokyn".
Důvod: Ondřej pracuje na PC přes `git pull` z mainu a Codex čte skilly z mainu — na ruční
pokyny k merge se zapomíná. Rozpracované mezivýstupy (chunky, drafty) smí do mainu přijet
společně s finály; vadí jen chybějící finály, ne pracovní stopa navíc.

**Výjimka (Ondřej 2026-09-08):** větev `goal/turismus-velke-kolo-prepisu-2026-09` se do `main`
NEsynchronizuje — push jen na tuto větev + draft PR, merge až po Ondřejově review. Zadání a
podmínky běhu: `10_documents/active/2026-09-08_zadani_velke_kolo_prepisu_turismus_goal_beh.md`.

**Výslovná výjimka 2026-09-18:** Ondřej schválil okamžité publikování a aktivaci
nové univerzální metodiky indexů do mainu. Toto svolení se týká metodiky a jejího
zapojení; nepřenáší celý rozpracovaný turistický běh ani jeho finály. Publikace
se připravuje nad aktuálním mainem, bez force-pushe a přepsání novějších změn.

## Univerzálnost metodiky a správa schválení

Každý indikátor má vlastní doložený katalog faktorů z obsáhlé rešerše. Stejný
faktor se smí opakovat napříč indikátory, pokud je pro každý relevantní. Nepřebírej
automaticky celý katalog, počet, data či směry hodnocení bez věcného posouzení.
Úplnost znamená pokrýt relevantní mechanismy; uživatel může katalog následně doplnit.
Konkrétní případy jsou jen podmíněné příklady. Novou změnu otestuj i na jiném
indikátoru a jiné velikosti katalogu. Brainstorming není schválené pravidlo.
Schválený stav a jeho supersesi zapiš v aktivních instrukcích, manifestu a můstku.

Chráněná ústava zůstává beze změny; rozsah operativní přednosti přímého
uživatelského rozhodnutí eviduje
`05_epizode_packs/_skills/adversarial_loop/NOVELA-indexy-prumer100-2026-09-18.md`.
Její pozdější konsolidace nesmí blokovat již schválenou aktivaci skillu.

## Komunikační pravidlo „ŽÁDNÉ KÓDY BEZ PŘEKLADU" (ZÁVAZNÉ, Ondřej 2026-08-18)

Ondřej a model si musí rozumět bez interního žargonu. Proto:

1. **Interní kódy (v23, O7, E-001, P30, S_A2…) se v komunikaci s Ondřejem NIKDY nepoužívají
   samostatně** — vždy s vysvětlením v obyčejné češtině, nebo se místo kódu rovnou řekne věc
   („nový potenciál — jen neměnné faktory"). Kód smí zůstat v závorce kvůli dohledatelnosti. Platí to i pro NOVĚ vznikající
   pojmenování: pracovní balíky, vrstvy a nástroje dostávají srozumitelné české jméno
   („velké kolo přepisu finální analýzy"), interní kód smí existovat jen v závorce —
   session nikdy nezavádí novou zkratku jako hlavní jméno věci (poučení „balík D1",
   2026-09-01).
2. **Rozhodnutí se Ondřejovi předkládají jako obyčejné otázky** s kontextem a doporučením,
   po malých dávkách — nikdy jako seznam kódů.
3. **`PREKLADOVY_MUSTEK.md` (kořen repa) je živý překladový můstek:** co znamenají verze
   metodik, co je platné / na zkoušku / nahrazené, a co čeká na Ondřeje (jako otázky).
   Každá session, která změní stav verze, návrhu nebo otevřených rozhodnutí, MUSÍ můstek
   aktualizovat ve stejném commitu. Zastaralý můstek = stejná závažnost jako rozbitá brána.
4. Důvod: 2026-08-18 se Ondřej a model míjeli v tom, která verze potenciálu se používá
   („šest faktorů vs třicet") a co znamená „potvrdit E-001" — stálo to důvěru i tokeny.
5. **Otázky vyžadující Ondřejovo rozhodnutí se pokládají PŘÍMO V CHATU** — v textu
   odpovědi dané session, ne (jen) na konci vygenerovaného dokumentu či artefaktu,
   protože ke koncům dokumentů se Ondřej většinou nedostane. Dokumenty
   a `PREKLADOVY_MUSTEK.md` slouží jako dohledatelný ZÁZNAM otázek, nikdy jako
   jediný doručovací kanál. (Ondřej 2026-08-31.)

## BRÁNA ESKALACE — kdy rozhoduje Ondřej a kdy stroj (ZÁVAZNÉ, Ondřej 2026-09-01)

Cíl projektu je autonomní analýza: Ondřej NEMŮŽE rozhodovat dílčí faktory
(„Já opravdu nemohu vše detailně rozhodovat"). Před položením jakékoli otázky
Ondřejovi projde rozhodnutí touto branou:

**Ondřej rozhoduje POUZE:**
- změny ústavy a trvalých definic (co je potenciál/strategie/průběh hry, brány, škály);
- rozhodnutí s **hmotným dopadem** podle citlivostního testu: překlopení verdiktu,
  pásma bilance, mluvené věty, nebo posun pořadí o víc než ~2 příčky;
- vkus a dramaturgii (co a jak se vypráví divákovi, vizuální styl);
- to, co si výslovně vyhradil.

**Vše ostatní se rozhoduje autonomně a jen se LOGUJE do můstku:**
1. Kde existuje deterministické pravidlo, rozhoduje pravidlo — session ho NESMÍ
   obcházet nabídkou „doporučuji A, ale vyber si" (přesně tento anti-vzor bránu zrodil:
   pravidlo „max přes epizody" bylo napsané, a stejně se položila otázka Karel vs Rudolf).
2. Kde pravidlo nestačí, běží adversariální protokol: návrh s prameny → slepá kritika
   s nezávislým researchem → citlivostní test; co přežije, platí.
3. Nehmotná rozhodnutí (citlivostní test nic nepřeklápí) se uzavírají konzervativním
   defaultem hned; u nejistých číselných odhadů platí nově **zdůvodněný centrální odhad s citlivostí**,
   nikoli automatická dolní kotva, podle schváleného univerzálního doplňku 18. 9. 2026.

Otázka, která branou neprojde, se Ondřejovi NEpokládá — do můstku se zapíše rozhodnutí
s odůvodněním („rozhodnuto branou eskalace"). Když session váhá, jestli je dopad hmotný,
spočítá citlivostní test místo ptaní.

## Pravidlo „OBOHACUJ, NENAHRAZUJ" (ZÁVAZNÉ, Ondřej 2026-08-03)

Při každé předělávce epizodního dokumentu (FINAL_analysis, FINAL_voiceover, karta…)
nebo skillu se **vychází z poslední funkční verze**: její struktura a slovní rozbory
se zachovávají a nové požadavky se do ní **vkládají jako označená vrstva nebo bodové
úpravy**. Kompletní přepis od nuly je povolen JEN na výslovný pokyn Ondřeje
(„napiš to celé znovu"). Nová verze musí v hlavičce říct, co se změnilo a co zůstalo.
Důvod: model opakovaně „upgrade" pojal jako nový koncept a zahodil měsíce slovních
rozborů (naposledy FINAL_analysis_v22 ep_002, která vyhodila v20 rozbory potenciálu,
strategie a results). Porušení = zahodit a udělat znovu z původního dokumentu.

**Vynucení:** každá epizoda má registr povinných sekcí
(`input/_final_analysis_required_sections.yaml`) a před commitem finální analýzy
MUSÍ projít `tools/check_final_analysis_sections.py <analysis> <registr>` s exit 0.
Nové dobré sekce se do registru PŘIDÁVAJÍ (tabulky faktorů, substance sondy);
mazat z něj smí jen Ondřej.

## Sloh voiceoverů (ZÁVAZNÉ, Ondřej 2026-07-14)

- **Scripty se píšou v souvislých, plynulých větách** — tak, jak člověk skutečně mluví a píše.
- **ZÁKAZ staccato stylu:** řetězení úderných krátkých vět a fragmentů („Pět záhad. Jedna listina.
  Začínáme.") je zakázaný default, do kterého model opakovaně sklouzává. Krátká věta je vzácné
  koření na vrchol pointy — ne stavební kámen textu.
- Platí pro všechny části scriptu (intro, segmenty, vyhlášení) i všechny budoucí epizody a ligy.
  Každý writer prompt a každý eval musí toto pravidlo vynucovat.

## Python

- Na Windows vždy používej `py` (ne `python` ani `python3`)

## Image Generation

- **Co se generuje (a jedině to):** country stage panoramata + factor-card diorama kartičky pro bloky 2/3 (skill `voiceover-to-factor-cards-stage-SKILL-v1.0` + v18 tails addendum). „B-roll" pro bloky 1/4 = **stock video** (Pixabay/Pexels, fáze `6_7_stock_video_selection`) — **fotorealistické B-roll obrázkové prompty se NETVOŘÍ** (Ondřej 2026-07-17; skill `broll-prompt-generator` archivován v `05_epizode_packs/_skills/_legacy/`, nepoužívat, dokud ho Ondřej výslovně nevrátí).
- **Výběr kartiček (aktualizováno přímým pokynem 19. 9. 2026):** kanonický výběr ve `FINAL_analysis.md` a `output/production_factor_selection.yaml` má 3 potenciálové + 1 krátkodobý (2 jen s konkrétním odůvodněním) + 3 dlouhodobé faktory. Writer, grafika, animace a střih přebírají stejná stabilní ID, revizi a významový důraz; všechny vybrané faktory se zmíní. Výběr podle hlavního analytického skillu §5.2 nemění úplný katalog ani váhy indexů. `tools/build_selected_cards_from_tails.py` dává tomuto výběru přednost; pouze historické packy bez něj používají taily a staré počty 2–4/1–3. Grimasy vycházejí z doloženého hodnocení analytika, nikdy mechanicky z bodů.
- **Aktivní render** (od 2026-07-17, po zrušení Codex aplikace): **`scripts/render_images_gpt2.py`** — volá OpenAI API s modelem **gpt-image-2** přímo nad zmrazenými prompty (`country_stage_prompts.json` + `factor_card_image_prompts.json` přes resumovatelnou render queue). Vyžaduje `OPENAI_API_KEY` (API kredit z platform.openai.com — ChatGPT subscription API nepokrývá). Spouští Ondřej na PC přes `py`. Aplikace Work (nástupce Codexu) je nespolehlivá — nepoužívat jako primární cestu.
- **Nano Banana je MIMO PROVOZ — nepoužívat.** `google-genai` SDK (Nano Banana **Pro** `gemini-3-pro-image-preview` i Nano Banana 2 `gemini-3.1-flash-image-preview`) má **nefunkční API**. Nano Banana Pro (panoramata) je odstraněná.
- **Legacy skripty NESPOUŠTĚT**: `imagen3_pro_generator.py` a `scripts/generate_factor_card_images.py` / `scripts/generate_country_stage_images.py` volají to mrtvé Nano Banana API. Render dělá agent přes gpt-image 2.0, ne tyto skripty.
- **NIKDY nepoužívej Imagen 4.**

## Agentní tým

8 agentních rolí definovaných v `.claude/agents/`:

| Agent | Soubor | Fáze | Skill |
|-------|--------|------|-------|
| Researcher | `researcher.md` | 1a, 1b | `data-collection-SKILL-v1.0` + `national-data-collector-SKILL-v2.0` |
| Research Agent | `research-agent.md` | 1.5 | `research-agent-SKILL-v2.0` |
| Analyst | `analyst.md` | 2 | `european-economy-analysis-v23-zlaty-standard` (vrstva) + `european-economy-analysis-v22-dva-kameny` (základ) |
| Writer | `writer.md` | 3 | `voiceover-skill-v10-live-race` + aktuální společná vrstva kvality |
| Reviewer | `reviewer.md` | 3 | `voiceover-review-skill-v2_4` + `voiceover-creative-control-v2_3` |
| Visual Designer | `visual-designer.md` | 4 | `script-to-broll-prompts-SKILL-v2.1` |
| Tech Executor | `tech-executor.md` | 3.5, 5 | `section-14-1-elevenlabs-tts` + Nano Banana 2 API |
| Remotion Architect | `remotion-architect.md` | 6 | `remotion-skill-v7_4` |

Team Lead = hlavní Claude Code session (koordinátor, nemá vlastní definici).

**Model podle úkolu (Ondřej 2026-09-13, univerzální):** koordinuje vždy nejsilnější dostupný model (Codex nebo Claude Code) a přiděluje každému úkolu nejlevnější model, který ho prokazatelně zvládne (levné patro = mechanika, střední = bodové úpravy a testy, drahé = kontrola a úsudek, nejsilnější = slepá kritika a metodika); když levnější model nestačí, povolá se silnější. Znění: skill `european-economy-analysis-v23-zlaty-standard.md` §11; do ústavy jako novela (edituje jen Ondřej).

## Claude Code Runtime

- `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` je v uživatelském prostředí zapnuto, ale pro tento projekt **nepoužívej plné TeamCreate/Agent Teams orchestrace** pro celou pipeline.
- Pipeline je převážně sekvenční. V Claude Code preferuj samostatné sub-agenty/Agent tool s `mode: auto` a explicitním promptem pro každou fázi.
- Pokud krok potřebuje Bash nebo Web nástroje, preferuj `general-purpose` sub-agenta s plným promptem místo custom agent type. V minulých bězích se custom agent types zasekávaly na permission handoff.

## Skills (AI instrukce)

## Pipeline Source-of-Truth Rule (závazné od 2026-05-07)

**Karta indikátoru (`input/karta_indikatoru.yaml`) je single source of truth pro strategický obsah epizody.**

- Skilly (analyst, voiceover writer) nikdy nedoplňují strategická fakta za běhu. Pokud chybí rozhodující fakt, analytik zadá konkrétní mechanism_research_target a vymezí známé části. Writer nesmí vymýšlet příčinu ani přeskočením strategie předstírat kompletní analýzu; před psaním musí vzniknout diagnostická karta podle společné vrstvy kvality.
- Žádný build skript ani Python helper nesmí generovat `dominant_narratives` z `factor_matrices_all.json` percentilů. Factor matrix je screening tool pro Potential, ne náhrada za Strategy.
- `validate_indicator_card.py` musí projít s exit code 0 dřív, než kterákoliv pozdější fáze (research, analysis, voiceover) může běžet.
- Pokud `validate_indicator_card.py` zjistí prázdné `dominant_narratives` u featured zemí nebo template fill, pipeline se zastaví a vyžaduje manuální/research-based doplnění karty. Žádný automated workaround není povolen.

Tato pravidla nelze obejít přejmenováním proxy faktorů, přidáním audit skriptu, nebo `coverage_tier: missing_strategy`. Strategie buď je v kartě s evidence_url, nebo se v dané epizodě prostě nepodá.

## Adversariální self-improvement loop (od 2026-08-07)

Analytická fáze se ladí adversariálním loopem (generátor × slepý kritik
s nezávislým web researchem): `05_epizode_packs/_skills/adversarial_loop/`
(README = mapa). Klíčové: `USTAVA-v1.0.md` je READ-ONLY, chráněná hashem
(`scripts/adversarial/constitution_guard.py verify`) — mění ji jen Ondřej;
metodickou vrstvu (`METODIKA-v1.0.md`) edituje loop po třídách chyb
s povinnou regresní sadou (`scripts/adversarial/regression_suite.py`).
Kola: `scripts/adversarial/run_round.py`, logy v `evaluation/adversarial_rounds/`.
Kritik před ostrým provozem musí projít kalibrací na seed incidentech
(Mietpreisbremse/DE — viz `adversarial_loop/regressions/`).

Instrukční dokumenty pro generování obsahu jsou v `05_epizode_packs/_skills/`:

### Pipeline skills (hlavní workflow)

> **Aktuální ep_001 handoff (2026-07-29):** Před prací na průměrné mzdě
> povinně přečti
> `05_epizode_packs/ep_001_prumerna_mzda_pps_v18/HANDOFF_BACK_TO_CLAUDE_analysis_v19_rebuild.md`
> a `output/eval_reports/CURRENT_V19_EVAL_STATUS.md`. Staré eval reporty bez
> aktuálních artifact hashů jsou STALE a nesmějí schválit TTS.

- **`pipeline-orchestration-SKILL-v3.md`** — Aktivní master orchestrace; závazný registr fází a fresh-context politiky je `active_pipeline_stack.json`.
- **`data-collection-SKILL-v1.0.md`** — Autonomní stahování dat z Eurostat, OECD, IMF, World Bank pro 27 zemí.
- **`national-data-collector-SKILL-v2.0.md`** — Sběr čerstvých dat z 27 národních statistických úřadů. Eligibility Gate, PPP harmonizace, dvouosá důvěryhodnost (M0-M3 × T0-T3), přepočtový protokol pro cross-check.
- **`research-agent-SKILL-v2.0.md`** — Strukturovaný sběr dat per faktor s percentilovým scoringem (20-100), cross-country tabulky, persistentní Eurostat DB.
- **`european-economy-analysis-v23-zlaty-standard.md`** — HLAVNÍ AKTIVNÍ analytický skill (aktualizace 2026-09-18): vlastní katalog každého indikátoru, uzavřené verdikty A/B/C, analytický úsudek o významu potenciálu a volitelné S_f minus CELKOVÝ P. P, krátkodobá a dlouhodobá strategie se počítají samostatně metodou průměr 100. Zachovány profily, důkazní kontrola, modelová orchestrace a upřesnění definice potenciálu; žádné turistické kvóty, LOO kapacitní reference nebo index posunu.
- **`european-economy-analysis-v22-dva-kameny.md`** — AKTUALIZOVANÝ ZÁKLAD pod hlavním skillem: exogenní potenciál, současné strategické faktory, §3 odkazuje na aktivní mean100 a rovné váhy, nikoli min-max či historický posun. Interpretaci řídí hlavní skill §2.
- **`potencial-index-produktove-svazky-ADDENDUM-v1.0.md`** — věcná konstrukce produktů, kontrola souběhu a dvojího započtení, audit významu a přínosů. Aktuálně jeden finální faktor = jedna váha; dědění počtu původních sloupců, jiný katalog podle země a starý min-max jsou nahrazené metodou 2026-09-18.
- **`european-economy-analysis-v20-capacity-first.md`** — Podklad v22: platí z něj §1.2, §4, §5, §7.1, §8, §9 (v22 na ně odkazuje); konstrukce indexu z v20 §2–3 je nahrazená.
- **`european-economy-analysis-v19-causal-first.md`** — Předchozí causal-first rámec (nahrazen v20→v22); kauzální kontrakt žije dál ve v22 §5 odkazem.
- **`voiceover-skill-v10-live-race.md` (v10.3) + `voiceover-styl-ondrej-SKILL-v1.0.md`** — AKTIVNÍ writer kontrakt (Ondřej, laděno 2026-07-24→28; závazné i pro ep_001). Formát „živý závod": abecední startovní listina, PAPER FORM/OČEKÁVÁNÍ před výsledkem, GAME PLAN + TARGET BAND, živá tabulka se zásuny, checkpointy po 10/20, vyhlášení §7. Stylová vrstva styl-ondrej v1.0 při konfliktu vyhrává. Kauzalita se vynucuje NAVRCH přes `causal-claim-repair-ADDENDUM-v1.0.md` (bodové opravy à la cr/cr2 vzorky — styl se při nich zachovává). Kanonický vzor: `output/v14/FINAL_voiceover_v14.md` + cr2 segmenty.
- **`voiceover-mapa-pribehu-SKILL-v1.2.md`** — POSTUP, PODLE KTERÉHO VZNIKL BALKÁN; pro faktické verze zbývajících regionů ho 26. 11. 2026 nahradil `voiceover-scenar-regionu-SKILL-v3.0.md`. Dřívější popis: hlavní postup scénářů regionů (Ondřej 31. 10. 2026; verze 1.2 z 13. 11. 2026, platná od 17. 11. 2026): kostra (`scripts/kostra_mapy_pribehu.py`), mapa příběhu (role zemí místo tipů, hlavní scény kola, slova soudu, průběžné pořadí jen v regionu, cílová tabule ligy po každém regionu), tváře zemí a všeobecně známé představy (pravidlo „Co za tím stálo“, body 7 a 8), oddíl „Jak se staví výklad“ (§3.0: nejdřív výklad nanečisto pro jednoho člověka, řetěz otázek diváka, obraz místo poměrů a procent, čísla do řádku VIZUÁL, schválené vzory), finále s výplatou na účet a kupní silou, psaní na poslech, dělba práce s Gemini (§0) a kontrola hotového textu včetně ověření toho, co Gemini doplnil (oddíl 4). Předchozí znění v1.1 a v1.0 zůstávají jako historie; záznam změn v `voiceover-mapa-pribehu-HISTORIE.md`.
- **`analyza-pricin-regiony-SKILL-v1.6.md`** — AKTIVNÍ postup analýzy regionů (platnost potvrdil Ondřej 17. 11. 2026): výběr kol podle svědků a obvyklého vlivu; výklad hodnot v kole (krok 2b: test domněnek se třemi výsledky podporuje / odporuje / nerozlišuje, pořadí příčin zvlášť pro vlastní hodnotu a pro rozdíl proti sousedovi, závěr a soud jen s oporou, slovo soudu a test lepší možnosti); známé představy a tváře zemí (krok 9a bod 11); rozložení hlavního ukazatele na díly pro graf v úvodu (krok 7 bod 7); výsledek v penězích a výklad specifického faktoru v cíli pěti poli (krok 7 bod 8: jak to chodí obvykle, jak je to v zemi, co to dělá s výplatou, čím to je, co si divák myslí a neplatí). Předchozí znění v1.5 zůstává jako historie; záznam změn v `analyza-pricin-regiony-HISTORIE.md`. Ústava starého systému tří indexů se nemění.
- **`gemini-web-ctiva-verze-SKILL-v1.1.md`** — skill pro Gemini na webu (Ondřej ho ladí; verze 1.1 ze 17. 11. 2026): Gemini odpovídá za srozumitelnost výkladu (smí ho přestavět, nahradit obrat obrazem, čísla přesunout do řádku VIZUÁL, dohledat a doplnit chybějící „proč“ se seznamem doplněného) a dává textu sportovní tón; nemění výsledky, pořadí, hodnoty čísel, váhu a směr důvodů, analýzu nepřepisuje; limit slov.
- **`ekonomie-lidskou-reci-ZASADA-v1.0.md`** — ZÁSADA CELÉ SÉRIE (Ondřej 2. 11. 2026): ekonomie lidskou řečí. Nejdřív věc, pak číslo (za každým stavem konkrétní firmy, výrobky, místa, povolání ze země); každý krok jako příběh (co se lidem změnilo, jak to bylo provedeno, kudy to doputovalo k ukazateli); méně příčin, ale pořádně. Test nosnosti příkladu (slavná výjimka průměr nevysvětlí) a zdroj u každého příkladu. Povinná rešerše lidských příkladů `priklady/{kód}.md` v každé analýze, ze které vzniká scénář. Platí pro všechny ukazatele, analýzy, writery i Gemini.
- **`voiceover-uvod-SKILL-v1.1.md`** — AKTIVNÍ skill mluveného úvodu pro scénáře po regionech (Ondřej 10., 13. a 16. 11. 2026; platný od 17. 11. 2026), nahrazuje §9 writer skillu: krátký úvod asi 90 vteřin v pěti blocích, trademark „Vítejte u {první} epizody {Evropských/Amerických/Globálních} ekonomických her.“, favoriti, černí koně a outsideři vždy od Ondřeje, trikoty a týmová soutěž, a blok 4b: sloupcový graf hlavních faktorů a jejich vlivu na zkoumaný ukazatel se zněním od Ondřeje. Verze 1.0 (8. 10. 2026) zůstává pro starší formát živého závodu.
- **`indicator-card-builder-SKILL-v6.0.md`** — NÁVRH K PILOTU, NEPLATÍ (Ondřej s Gemini na webu, 19. 11. 2026): stavba karty indikátoru v sedmi krocích, které Gemini vede s Ondřejem (definice ukazatele; mapa příčin a srovnání jednotek; místa, kde statistika klame; výpočet vah a výběr kol; druhy faktorů s otázkami a režimy hodnocení; pracovní teze 27 zemí a slovník epizody; export). Výstup `input/karta_indikatoru_v6.json`, kontrola `py scripts/validate_indicator_card.py <karta>` (větev 6.0; otisk dat podle `scripts/otisk_dat.py`). Platné zůstávají karty verze 4 a 5 (`episode-card-builder-SKILL-v4.md` a `-v5.md`), dokud pilot neprojde.
- **`analyza-pricin-zeme-SKILL-v2.0.md`** — NÁVRH K PILOTU, NEPLATÍ (19. 11. 2026): analýza příčin po zemích s jednou kartou na zemi (`output/analyza_v2/karty_zemi/{ISO}.json`): tři patra odpovědi (číslo, rozklad, skutečná příčina s dokladem rozsahu), test každé hlavní příčiny proti datům se třemi výsledky, příčina se musela stát v měřeném období, čtyři kroky hodnocení rozhodnutí, stupně jistoty s dovolenými slovesy, nezávislá kontrola faktů u zdrojů a kontrolor, který se kartu snaží rozbít. Platným postupem analýzy zůstává `analyza-pricin-regiony-SKILL-v1.6.md`.
- **`voiceover-velke-finale-SKILL-v1.0.md`** — ROZPRACOVÁNO (Ondřej 21. 11. 2026): velké finále epizody. Zatím zapisuje, jak vysvětlit body šampionátu (body země = 100 × výsledek / průměr všech zemí ligy; v regionech se body neříkají ani neukazují, vysvětlí se jednou ve velkém finále před prvním žlutým trikotem) a seznam slibů z úvodu a regionů, které musí finále splnit (trikoty, týmy, tipy, medaile, Řecko). Před finále mezd sladit registr celkového pořadí s daty epizody. Stavba a vzory se doplní, až se bude finále psát.
- **`kontrola-vahy-duvodu-SKILL-v1.0.md`** — SCHVÁLENO PRO PILOT (Ondřej 21. 11. 2026): kontrola, jestli důvody v kartách zemí a ve scénáři jsou ty hlavní a jestli říkají dopad na výplatu. Rozklad rozdílu mezi sousedy na díly, které se sčítají (`output/analyza_v2/doplnky/rozklad_dvojic.py`), časování ve dvou měřítkách a odchod ze zemědělství (`rust_po_obdobich.py`), pět zkoušek (kruh a ceny jako důvod, otázka odstavce, váha, dopad, co stojí za dílem), pole `finale.verdict_basis` v kartě. Dělá ji koordinující sezení po kartách a před faktickou verzí; nová fakta ověřuje jiný model (Fable 5.2 proti Opusu 5.5).
- Předchozí znění `voiceover-scenar-regionu-SKILL-v2.0.md` — NAHRAZENO 26. 11. 2026 skillem 3.0, zůstává jako historie (návrh k pilotu z 19. 11. 2026): faktická verze scénáře regionu psaná z karet zemí: nové délky podle počtu zemí, srovnání s podobnou zemí a od 26. 11. 2026 znovu i důvod u každé země proti zemi před sebou, i těsné (původní „místo důvodu u každého souseda“ a hranici pěti procent Ondřej zrušil), zkouška kontrol úmyslnou vadou a pilot na třech zemích před přepnutím, závěrečná kontrola smyslu až nad konečným textem po Gemini. Kontrola `py scripts/kontrola_scenare_v2.py` (před psaním, faktická verze, čtivá verze). Namluvený a sestříhaný Balkán se podle nového postupu nepřepisuje.
- **`voiceover-scenar-regionu-SKILL-v3.0.md`** — AKTIVNÍ od 26. 11. 2026 (Ondřej: „rovnou aktivuj. Už mně přijde dobrý. Možná tam přijdou ještě úpravy“): faktická verze scénáře regionu v čisté podobě bez datovaných dodatků. Návrh napsal Gemini s Ondřejem, Claude ho týž den přepsal podle připomínek, které Ondřej schválil. Nové: fakta z karty a věty od nuly ve dvou oddělených krocích (výpis faktů v heslech, psaní jen z výpisu), co má v odstavci přednost (jádro a nejvýš dvě další věci), tvrzení a důvod těsně u sebe, čísla podle druhu (vymezující do obrazu, číslo jako příběh do hlasu), hranice zjednodušení, vzory jen z textů, které Ondřej četl, a poctivě spočítané délky. Důvody pravidel jsou v `voiceover-scenar-regionu-HISTORIE.md`. Pisatelem faktické verze je od 30. 11. 2026 Gemini 4 Carbon s úrovní uvažování high přes Antigravity (do té doby Gemini 4 Neon, kterého Ondřej vybral po ukázce tří pisatelů); Claude připravuje karty, řídí kontroly a nechává fakta zkontrolovat modelem, který text nepsal. Od 30. 11. 2026 odstavec nejdřív říká, čím země žila (hlavní věc z karty, pole `voice_core`), rozdíl proti zemi před sebou má váhu z karty (naplno, půlvětou, jen místo) a hlavní věc se neopravuje škrtem; zkouší se na Západní Evropě. Nahrazuje verzi 2.0 a pro faktické verze zbývajících regionů i postup mapy příběhu 1.2. Kontrola `py scripts/kontrola_scenare_v2.py`.
- **`kontrola-podstatnosti-SKILL-v0.1.md`** — ZKOUŠÍ SE NA ZÁPADNÍ EVROPĚ (Ondřej 30. 11. 2026: „perfektní… vyzkoušíme to“): kontrola, jestli v kartách zemí a ve scénáři nechybí to, co o zemi říkají ekonomové a co si myslí lidé. Rešeršér nevidí scénář ani karty; porovnávač (Claude Fable 5.2) u každého nálezu rozhodne: do hlasu jako hlavní věc po zkoušce proti datům, do hlasu jako představa, která neplatí, nebo vědomě ne s důvodem; fakta ověří jiný model než ten, který psal karty. Skupina firem se posuzuje podle podílu na výplatách, vytvořené hodnotě a daních, ne podle počtu zaměstnanců jedné firmy. Rozhodnutí se zapisují do karty země (`voice_core`, váha souseda `voice_weight`, `public_beliefs_tests`). Dva průchody: nad kartami před psaním a nad faktickou verzí po kontrole faktů.
- **`ekonomicke-hry-ctiva-verze-SKILL-v3.12.md`** — ZKOUŠÍ SE NA ZÁPADNÍ EVROPĚ (Ondřej 30. 11. 2026): čtivá verze, kterou píše Gemini 4 Carbon přes Antigravity nástrojem `…/scenare/_psani_gemini/tri_kroky.py`. Proti verzi 3.11: text chodí po odstavcích s klíči a bez řádků pro obraz (nástroj je vrátí), hlavní věc odstavce je nedotknutelná, váhu rozdílu proti zemi před sebou určuje poznámka z karty, žádné mechanické zlomky, cíl nevypráví znovu to, co zaznělo v kolech, úvod kola je jedna věta. Verze 3.11 zůstává pro Gemini na webu, dokud zkouška neprojde.
- **`ekonomicke-hry-divacky-filtr-SKILL-v1.2.md`** — ZKOUŠÍ SE NA ZÁPADNÍ EVROPĚ (Ondřej 30. 11. 2026; zadání od Gemini 4 Carbon): poslední průchod nad čtivou verzí očima diváka, Gemini 4 Carbon přes Antigravity týmž nástrojem. Jen bodové zásahy (délka nejvýš o 5 % dolů a 2 % nahoru), protokol každého zásahu a povinné hlášení `STOP – CHYBÍ PODSTATNÁ PŘÍČINA`, když odstavci chybí hlavní důvod; chybějící věc se pak doplní v kartě a faktické verzi, ne ve filtru.
- **`ekonomicke-hry-zaverecny-prepis-SKILL-v0.3.md`** — NÁVRH 0.3; POBALTÍ PODLE NĚJ ONDŘEJ PŘIJAL I S CÍLEM (1. 12. 2026 večer: „toto už se povedlo“; před půlnocí o cíli: „toto je už super… kdyby se takto tvořily všechny regiony, tak jsem spokojený“); v noci na 2. 12. 2026 jím prošly všechny ostatní regiony a čekají na jeho čtení; má modul pro cíl regionu, u daní „co za ně lidé dostávají“ a od 2. 12. pravidla „dva pohledy na výsledek se v jedné větě nemíchají“, „úprava koordinátora jde přes kontrolu faktů“, „úvod kola i cíle je mimo první region jedna věta bez prozrazování“, „představa, ze které část platí a část ne, zazní celá a rovnou“ (obě z Ondřejova čtení Střední Evropy 2. 12.: „fakt veliký pokrok“) a „hlavní věc z karty země musí zaznít“ (Ondřej 1. 12. 2026: „Potřebuju, aby z toho vznikl… čtvrtý završující skill“; od verze 0.3 krátký skill pro psaní odstavce ze zadání: o obsahu rozhoduje před psaním zadání odstavce z karty země, pointa stojí hned za místem, tři pravidla výkladu: říct, co převážilo; dvě „kapsy“ do jedné věty; kam peníze tečou; vzor je výběr sedmi odstavců podle druhu výkladu v `references/zaverecny-prepis-vzor-vyber-podle-logiky.md`): závěrečný krok hlasu regionu. Nemění, o čem se mluví, ale jak: odstavec jde v pořadí místo v kole, hlavní důvod se jmény, proč to produktivitu zvedlo, teprve potom rozdíl proti zemi před ní a uzávěr se soudem; vysvětluje se, co věc znamená, ne z čeho se skládá; žádné podíly, přepočty ani věty pro kontrolory. Hlavním vodítkem je vzor z Ondřejových přepisů prvního a druhého kola (`references/zaverecny-prepis-vzor-kolo1-skandinavie-benelux.md` a `…-kolo2-…`: jak to vypadat nemá, jak to vypadat má, co mu vadilo), který roste s každou jeho opravou. Od verze 0.2 (po jeho přepisu druhého kola: „pořád to je strašně divácky nepříjemné… vidím tam i takové chyby rozsudku“): pisatel nedostává starý text, ale fakta v heslech, a píše odstavec od nuly; v kolech o produktivitě se říká „produktivita“, ne „výkon“; věta nesmí být telegram ani vata a smí jen obraty, které Čech opravdu říká; země v kole spojuje společná nit, ne mechanické pořadí; soud v uzávěru se řídí podkladem z dat (velikost odstupu, jízda proti zemím s podobným startem), místo v regionu samo soud není. Po tomto kroku smí kontrola faktů jen škrtnout nebo zjednodušit, ne přidat výhradu ani vrátit číslo. Předchozí tři kroky se nemění.
- **`voiceover-cestina-SKILL-v1.0.md`** — ČESKÁ JAZYKOVÁ VRSTVA, NA ZKOUŠKU (Ondřej rozhoduje vkus; 2026-09-15, z rešerší R1/R2 a ze slepého porovnání dvou verzí voiceoveru ep_003). Není to writer ani přepis: **omezený druhý průchod** nad hotovou skillovou verzí — mapa bodových oprav jazyka (`scripts/voiceover_apply_replacements.py`), zámek číslovek a hedgí (`scripts/voiceover_cestina_detektory.py --pred`, exit 0), INFO rozdíly kvalifikátorů/první osoby/zesilovačů, čerstvá kontrola, pak standardní slepé čtení + viewer review. §15.1 = pravidla, která obstála (nominalizace → sloveso, aktér místo pasiva, réma na konec, dvojtečka → spojka ne tečka, „kam“, genitiv po „dost“ a u kvantity, statistická jednotka není fyzický objekt); §15.2 = tvrdé zákazy (hodnotící přívlastek u čísla, první osoba u verdiktu, škrtnutý kvalifikátor, změněná kauzální spojka, přidaný fakt, přejmenovaný pojem série, dvojtečka → tečka); §15.4 = otázky vkusu pro Ondřeje (vrstva postoje, první osoba, průvodcovské vazby, nocleh/startér).
- **`voiceover_skill_v_9_2.md`** — LEGACY craft base (v9.x formát bez živého závodu). ⚠ v19/v20 voiceovery napsané podle v9.2 (FINAL_voiceover_v19, první FINAL_voiceover_v20) NEJSOU stylový kanon — Ondřej 2026-07-31: „absolutně nepoužitelný styl"; slouží jen jako zdroj kauzálních formulací.
- **`voiceover-review-skill-v2_4.md`** — Recenzuje voiceover z osy analytické hloubky, kreativní kvality, UI synchronizace a týmové validace.
- **`voiceover-creative-control-v2_3.md`** — Kontroluje a opravuje kreativní kvalitu (pomlčky, vzorce, dynamika, neutralita, VO=✓ ochrana, týmové úvody).
- **`voiceover-to-factor-cards-stage-SKILL-v1.0.md`** — Vizuální handoff bloků 2/3: country stage panorama + factor-card kartičky (locked diorama styl, assembler gate). Pro v18 reason-first packy platí tails addendum (canonical výběr z `output/tails`, počty dle analýzy, ne 3+3).
- **`section-14-1-elevenlabs-tts.md`** — TTS generování + word-level timestamps (ElevenLabs API). Od 1. 10. 2026 jediný hlas `Cak3fRkQmNTeK1EmSkdA` (klon Ondřejova hlasu) a jediný model `eleven_v4` (Eleven v4), oddíl „Závazný hlas a model“. Od 1. 12. 2026 se angličtina nechává v přirozeném tempu hlasu, asi 170 slov za minutu (oddíl „Tempo anglického hlasu“).
- **`remotion-skutecny-obraz-sport-SKILL-v1.0.md`** — AKTIVNÍ edit zemí ve fotorealistickém stylu (Ondřej 23. 9. – 8. 10. 2026, prototyp Belgie `be6-real`): skutečné fotky a autentická videa přes celý obraz s pohybem, tempo do 2 s, co nejméně textu (ikony, vlajky, čísla), sportovní grafika s pevnými zónami (karta kola, graf míst proti průběžnému lídrovi, faktory 0–100 v barvě pásma pod sebou, velké průhledné panely ve výsledcích), mapy s vlajkami v hranicích států, moderní hudba po blocích. Pro bloky zemí nahrazuje grafiku z v7_4; diorama z kódu odloženo.
- **`remotion-skill-v7_4.md`** — Remotion editační instrukce v7.4 (frame-accurate, percentile bars, TeamBanner, TeamLeaderboard, component registry, timestamps sync, týmová episode struktura).
- **`intro-part1-trademark-startlist-SKILL-v1.0.md`** — LOCKED pixel-exact spec pro Part 1 úvodu (`INTRO_trademark`): keyovaný „blueprint" Economic Games trademark reveal přes B-roll + 27-country START LIST (15+12). Série-level, indikátor-agnostické; mění se jen B-roll. Reference: `ekonomicke-hry-remotion/src/IntroPrototype.tsx` (frames 0–452). Episode-name end card do Part 1 NEPATŘÍ. ⚠ Logo pod právní revizí (podobnost s olympijskými kruhy) — viz LEGAL CAUTION.
- **`intro-part2-teaser-storywindow-SKILL-v1.0.md`** — LOCKED spec pro Part 2 úvodu (`INTRO_teaser`, upoutávka): B-roll + velké navy-glass okno „FIVE MYSTERIES" s featured Codex character-diorama obrázkem přepínaným per VO beat + thumbnail board. Struktura locked, obsah (záhady/obrázky/hooky/VO/B-roll) per-epizoda. Finál = všech 5 obrázků; „?" karta jen fallback. Brand mark = nové NE-olympijské logo (ne rings badge). Reference: `src/IntroPart2Teaser.tsx` (composition `ep1-intro-part2`).
- **`thumbnail-figurine-row-SKILL-v1.0.md`** — Univerzální YouTube thumbnail (gpt-image-2, 16:9): zamčený handmade figurine-row styl (vítězný v3 směr z ep_001 dle Ondřejovy reference) + rozhodovací postup per epizoda (4 role zemí: šampion/dno/paradox/twist, grimasy z kartičkové škály, rekvizity po kolena vázané na indikátor, 2slovné ALL-CAPS labely). Létající ostrůvky a terasovité krajiny = zamítnuté slop směry, neopakovat.
- **`intro-part3-explainer-SKILL-v1.0.md`** — GENERATIVE BRIEF pro Part 3 úvodu (`INTRO_explainer`): vysvětlení zkoumaného indikátoru. Zamčený rámec (navy-glass olympijské „discipline-briefing" okno + identita + sync na VO + 100% Remotion / žádné generované panely + žádné rings logo) a zamčená **3-aktová kostra (01 THE RULE / 02 THE METRIC / 03 THE STAKES)**; ale grafika UVNITŘ každého aktu je **generativní per indikátor** (discovery procedure + paleta vzorů + laťka kvality + worked example). NEKopírovat ep1 wage grafiku — ODVODIT. Reference: `src/IntroPart3Explainer.tsx` (composition `ep1-intro-part3`).

### Legacy skills
- `CURSOR_MASTER_TEMPLATE_v2.md` — Starší master template pro batch generování
- `pipeline-orchestration-SKILL-v1.md` — Předchozí verze orchestrace (nahrazena v2)
- `european-economy-analysis-v10.0.md` — Předchozí verze analýzy (nahrazena v14.0)
- `european-economy-analysis-v12.0.md` — Předchozí verze analýzy (nahrazena v14.0)
- `european-economy-analysis-v13.0.md` — Předchozí verze analýzy (nahrazena v14.1)
- `european-economy-analysis-v14.0.md` — Předchozí verze analýzy (nahrazena v14.1)
- **Staré voiceover verze** → přesunuty do `05_epizode_packs/_skills/_legacy/` (voiceover skill v7.2–v9.0 + obě v9.1 addenda, review v2.1–v2.3, creative-control v2.1–v2.2, voiceover-to-cursor v8.0). Aktuální závazný writer určuje active_pipeline_stack.json: živý závod v10 plus společná vrstva kvality z 2026-09-06. Starší v9.x jsou historický craft base.
- `remotion-skill-v7_2.md` — Předchozí verze Remotion (nahrazena v7.4)
- `script-to-broll-prompts-SKILL-v2.0.md` — Předchozí verze B-roll (nahrazena v2.1)
- `research-agent-SKILL-v1.0.md` — Předchozí verze research agenta (nahrazena v2.0)
- `script-to-broll-prompts-SKILL-v1.3.md` — Předchozí verze B-roll (nahrazena v2.0)
- `script-to-broll-prompts-SKILL-v2.0.md` / `v2.1` — Fotorealistické B-roll obrázkové prompty — **CELÁ LINIE VYŘAZENA** (broll = stock video; obrázky = stage + kartičky). Netvořit podle nich.
- `_legacy/broll-prompt-generator/` — bývalý Claude Code skill na fotorealistické prompty (Nano Banana 2) — archivován 2026-07-17, nepoužívat.

## Struktura složek

```
05_epizode_packs/
├── _skills/              ← AI instrukce (skills pro generování)
├── _template/            ← Šablona pro nové epizody
└── ep_XXX_<název>/       ← Konkrétní epizoda
    ├── input/
    │   ├── data_spec.md          ← Vstup od uživatele (zdroje dat, indexy)
    │   ├── raw_data.md           ← Stažená data (27 zemí)
    │   ├── metadata.json         ← Zdrojové informace o datech
    │   ├── FINAL_analysis.md     ← Analytický brief
    │   └── data.json             ← UI data pro Remotion (auto-generováno Analyst)
    ├── output/
    │   ├── voiceover_draft_v1.md        ← První draft scriptu
    │   ├── review_report.md             ← Analytická recenze
    │   ├── voiceover_cc_rewrite.md      ← CC přepis
    │   ├── FINAL_voiceover.md           ← Finální script
    │   ├── broll_prompts.json           ← B-roll prompty (JSON)
    │   └── remotion_edit.json           ← Remotion edit instrukce
    └── audio/
        ├── {ISO2}_{block}.mp3           ← TTS audio per blok
        └── {ISO2}_{block}_timestamps.json ← Word-level timestamps

06_generated_images/
└── ep_XXX_<název>/
    ├── {ISO2}_{SEQ}_{location}.png  ← B-roll obrázky (Nano Banana 2)
    └── manifest.json                ← Status generování

.claude/agents/                      ← Agentní definice (8 rolí)

scripts/
├── imagen3_pro_generator.py  ← API wrapper (Nano Banana 2 + Pro)
├── generate_cz_images.py     ← Legacy: base layers
└── generate_cz_overlays.py   ← Legacy: overlays s transparentním bg
```

## Workflow: Nová epizoda (agentní tým)

Viz `pipeline-orchestration-SKILL-v3.md` a `active_pipeline_stack.json` pro kompletní workflow.

Stručně:
1. **Data Collection** (Researcher: Fáze 1a centrální DB + Fáze 1b národní úřady) → Checkpoint 1
2. **Analytical Brief** (Analyst) → Checkpoint 2
3. **Voiceover Script** (Writer → Reviewer → Writer rewrite) → Checkpoint 3
4. **TTS Generation** (Tech Executor) → automaticky
5. **B-Roll Prompts** (Visual Designer) → Checkpoint 4
6. **Image Generation** (Tech Executor) → Checkpoint 5
7. **Remotion Edit** (Remotion Architect) → Checkpoint 6
