# Stöd & Motstånd

En hemsida som visar stöd- och motståndsnivåer för alla aktier i S&P 500, med candlestick-graf, nivåtabell, klassiska pivotpunkter och long-signaler.

## Så räknas nivåerna
1. **Svängpunkter**: en dag räknas som svängtopp/-botten om dess högsta/lägsta är högst/lägst inom ±N dagar (*Känslighet*).
2. **Zoner**: svängpunkter som ligger inom *Zonbredd × ATR(14)* från varandra slås ihop till en nivå.
3. **Styrka**: fler träffar och färskare träffar väger tyngre. Nivåer under kursen är stöd, över är motstånd.
4. **Pivotpunkter** (P, R1–R3, S1–S3) räknas från förra dagen, veckan eller månaden.

## Bättre nivåer
- Svängpunkter grupperas mot gruppens snitt och närliggande grupper slås ihop.
- Varje svängpunkt väger efter färskhet, volym (relativ volym) och om den syns även på längre sikt (3× svängfönstret).
- **Respekterad %**: hur ofta kursen vände i zonen jämfört med hur ofta den stängde igenom.
- **Rollbyte**: nivåer som varit både stöd och motstånd får bonus.
- Nivåerna visas som zoner (övre/undre kant) i grafen och tabellen.

## Stoploss och take profit
Handelsplanen visar köp, stoploss och TP1–TP3 med avstånd i % och R-multipel, för en aktiv signal eller annars för köp på senaste kurs.
- **Stoploss**: under stödzonen (standard) eller 1,5 / 2 / 3 × ATR under köpet.
- **Take profit**: nästa tre motstånd (fylls på med R-multiplar om det saknas motstånd) eller 1R / 2R / 3R.
- Varje historisk signal följs upp: vilka TP som nåddes innan stoploss.

## Strategier (från backtest)
`scripts/backtest.js` testar tusentals kombinationer av filter på alla aktier. Strategierna valdes på 122 aktier med data före 2025; siffrorna nedan är kontrollen på alla ~506 aktier i S&P 500 med data från 2025. Arbetsflödet *Backtest av signalerna* kör det i GitHub Actions.

| Strategi | Regler | Vinst (TP1 före SL), kontroll | Snitt per affär |
|---|---|---|---|
| **Utbrott med volym** (standard) | Utbrott, volym ≥ 1,8 × snitt, stängning i översta fjärdedelen av dagen, nivå respekterad ≥ 60 %, SL 3 × ATR, TP 1R/2R/3R | 52 % | +0,10 R |
| Studs på stöd | Studs, kurs över SMA 50, stängning i övre halvan, nivå respekterad ≥ 60 %, RSI ≤ 70, SL 3 × ATR, TP nästa motstånd | 61 % | +0,04 R |
| Ursprungliga reglerna | Utbrott + studs, kurs över SMA 50, SL under stödzonen, TP nästa motstånd, R/R ≥ 1 | 37 % | +0,04 R |

Historiskt resultat är ingen garanti. Courtage och slippage är inte medräknat.

## Signaler
Signalerna utvärderas på dagens stängning mot nivåerna som fanns dagen innan (ingen framåtblick):

| Signal | Typ | Regel |
|---|---|---|
| Long | Utbrott | Stänger över ett motstånd med minst ¼ ATR marginal |
| Long | Studs på stöd | Dagens lägsta når stödzonen, stänger över stödet, grön dag |

- **Trendfilter** (valbart): signaler bara när kursen ligger över SMA 50.
- **Minsta risk/belöning** filtrerar bort signaler med för litet mål i förhållande till stoppet.
- Varje historisk signal följs upp (mål nått, stoppad eller aktiv) och sidan visar träffsäkerhet och snitt-R för perioden.
- **Signalöversikten** skannar alla aktier i listan efter färska signaler.

Allt räknas i webbläsaren, så reglagen uppdaterar direkt.

## Data
- **Alla aktier i S&P 500** hämtas automatiskt. Listan över bolag hämtas från [datasets/s-and-p-500-companies](https://github.com/datasets/s-and-p-500-companies) vid varje körning, så ändringar i indexet följer med. `sp500.csv` är en reservkopia.
- `watchlist.txt` är för **extra** aktier utanför S&P 500.
- GitHub Actions (`.github/workflows/pages.yml`) hämtar 5 års dagsdata med `yfinance` varje vardagskväll, räknar fram signalöversikten i förväg (`scripts/scan.js`) och publicerar sidan på GitHub Pages.
- Du kan också ladda upp en egen CSV (kolumner: Datum, Öppning, Högst, Lägst, Stängning, Volym; engelska namn fungerar också).

## Kom igång
1. Slå ihop koden till `main`.
2. Gå till **Settings → Pages** och välj **Source: GitHub Actions**.
3. Kör arbetsflödet manuellt en gång (**Actions → Uppdatera data och publicera hemsidan → Run workflow**).

Lokalt:
```bash
pip install yfinance
python scripts/fetch_data.py
cd site && python -m http.server 8000   # öppna http://localhost:8000
```

*Endast i informationssyfte, inte investeringsrådgivning.*

---

# Matchlabbet (fotboll)

`site/fotboll/` är en hemsida som analyserar alla matcher i 33 europeiska fotbollsligor, Champions League, Europa League, Conference League och sex nationella cuper: chanser och rättvisa odds för alla vanliga spel, lag- och domarstatistik, spelförslag och en lappbyggare. Den publiceras på samma GitHub Pages-sida under `/fotboll/` (länk finns uppe till höger på aktiesidan).

## Vyer
| Vy | Innehåll |
|---|---|
| **Matcher** | Kommande matcher per dag och liga: chans till 1/X/2, odds, över 2,5 och båda lagen gör mål. Grönt odds = spelvärde. |
| **Matchsida** | Alla spel (1X2, dubbelchans, mållinjer, båda gör mål, lagmål, första halvlek, hörnor, kort, asiatiskt handikapp) med chans, rättvist odds, odds och värde. Lagjämförelse hemma/borta, form, inbördes möten och domare. |
| **Spelförslag** | Alla spel på alla kommande matcher, filtrerbart på marknad, chans, odds, värde, dag och liga. Snabbval: värdespel, säkra spel, mål, båda gör mål, hörnor, kort. |
| **Lappar** | Värdelappar hos ditt spelbolag (Bet365 eller bwin) och värdesinglar, med föreslagen insats efter din spelkassa (¼ Kelly, högst 3 %). Bygg egna lappar med ditt spelbolags odds. Sparade lappar rättas automatiskt, och "Din statistik" visar resultat och stängningsvärde. |
| **Lag** | Sorterbar tabell över alla lag (översikt, mål, hörnor och kort, resultat om man spelat varje match) med uppdelning alla/hemma/borta/senaste 6. Lagsidor med all statistik, sviter och matchlista. |
| **Domare** | Kort per match, kortfaktor mot ligasnittet, över 3,5/4,5 kort, fouls, mål och hemmavinster, plus kommande uppdrag. |
| **Ligor** | Europacuper, ligor och cuper: tabell, snitt, senaste resultat (med hörnor, kort, skott och bollinnehav) och topplistor. |
| **Modell** | Hur chanserna räknas och hur de har träffat i backtestet. |

## Så räknas chanserna
1. **Statistikmodell (Dixon–Coles):** anfalls- och försvarsstyrka per lag från mål blandat med xG (eller skott på mål där xG saknas), två säsonger bakåt med halveringstid 180 dagar. Nyuppflyttade lag startar svagare, nedflyttade starkare.
2. **Marknaden:** snittoddsen för 1X2 och över/under 2,5 räknas om till förväntade mål utan spelbolagens marginal.
3. **Kombination:** vikten mellan modell och marknad väljs i backtestet på förra säsongen och kontrolleras på den nuvarande. Hittills har oddsen träffat bättre än statistikmodellen ensam (log-loss 1,005 mot 1,025), så vikten för modellen är 0 och chanserna för mål och resultat bygger på marknaden. Modellens egen bedömning visas ändå på matchsidan.
4. **Hörnor och kort:** lagens snitt för och emot i förhållande till ligasnittet, negativ binomialfördelning. Korten justeras med domarens kortfaktor.
5. **Cuper:** en gemensam modell över alla lag i alla tävlingar. Europacupmatcherna och cupmatcherna mellan divisioner knyter ihop ligorna, så lag från olika länder går att jämföra. Hörnor och kort räknas på samma sätt, där varje match jämförs med sin egen tävlings snitt.

**Värde** = chans × odds − 1. Spel som saknar odds i datan (t.ex. båda gör mål, hörnor, kort) visar ett uppskattat odds med ≈; jämför rättvist odds med ditt spelbolag.

Backtestet (`scripts/fotboll/build.py`) skattar om modellen varje vecka på matcherna före och tippar veckans matcher. Spel med minst 3 % värde mot bästa odds och odds upp till 5 gav +7 % förra säsongen (707 spel) och +9 % hittills i år (169 spel). Utan oddstak blev det förlust. Säkra spel (chans ≥ 70 %) gick in lika ofta som bedömt men gav −2 % till snittodds. Inget av detta är en garanti.

## Lappstrategi
En lapp läggs hos ett spelbolag, så strategierna testas med odds från ett och samma bolag (eller det högsta av Bet365 och bwin, spelat som singlar). Det rättvisa priset räknas från snittoddsen med power-metoden, som tar mer av marginalen från långa odds. Den träffade bättre än att dela marginalen lika (log-loss 1X2 1,0021 mot 1,0030 och 0,9836 mot 0,9859) och tog bort falska värdespel på långa odds. Resultat i huvudligorna (förra säsongen / innevarande):

| Strategi | Resultat | Stängningsvärde | Slog stängningsoddset |
|---|---|---|---|
| Säker dubbel/trippel (högst chans), Bet365 | −13 till −15 % / −9 till −14 % | −2 till −3 % | 24–30 % |
| Värdesinglar, Bet365 eller bwin | +20 % (19 spel) / +6 % (16 spel) | +6,5 % / +4,9 % | 68 % / 75 % |
| Värdesinglar, bästa odds | +15 % (224 spel) / −12 % (68 spel) | +6,6 % / +13,8 % | 74 % / 84 % |

Stängningsvärdet (oddset jämfört med marknadens rättvisa pris vid avspark) säger mest om en strategi går plus i längden, eftersom resultatet på några hundra spel styrs av slumpen. Värdespel är få: några per månad hos ett enskilt bolag. Generatorn föreslår därför singlar med insats efter spelkassan (¼ Kelly, högst 3 %), och dubblar bara när samma bolag har två värdespel.

## Data
- [football-data.co.uk](https://www.football-data.co.uk): resultat, halvtid, skott, hörnor, kort, fouls, xG, domare (England och Skottland) och odds för 22 huvudligor (tre säsonger), resultat och stängningsodds för 10 extra ligor, samt kommande matcher med odds.
- ESPN:s öppna API (`scripts/fotboll/espn.py`): Champions League, Europa League, Conference League, FA-cupen, Ligacupen, Copa del Rey, DFB-Pokal, Coppa Italia, Coupe de France och Eerste Divisie; hörnor, kort, skott, fouls och halvtid för Sverige, Norge, Danmark, Österrike och Ryssland; bollinnehav; spelschemat en vecka framåt med odds från DraftKings. Lagen paras ihop med football-data genom att jämföra matcher samma dag med samma resultat.
- Schweiz, Polen, Rumänien, Finland och Irland har bara resultat och odds, eftersom ingen gratis källa har mer.
- GitHub Actions bygger datan varje morgon och tisdag/fredag eftermiddag (nya odds) i samma arbetsflöde som aktiesidan.

Lokalt:
```bash
pip install numpy
python scripts/fotboll/build.py          # hämtar data och bygger site/fotboll/data/
python scripts/fotboll/build.py --tune   # jämför modellinställningar i backtestet
cd site && python -m http.server 8000    # öppna http://localhost:8000/fotboll/
```

*Statistik och sannolikheter, inga garantier. Spela bara för pengar du har råd att förlora. 18 år. Stöd: [stodlinjen.se](https://www.stodlinjen.se), 020-81 91 00.*

---

# Signalbot (Nasdaq 100 och guld)

`site/trading/` visar köp- och säljsignaler för **Nasdaq 100** och **guld** på sju tidsramar: dag, 4 timmar, timme, 30, 15, 5 och 1 minut. Alla tidsramar kombineras innan en signal skickas, och varje kombination testas med walk-forward så att man ser om den faktiskt hade fungerat. Sidan publiceras under `/trading/`, och boten kan skicka signaler till Telegram eller Discord.

## Data
| Tidsram | Källa | Historik hos Yahoo |
|---|---|---|
| Dag | `^NDX` / `GC=F` | 15 år (begränsat i koden) |
| 4 timmar, timme | `NQ=F` / `GC=F`, timdata (4 h byggs av timdata) | 2 år |
| 30, 15, 5 min | `NQ=F` / `GC=F`, 5-minutersdata | 60 dagar |
| 1 min | `NQ=F` / `GC=F` | 30 dagar |

Nasdaq under dagen tas från terminen NQ=F, som handlas nästan dygnet runt precis som CFD:n US100. Spread och slippage dras med 2,5 punkter (Nasdaq) och 0,6 dollar (guld) per affär.

## Strategier
Fem regelbaserade strategier, åt båda hållen (long och short):

| Strategi | Regel |
|---|---|
| Trendföljning | EMA 20 korsar EMA 50 i samma riktning som EMA 200, ADX > 20 |
| Utbrott | Stänger över 20-bars högsta / under 20-bars lägsta, EMA 50 rätt sida om EMA 200 |
| Rekyl i trend | Upptrend och RSI 14 vänder upp över 40 (spegelvänt för short) |
| MACD-vändning | MACD korsar signallinjen under nollan (long) / över nollan (short), rätt sida om EMA 200 |
| Översåld/överköpt | RSI 2 < 10 i upptrend, eller > 90 i nedtrend |

Inträde på nästa bars öppning. Stoploss 1,5 / 2 / 3 × ATR och mål 1 / 1,5 / 2 / 3 R väljs per strategi och tidsram. Når en bar både stopp och mål räknas det som stopp.

## Kombination av tidsramar
En signal tas bara när de **två närmast högre tidsramarna** inte är i motsatt trend och minst en av dem går åt samma håll (trend = kurs och EMA 50 över/under EMA 200). En köpsignal på 5 minuter kräver alltså att 15 och 30 minuter inte är i nedtrend. Bara högre staplar som redan stängt räknas, så det finns ingen framåtblick. Sidan visar också en samlad signal över alla sju tidsramar.

## Walk-forward: fungerar det?
Första 40 % av datan är inlärning, resten delas i 6 perioder. Före varje period väljs stopp, mål, break-even, filterläge och strategier bara på data före perioden, och sedan handlas perioden. Det görs både utan och med filtret för högre tidsramar. Resultat med filter (körning 27 nov 2026, 1 % risk per affär):

| | Testat | Affärer | Snitt R | PF | t | Resultat | Max öppna | Notiser |
|---|---|---|---|---|---|---|---|---|
| Nasdaq 100, dag | 9 år | 195 | +0,35 | 1,60 | 2,8 | +68 % | 5 | ja |
| Nasdaq 100, 4 h | 1,4 år | 74 | −0,20 | 0,68 | −1,6 | −15 % | 4 | nej |
| Nasdaq 100, timme | 1,4 år | 286 | +0,03 | 1,05 | 0,4 | +9 % | 4 | nej |
| Nasdaq 100, 30 / 15 / 5 / 1 min | 18–40 dagar | 58 / 114 / 304 / 372 | −0,02 / +0,05 / +0,04 / −0,01 | | under 0,4 | | | nej |
| Guld, dag | 9 år | 82 | +0,45 | 2,04 | 2,6 | +37 % | 2 | ja |
| Guld, 4 h | 1,4 år | 126 | +0,38 | 1,71 | 2,7 | +48 % | 4 | ja |
| Guld, timme | 1,4 år | 255 | +0,45 | 1,98 | 4,4 | +116 % | 6 | ja |
| Guld, 30 / 15 / 5 / 1 min | 18–40 dagar | 53 / 99 / 104 / 311 | +0,23 / +0,13 / +0,08 / 0,00 | | 0,0–1,1 | | | nej |

t-värdet visar hur säkert snittet är skilt från noll. Under 2 kan resultatet lika gärna vara tur. *Max öppna* är flest affärer öppna samtidigt: med 1 % per affär kan risken då vara 4–6 % på en gång.

## Granskning av backtestet (27 nov 2026)
Varianterna testades med walk-forward på samma data. Siffror = snitt R per affär med filter.

| Ändring | Effekt | Beslut |
|---|---|---|
| **Gap-fyllning:** öppnar kursen bortom stoppet fylls affären på öppningen, inte på stoppnivån | Ärligare, något sämre (Nasdaq dag +0,37 → +0,35, guld timme +0,37 → +0,34) | **Infört**, det gamla testet var för snällt |
| **Break-even:** stoppet flyttas till inträdet efter +1R | Bättre för guld, sämre för Nasdaq | **Infört som val** i walk-forward |
| **Strikt filter:** båda högre tidsramarna måste gå åt samma håll | Bättre för guld timme (+0,47), annars lika eller sämre | **Infört som val** i walk-forward |
| Tillsammans, valt per period | Guld timme +0,34 → +0,45 (t 3,6 → 4,4), guld dag +0,43 → +0,45, övriga ungefär lika | **Standard** |
| Handelstider (Nasdaq 13–20, guld 7–20 UTC) under 1 timme | Sämre nästan överallt, färre affärer | Inte infört |
| En affär åt gången per tidsram | Mindre nedgång (guld 4 h 22R → 8R) men färre affärer och lägre t-värde | Inte infört, *Max öppna* visas i stället |

Kvar att känna till: Yahoo har bara 30–60 dagars data för tidsramar under en timme, så de testerna är korta. Terminerna (`NQ=F`, `GC=F`) har små hopp när kontraktet byts. Ränta för att ligga över natten (CFD) räknas inte.

## Live-uppdatering av hemsidan
`trading-bot.yml` kör boten **varje minut**: en körning håller på i 55 minuter och räknar om signalerna varje minut. Schemat startar en ny körning var 15:e minut, och den väntar i kön tills den förra är klar. Det behövs eftersom GitHub ofta hoppar över täta scheman. Köade körningar som inte behövs avbryts av GitHub och syns som *cancelled* under Actions, vilket är normalt.

Varje minut läggs färska signaler på grenen **`trading-data`** (en enda commit som skrivs över). Sidan `/trading/` hämtar dem varje minut via GitHubs API (högst 1 minut gammalt; raw.githubusercontent.com används som reserv men kan vara 5 minuter gammalt) och ritar om när något är nytt. Zoom, vald tidsram och scrollläge behålls. Överst visas när boten senast räknade och när senaste kursen kom. När marknaden är stängd (t.ex. helg eller kvällar i USA:s helgdagar) står det *marknaden stängd*.

De tunga testerna sparas i Actions-cachen och räknas om en gång i timmen (dagsgrafen två gånger per dygn). En körning tar därför några sekunder.

Lokalt i realtid (varje minut):
```bash
python scripts/trading/build.py --notify --loop 60 &
cd site && python -m http.server 8000      # sidan uppdateras av sig själv
```

## Notiser till Telegram eller Discord
En signal skickas bara om
1. tidsramen klarat walk-forward-testet med filter (minst 30 affärer, PF ≥ 1,1, t ≥ 2),
2. strategin används på tidsramen,
3. de högre tidsramarna stämmer när signalen kommer, och
4. signalen är färsk (högst 20 minuter, minst en och en halv bar).

Varje notis visar kurs, stoploss, mål, om stoppet ska flyttas till inträdet vid +1R, de högre tidsramarnas trend, trenden på alla sju tidsramar och testresultatet. Testet görs om vid varje körning, så en kort tidsram börjar skicka notiser om den klarar kraven senare.

Arbetsflödet `.github/workflows/trading-bot.yml` kör boten var 5:e minut på vardagar (schemalagda arbetsflöden körs bara på `main`). GitHub startar schemalagda jobb med några minuters fördröjning, så för 1- och 5-minuterssignaler i realtid kör du boten på en egen dator eller server:
```bash
python scripts/trading/build.py --notify --loop 60
```

Lägg in under **Settings → Secrets and variables → Actions** (eller som miljövariabler lokalt):
- **Telegram:** skapa en bot hos [@BotFather](https://t.me/BotFather), skicka ett meddelande till den och hämta ditt chatt-id (t.ex. via `https://api.telegram.org/bot<TOKEN>/getUpdates`). Spara `TELEGRAM_BOT_TOKEN` och `TELEGRAM_CHAT_ID` som secrets.
- **Discord:** Kanalinställningar → Integrationer → Webhooks → Ny webhook. Spara adressen som secret `DISCORD_WEBHOOK_URL`.
- Valfritt: variabeln `SITE_URL` (länk i meddelandena) och `NOTIFY_WINDOW_MIN` (hur gamla signaler som skickas).

Hemsidan läser färska signaler var 5:e minut (se *Live-uppdatering*).

Lokalt:
```bash
pip install yfinance numpy pandas
python scripts/trading/build.py            # bygger site/trading/data/signals.json
python scripts/trading/build.py --notify   # och skickar nya signaler
python scripts/trading/build.py --demo     # syntetisk data, utan nätverk
cd site && python -m http.server 8000      # öppna http://localhost:8000/trading/
```

*Endast i informationssyfte, inte investeringsrådgivning. Handel med hävstång kan ge förluster större än insatsen.*
