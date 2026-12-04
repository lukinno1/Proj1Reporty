# Univerzálny priemyselný report — dokumentácia

## 1. Základná štruktúra

- **Časový rámec** — filter podľa dní, týždňov, mesiacov
- **Jeden dátový model, jeden template** — mení sa len typ vizualizácie
- **Tri vrstvy:**
  1. Súhrn — KPI karty, šípky hore/dole oproti predchádzajúcemu obdobiu
  2. Detail — časový rad s grafom a tabuľkou, prepínanie typov grafov
  3. Rozbor — rozpad na dimenzie, filtre, drill-down od celku po riadok

## 2. Typy grafov

| Typ | Os X | Os Y | Použitie |
|---|---|---|---|
| Číarový (line) | čas | hodnoty | trendy v čase |
| Stĺpcový (bar) | kategórie/čas | hodnoty | porovnanie intervalov |
| Plošný (area) | čas | hodnoty | kumulatívne objemy |
| Bodový (scatter) | hodnota 1 | hodnota 2 | rozptyl, outliery, korelácia |
| Bublinový (bubble) | X | Y | veľkosť = 3. dimenzia, farba = 4. dimenzia |
| Koláčový (pie) | — | podiely | len málo kategórií |
| Waterfall | — | postupný rozpad zmeny |
| Heat mapa | dimenzia 1 | dimenzia 2 | dve dimenzie naraz |
| Radar | metriky | polygón | porovnanie entít v 4–5 kritériách |
| Treemap | hierarchia | veľkosť | náklady po oddeleniach |
| Sankey | toky | toky | odkiaľ peniaze idú kam |
| Box plot | — | min/medián/max | stabilita dát |
| Gauge (budík) | — | % z cieľa | dosiahnutie targetu |
| Sparkline | — | mini trend | v bunke tabuľky |
| Combo | čas | 2+ metriky | stĺpce + čiara naraz |
| Paralelné súradnice | metriky | lomené čiary | multidimenzionálna analýza |
| Stepped line | čas | hodnoty | diskrétne zmeny (schody) |
| Polar area | radiálna os | podiely | koláč s radiálnou osou |

## 3. Priemyselné špecifiká — hladiny

- **markLine** — horizontálne prahové čiary (horný/dolný limit), yAxis hodnota, dashed červená
- **visualMap** — sfarbovanie segmentov čiary mimo rozsahu (lte/gt podmienky)
- **Alarm bar** — červený pás pri prekročení, zelený pri norme
- **Notifikácie** — e-mail/SMS pri alarme, nie len farba

## 4. Dashboard prvky

- Live status panel — aktuálna hladina, posledný alarm s časom, sparkline trend
- Log udalostí — čo a kedy prekročilo limit, od najnovšieho
- Cursor sync — echarts.connect(), rovnaký groupId, synchronizovaný tooltip/dataZoom naprieč grafmi
- FIFO buffer — len posledných N bodov, staré sa vyhadzujú
- Event markers — ikonky na časovej osi (výpadok prúdu, otvorený ventil)
- Anotácie — vertikálne čiary s popisom udalostí
- Tooltips pri hoveri
- Export do PDF a Excel
- Automatický refresh dát v pozadí

## 5. Pokročilé funkcie

- Porovnanie období — rovnaký mesiac minulý rok, percentuálna odchýlka, farebné podfarbenie
- Uložené pohľady — filter + typ grafu ako preset
- Drill-through — klik na stĺpec → detailný report s rozpadom
- Scheduling — automatické generovanie a odosielanie e-mailom (deň/týždeň/mesiac) s PDF
- Verziovanie — snapshot dát k dátumu
- Prístupové práva — kto vidí ktoré hladiny

## 6. Implementačné poznámky

- ECharts: markLine v series, visualMap ako samostatný objekt v options
- Multi-chart linkage: myChart.group = 'group1'; echarts.connect('group1')
- Real-time: WebSocket stream, inkrementálne aktualizácie každých 500 ms
- Knižnice: ECharts 5, React 18, socket.io-client 4.x
