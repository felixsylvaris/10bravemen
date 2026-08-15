# Tiny Country: Econ Sim

## About
A small vibe-coded economic simulator of a tiny country. Contains GDP, wages (payment via market, not direct wages for now), trade, products, taxes, and death.

## Goal
Don't worry. Be happy. Make our pops prosperous.
- No unemployment.
- Grain for Everyone.
- Wine for Everyone.

---

## Board
The board has boxes, sliders, and pops.

### Boxes
Pops can be placed into boxes by point-and-drag or reclick. No cost to move pops (for now).

- **Unemployed box** — pops here do no work. They still eat.
- **Family box** — a pop placed here generates 1/15 child progress per turn. Once a full child is accumulated, we get +1 new pop, placed in the Unemployed box, and the counter resets to zero. Multiple pops can be placed in Family simultaneously.

### Land boxes
A 3x3 grid of land boxes is generated at game start. Each box can have a name and a fertility class, which defines crop yield. Frequency defines how often each fertility class appears when generating the grid.

| Class | Modifier | Frequency |
|---|---|---|
| 1 | -20% | 0.2 |
| 2 | -10% | 0.3 |
| 3 | 0% | 0.4 |
| 4 | +10% | 0.1 |
| 5 | +20% | 0.1 |

Only 1 worker can be employed in agriculture per box — no doubling up for double crops.

**Base production:**
- Grain: 10 per square
- Wine: 5 per square

**Production formula:**
```
Production = (Base + 5 * Tools?) * Fertility * (1 + 0.5 * Tech) * (1 + 0.1 * EduLevel)
```

**Tools:** each farm needs exactly 1 tool per turn. If the working pop has the tool price in their pocket, they buy it, and the tool bonus applies this turn only — tools are consumed through heavy use and must be rebought every turn.

**Game start:** all land boxes produce grain, each has 1 worker assigned. Remaining pop(s) start in Unemployed.

---

## Pops
Pops are persistent objects, can be named, and are immortal except for hunger-driven death (see below).

**Properties:**
- Favorite Sector: Grain, Wine, or Tools
- Edu Level: real-valued but counts at discrete thresholds (e.g. 0.8 counts as 0, 1.2 counts as 1). Levels: 0, 1, 2.
- Pocket: a money account, in coins.
- Feed status (see Morning Market below)

### Education
There is an Education box. Each pop placed there costs 1 coin per turn and gains 0.2 education per turn in a selected subject, chosen from a dropdown (e.g. Grain, Wine, Tools). Education is tracked per subject, e.g. `{Grain: [0, 0.2, 0.4, ...]}`. We start at all 0 level. Max edu level is 2 (so from 0,1,2) but for each category. We could have 2 in multiple categories, but it will take a while. 

### Tech
A dropdown lets us pick a research focus: Grain, Wine, Tools, or None. Each turn, 1/5 progress is made toward the next tech level in the chosen subject. There are 10 levels per subject. Research costs `1 + current_level` coins per turn. We start at 0,0,0 tech. 

---

## Economy

### Payment (no direct wages for now)
Society is modeled as free shopkeepers / homestead farmers — there is no separate wage/labor market yet. Instead:

- Production adds output directly to the **national stockpile** (goods are grown, not yet sold).
- Immediately after production, farmers sell their turn's output into the market and get paid: `output * local_price`, where `local_price` is the price as it stood after **last turn's** post-trade recalculation (turn 1: local_price = global price).
- This creates a deliberate one-turn lag between farmer income and consumer price — a farmer who overproduces this turn still gets paid at the old price; the glut only depresses price (and thus their income) starting next turn.

### Local price
```
Local Price = Base Price * Max(0.5, Min(2, EstimatedDemand / (Stockpile + 1)))
```
- `EstimatedDemand = pop_count * {Grain: 10, Wine: 5, Tools: 1}`
- The `+1` in the denominator prevents divide-by-zero; a stockpile of 0 correctly resolves toward the price ceiling (max scarcity).
- Local price is recalculated **once per turn**, after trade resolves. This same recalculated price is what farmers get paid at *next* turn, and what consumers pay *this* turn.
- Turn 1: local price = global price for all goods.

### International market
There is a single global market; goods teleport in/out, no logistics modeled.

**Global prices:**
- Grain: 10c
- Wine: 30c
- Tools: 30c

**Trade:** happens after production, before consumption. A Trade tab lets us choose quantity and direction (import/export) per good, settled at global price. Trade adjusts national stockpile, which then feeds into the local price recalculation.

### Taxes
- **Consumer tax:** each time a pop buys grain or wine, 20% of the transaction price is skimmed to the treasury; the remaining 80% is destroyed (not routed to the farmer — farmers were already paid at production).
- **Tools** are VAT-exempt — no tax on tool purchases.

### Social Spending
A pop can be tickboxed to receive 100 coins/turn, paid out of the treasury. If the treasury can't cover it, payment is skipped (or treasury goes negative, i.e. debt — pick one).

### GDP
```
GDP = Sum over goods of (World Price[good] * Our Production[good])
```
Displayed, but does nothing — an intentional joke mirroring how GDP works in real life.

---

## Turn Processing

1. Pops attempt to buy 1 tool per farm from the national stash (if affordable).
2. Production: land boxes generate output, added to national stockpile.
3. Farmers get paid for this turn's output at last turn's closing local_price.
4. Trade: import/export executes at global price, adjusting stockpile.
5. **Local price recalculated** from post-trade stockpile — this is the only recalculation this turn.
6. Morning Market (consumption) runs at this newly recalculated price.

### Morning Market (consumption)
Pops are scanned **in birth order** (fixed order — oldest pop first, newest last). This means in any shortage, the newest pops always absorb the scarcity first; founding pops are effectively insulated.

**Round 1:** each pop tries to buy 5 grain.
- Success → proceeds to Round 2.
- Failure → feed status = **-1 (hungry)**; national hunger meter -1.

**Round 2:** each pop tries to buy a second 5 grain, and wine (if affordable).
- Both succeed → feed status = **+1 (well-fed)**; no hunger meter effect, but counts toward the victory meter.
- Either fails → feed status = **0 (not hungry)**; no effect on hunger meter.

Local price is locked for the entire Morning Market — it does not recalculate mid-round or between rounds; only stockpile depletes as pops buy in sequence, and can hit 0 mid-round (remaining pops in that round simply can't buy).

Consumer tax (20%) applies to both rounds' grain and wine purchases.

### Hunger meter
- Starts at 100.
- Decreases by 1 for each pop with feed status -1 this turn (not a flat -1 total — it's -1 per hungry pop).
- Feed status 0 has no effect.
- Feed status +1 (well-fed) does **not** heal the meter — no banking surplus against future shortages.
- When the meter reaches 0: one random pop dies, meter resets to 100.

---

## Are You Winning, Pop?
Victory meter: 0/100.

Each turn, a pop earns +1 toward the victory meter if it simultaneously:
- has a job,
- has feed status +1 (well-fed: got 2x5 grain and wine).

Play continues after reaching 100 — no hard end state.

---

## System Summary (closed loops)
- **Tax → Treasury:** consumer purchases feed the treasury.
- **Treasury → Social Spending:** spending draws down what tax fills.
- **Production → Stockpile → Price:** output and trade drive local price via scarcity/glut.
- **Price → Farmer Income (lagged):** farmers paid at last turn's price.
- **Price → Consumer Affordability:** current price determines who eats.
- **Affordability → Hunger → Death:** shortfalls erode the hunger meter; it resets on death.
- **Affordability → Well-fed → Victory:** surplus consumption drives the win condition.
- **GDP:** tracked, displayed, deliberately inert.
- **No labor market:** farmer income is driven entirely by local_price × output; no separate wage mechanic for this version.
