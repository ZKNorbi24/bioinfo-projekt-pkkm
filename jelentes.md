# Kísérleti jelentés: Permutációs keresztezések összehasonlítása (TSP – Kárpát-medence)

## 1. Kísérleti beállítások
- **Feladat:** 16 Kárpát-medencei város közötti TSP körút optimalizálása (Haversine-távolság).
- **Ismert globális optimum (Held–Karp):** `1731.4 km`
- **Elvárt küszöbérték (+3%):** `1783.3 km`
- **Algoritmus paraméterek:** Populációméret (`POP = 60`), generációszám (`GENS = 300`), kiértékelési költségvetés (`18 000` kiértékelés/futás), elitizmus (`ELITE = 1`), versengő szelekció (`TOUR_K = 3`), keresztezési valószínűség (`PC = 0.9`), azonos inverziós mutáció (`PM = 0.2`).
- **Futtatások száma:** `30` független futás változatonként, rögzített véletlenszám-generátor kezdőértékekkel (`SEED = 42..71`).

---

## 2. Statisztikai összefoglaló (30 futás eredményei)

| Operátor | Legjobb (km) | Medián (km) | IQR (km) | Legrosszabb (km) | Sikerarány ($\le 1783.3\text{ km}$) | Átl. kiértékelés célig |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **OX** | 1731.45 | 1731.45 | 37.75 | 1938.98 | 29/30 | 2429 |
| **PMX** | 1731.45 | 1769.20 | 38.01 | 1788.38 | 26/30 | 2859 |
| **CX** | 1731.45 | 1769.20 | 37.75 | 1938.98 | 27/30 | 6000 |

---

## 3. Elvárt–Kapott ellenőrző táblázat

| Elvárt | Kapott | Teljesül-e | Magyarázat |
| :--- | :--- | :---: | :--- |
| Legjobb futás $\le 1783.3\text{ km}$ | **OX:** 1731.45 km (medián: 1731.45 km) | **Igen** | Eléri az optimum közeli körutat, a futások felénél is pontosan az optimumon végez. |
| Legjobb futás $\le 1783.3\text{ km}$ | **PMX:** 1731.45 km (medián: 1769.20 km) | **Igen** | Eléri az optimum közeli körutat, alacsony maximális hibával (`1788.38 km`). |
| Legjobb futás $\le 1783.3\text{ km}$ | **CX:** 1731.45 km (medián: 1769.20 km) | **Igen** | Eléri az optimum közeli körutat, de lényegesen lassabban konvergál. |
| Különbségek mediánban és boxploton | Medián: OX (`1731.45 km`) < PMX = CX (`1769.20 km`); IQR: ~`38 km` | **Igen** | A boxploton az OX mediánvonala az alsó kvartilisnél (`1731.45 km`), míg a PMX és CX mediánja a felső kvartilisnél (`1769.20 km`) helyezkedik el. |

---

## 4. Az eredmények értelmezése

A 16 Kárpát-medencei városra lefuttatott 30 független kísérlet alapján mindhárom vizsgált keresztezési operátor (OX, PMX, CX) sikeresen teljesítette az elvárt $\le 1783.3\text{ km}$-es küszöböt, sőt mindegyikük megtalálta a pontos $1731.45\text{ km}$-es globális optimumot is. A medián értékek és a konvergenciagörbék összevetése azonban jelentős teljesítménybeli különbségeket mutat a módszerek között. Az **OX (Order Crossover)** bizonyult a legeredményesebbnek: a `29/30`-as sikerarány mellett a mediánja is az optimumon (`1731.45 km`) maradt, és átlagosan mindössze `2429` kiértékelésre volt szüksége a cél eléréséhez, mivel hatékonyan őrzi meg a szomszédos városok relatív sorrendjét. A **PMX (Partially Mapped Crossover)** és a **CX (Cycle Crossover)** ugyan hasonló interkvartilis terjedelemmel (`38.01 km`, illetve `37.75 km`) zárt, ám a mediánjuk egy magasabb, `1769.20 km`-es lokális optimumon állapodott meg. Különösen szembetűnő a sebességbeli eltérés a **CX** esetében, amelynek átlagosan `6000` kiértékelés kellett a küszöb átlépéséhez (több mint kétszer annyi, mint az OX-nek), mivel a szigorúan abszolút pozíciókat örökítő ciklusos keresztezés TSP-nél gyakran széttöri a már kialakult jó részútvonalakat. Összességében az azonos inverziós mutáció mellett a relatív szomszédsági relációkat védő OX operátor nyújtotta a leggyorsabb és legstabilabb konvergenciát.