# Magic: The Gathering Card CSVs: Every Set Released in CSV Format

Clean, auto-updated CSV checklists for every Magic: The Gathering set (**976 sets**, **111,323 cards**).

**Browse the full [Magic: The Gathering Card Database](https://magic.tradingcarddex.com/database)** with high-res card art, 3D card viewer, set statistics, and filters, completely free.

Maintained by **[Trading Card Dex](https://tradingcarddex.com)**: Trading Card Dex (TCD) is a free card database and collection app for 17+ trading card games.

---

## What's Inside

This repository contains CSV files for every Magic: The Gathering set. Each set CSV includes four columns:

| Field | Description |
|---|---|
| `Name` | Card name |
| `Number` | Collector / serial number within the set |
| `Rarity` | Official card rarity |
| `URL` | Direct link to the card page on [Trading Card Dex](https://magic.tradingcarddex.com/database) (images, text, variants & market prices) |

Updated automatically every week when new sets release.

---

## Quick Start

### Download a Single Set

```bash
curl -O "https://raw.githubusercontent.com/tradingcarddex/Magic-Card-CSV/main/Commander/MTG-Foundations-Commander.csv"
```

### Use in Google Sheets (No Coding Required)

Paste this formula into any cell to import a set directly into your spreadsheet:

```
=IMPORTDATA("https://raw.githubusercontent.com/tradingcarddex/Magic-Card-CSV/main/Commander/MTG-Foundations-Commander.csv")
```

### Use in Python

```python
import pandas as pd

df = pd.read_csv("https://raw.githubusercontent.com/tradingcarddex/Magic-Card-CSV/main/Commander/MTG-Foundations-Commander.csv")
print(df.head())
```

### Use in JavaScript

```javascript
const response = await fetch("https://raw.githubusercontent.com/tradingcarddex/Magic-Card-CSV/main/Commander/MTG-Foundations-Commander.csv");
const csv = await response.text();
```

---

## Who Uses This

- **Collectors** building personal checklists and tracking their collections
- **Content creators** referencing card data for articles, videos, and guides
- **Data enthusiasts** analyzing rarity distributions and set compositions

---

## About Trading Card Dex

Trading Card Dex (TCD) is a free card database and collection app for 17+ trading card games. The [Magic: The Gathering Card Database](https://magic.tradingcarddex.com/database) covers every Magic: The Gathering set with high-res card art, 3D card viewer, rarity, market prices, and full-text search. Track live TCG prices and historical price charts on [Cardlytics](https://cardlytics.app).

### Connect

- 🌐 [Trading Card Dex](https://tradingcarddex.com)
- 🎴 [Magic: The Gathering Card Database](https://magic.tradingcarddex.com/database)
- 📈 [Cardlytics (TCG Prices & History)](https://cardlytics.app)
- 📌 [Pinterest](https://www.pinterest.com/tradingcarddex/)
- 𝕏 [Twitter / X](https://x.com/tradingcard_dex)
- 📘 [Facebook](https://www.facebook.com/tradingcarddex)
- ⚙️ [GitHub](https://github.com/tradingcarddex)
- ▶️ [YouTube](https://www.youtube.com/@tradingcarddex)
- 🔍 [Google](https://share.google/29KhJqD7Ubp6fCCMZ)
- 📄 [Scribd](https://www.scribd.com/user/949762294/Trading-Card-Dex)
- 🔖 [Substack](https://tradingcarddex.substack.com/)

---

# Magic: The Gathering Card CSV Index

## Overview

| Group | Sets | Cards |
|---|---:|---:|
| Core | 23 | 8,923 |
| Memorabilia | 88 | 5,354 |
| Expansion | 124 | 31,577 |
| Promo | 269 | 10,922 |
| Masters | 29 | 14,178 |
| Box | 39 | 4,279 |
| Starter | 15 | 1,095 |
| Vanguard | 2 | 117 |
| Funny | 22 | 2,215 |
| Token | 194 | 2,700 |
| Duel Deck | 27 | 1,943 |
| From The Vault | 10 | 157 |
| Planechase | 6 | 647 |
| Premium Deck | 3 | 105 |
| Archenemy | 4 | 321 |
| Commander | 47 | 15,676 |
| Arsenal | 3 | 35 |
| Draft Innovation | 19 | 8,234 |
| Masterpiece | 16 | 1,396 |
| Treasure Chest | 2 | 431 |
| Spellbook | 3 | 24 |
| Minigame | 15 | 55 |
| Alchemy | 16 | 939 |

**Total: 976 sets (111,323 cards) across 23 groups**

---

## Sets

### Core (23 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Limited Edition Alpha](https://magic.tradingcarddex.com/sets/limited-edition-alpha-card-list) | 295 | [`Core/MTG-Limited-Edition-Alpha.csv`](Core/MTG-Limited-Edition-Alpha.csv) |
| [Limited Edition Beta](https://magic.tradingcarddex.com/sets/limited-edition-beta-card-list) | 302 | [`Core/MTG-Limited-Edition-Beta.csv`](Core/MTG-Limited-Edition-Beta.csv) |
| [Unlimited Edition](https://magic.tradingcarddex.com/sets/unlimited-edition-card-list) | 302 | [`Core/MTG-Unlimited-Edition.csv`](Core/MTG-Unlimited-Edition.csv) |
| [Revised Edition](https://magic.tradingcarddex.com/sets/revised-edition-card-list) | 306 | [`Core/MTG-Revised-Edition.csv`](Core/MTG-Revised-Edition.csv) |
| [Summer Magic / Edgar](https://magic.tradingcarddex.com/sets/summer-magic-edgar-card-list) | 306 | [`Core/MTG-Summer-Magic-Edgar.csv`](Core/MTG-Summer-Magic-Edgar.csv) |
| [Fourth Edition](https://magic.tradingcarddex.com/sets/fourth-edition-card-list) | 378 | [`Core/MTG-Fourth-Edition.csv`](Core/MTG-Fourth-Edition.csv) |
| [Fifth Edition](https://magic.tradingcarddex.com/sets/fifth-edition-card-list) | 454 | [`Core/MTG-Fifth-Edition.csv`](Core/MTG-Fifth-Edition.csv) |
| [Classic Sixth Edition](https://magic.tradingcarddex.com/sets/classic-sixth-edition-card-list) | 350 | [`Core/MTG-Classic-Sixth-Edition.csv`](Core/MTG-Classic-Sixth-Edition.csv) |
| [Seventh Edition](https://magic.tradingcarddex.com/sets/seventh-edition-card-list) | 700 | [`Core/MTG-Seventh-Edition.csv`](Core/MTG-Seventh-Edition.csv) |
| [Eighth Edition](https://magic.tradingcarddex.com/sets/eighth-edition-card-list) | 708 | [`Core/MTG-Eighth-Edition.csv`](Core/MTG-Eighth-Edition.csv) |
| [Ninth Edition](https://magic.tradingcarddex.com/sets/ninth-edition-card-list) | 710 | [`Core/MTG-Ninth-Edition.csv`](Core/MTG-Ninth-Edition.csv) |
| [Tenth Edition](https://magic.tradingcarddex.com/sets/tenth-edition-card-list) | 508 | [`Core/MTG-Tenth-Edition.csv`](Core/MTG-Tenth-Edition.csv) |
| [Magic 2010](https://magic.tradingcarddex.com/sets/magic-2010-card-list) | 249 | [`Core/MTG-Magic-2010.csv`](Core/MTG-Magic-2010.csv) |
| [Magic 2011](https://magic.tradingcarddex.com/sets/magic-2011-card-list) | 249 | [`Core/MTG-Magic-2011.csv`](Core/MTG-Magic-2011.csv) |
| [Magic 2012](https://magic.tradingcarddex.com/sets/magic-2012-card-list) | 249 | [`Core/MTG-Magic-2012.csv`](Core/MTG-Magic-2012.csv) |
| [Magic 2013](https://magic.tradingcarddex.com/sets/magic-2013-card-list) | 249 | [`Core/MTG-Magic-2013.csv`](Core/MTG-Magic-2013.csv) |
| [Magic 2014](https://magic.tradingcarddex.com/sets/magic-2014-card-list) | 249 | [`Core/MTG-Magic-2014.csv`](Core/MTG-Magic-2014.csv) |
| [Magic 2015](https://magic.tradingcarddex.com/sets/magic-2015-card-list) | 284 | [`Core/MTG-Magic-2015.csv`](Core/MTG-Magic-2015.csv) |
| [Magic Origins](https://magic.tradingcarddex.com/sets/magic-origins-card-list) | 288 | [`Core/MTG-Magic-Origins.csv`](Core/MTG-Magic-Origins.csv) |
| [Core Set 2019](https://magic.tradingcarddex.com/sets/core-set-2019-card-list) | 314 | [`Core/MTG-Core-Set-2019.csv`](Core/MTG-Core-Set-2019.csv) |
| [Core Set 2020](https://magic.tradingcarddex.com/sets/core-set-2020-card-list) | 346 | [`Core/MTG-Core-Set-2020.csv`](Core/MTG-Core-Set-2020.csv) |
| [Core Set 2021](https://magic.tradingcarddex.com/sets/core-set-2021-card-list) | 397 | [`Core/MTG-Core-Set-2021.csv`](Core/MTG-Core-Set-2021.csv) |
| [Foundations](https://magic.tradingcarddex.com/sets/foundations-card-list) | 730 | [`Core/MTG-Foundations.csv`](Core/MTG-Foundations.csv) |

### Memorabilia (88 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Collectors' Edition](https://magic.tradingcarddex.com/sets/collectors-edition-card-list) | 302 | [`Memorabilia/MTG-Collectors-Edition.csv`](Memorabilia/MTG-Collectors-Edition.csv) |
| [Intl. Collectors' Edition](https://magic.tradingcarddex.com/sets/intl-collectors-edition-card-list) | 302 | [`Memorabilia/MTG-Intl-Collectors-Edition.csv`](Memorabilia/MTG-Intl-Collectors-Edition.csv) |
| [Oversized 90's Promos](https://magic.tradingcarddex.com/sets/oversized-90s-promos-card-list) | 10 | [`Memorabilia/MTG-Oversized-90s-Promos.csv`](Memorabilia/MTG-Oversized-90s-Promos.csv) |
| [Pro Tour Collector Set](https://magic.tradingcarddex.com/sets/pro-tour-collector-set-card-list) | 308 | [`Memorabilia/MTG-Pro-Tour-Collector-Set.csv`](Memorabilia/MTG-Pro-Tour-Collector-Set.csv) |
| [Celebration Cards](https://magic.tradingcarddex.com/sets/celebration-cards-card-list) | 9 | [`Memorabilia/MTG-Celebration-Cards.csv`](Memorabilia/MTG-Celebration-Cards.csv) |
| [MicroProse Promos](https://magic.tradingcarddex.com/sets/microprose-promos-card-list) | 1 | [`Memorabilia/MTG-MicroProse-Promos.csv`](Memorabilia/MTG-MicroProse-Promos.csv) |
| [Oversized League Prizes](https://magic.tradingcarddex.com/sets/oversized-league-prizes-card-list) | 83 | [`Memorabilia/MTG-Oversized-League-Prizes.csv`](Memorabilia/MTG-Oversized-League-Prizes.csv) |
| [World Championship Decks 1997](https://magic.tradingcarddex.com/sets/world-championship-decks-1997-card-list) | 131 | [`Memorabilia/MTG-World-Championship-Decks-1997.csv`](Memorabilia/MTG-World-Championship-Decks-1997.csv) |
| [World Championship Decks 1998](https://magic.tradingcarddex.com/sets/world-championship-decks-1998-card-list) | 117 | [`Memorabilia/MTG-World-Championship-Decks-1998.csv`](Memorabilia/MTG-World-Championship-Decks-1998.csv) |
| [World Championship Decks 1999](https://magic.tradingcarddex.com/sets/world-championship-decks-1999-card-list) | 111 | [`Memorabilia/MTG-World-Championship-Decks-1999.csv`](Memorabilia/MTG-World-Championship-Decks-1999.csv) |
| [World Championship Decks 2000](https://magic.tradingcarddex.com/sets/world-championship-decks-2000-card-list) | 117 | [`Memorabilia/MTG-World-Championship-Decks-2000.csv`](Memorabilia/MTG-World-Championship-Decks-2000.csv) |
| [World Championship Decks 2001](https://magic.tradingcarddex.com/sets/world-championship-decks-2001-card-list) | 138 | [`Memorabilia/MTG-World-Championship-Decks-2001.csv`](Memorabilia/MTG-World-Championship-Decks-2001.csv) |
| [World Championship Decks 2002](https://magic.tradingcarddex.com/sets/world-championship-decks-2002-card-list) | 153 | [`Memorabilia/MTG-World-Championship-Decks-2002.csv`](Memorabilia/MTG-World-Championship-Decks-2002.csv) |
| [Vintage Championship](https://magic.tradingcarddex.com/sets/vintage-championship-card-list) | 35 | [`Memorabilia/MTG-Vintage-Championship.csv`](Memorabilia/MTG-Vintage-Championship.csv) |
| [World Championship Decks 2003](https://magic.tradingcarddex.com/sets/world-championship-decks-2003-card-list) | 142 | [`Memorabilia/MTG-World-Championship-Decks-2003.csv`](Memorabilia/MTG-World-Championship-Decks-2003.csv) |
| [World Championship Decks 2004](https://magic.tradingcarddex.com/sets/world-championship-decks-2004-card-list) | 103 | [`Memorabilia/MTG-World-Championship-Decks-2004.csv`](Memorabilia/MTG-World-Championship-Decks-2004.csv) |
| [Legacy Championship](https://magic.tradingcarddex.com/sets/legacy-championship-card-list) | 27 | [`Memorabilia/MTG-Legacy-Championship.csv`](Memorabilia/MTG-Legacy-Championship.csv) |
| [Commander 2011 Launch Party](https://magic.tradingcarddex.com/sets/commander-2011-launch-party-card-list) | 5 | [`Memorabilia/MTG-Commander-2011-Launch-Party.csv`](Memorabilia/MTG-Commander-2011-Launch-Party.csv) |
| [Commander 2011 Oversized](https://magic.tradingcarddex.com/sets/commander-2011-oversized-card-list) | 15 | [`Memorabilia/MTG-Commander-2011-Oversized.csv`](Memorabilia/MTG-Commander-2011-Oversized.csv) |
| [Open the Helvault](https://magic.tradingcarddex.com/sets/open-the-helvault-card-list) | 6 | [`Memorabilia/MTG-Open-the-Helvault.csv`](Memorabilia/MTG-Open-the-Helvault.csv) |
| [Commander's Arsenal Oversized](https://magic.tradingcarddex.com/sets/commanders-arsenal-oversized-card-list) | 10 | [`Memorabilia/MTG-Commanders-Arsenal-Oversized.csv`](Memorabilia/MTG-Commanders-Arsenal-Oversized.csv) |
| [Theros Hero's Path](https://magic.tradingcarddex.com/sets/theros-heros-path-card-list) | 7 | [`Memorabilia/MTG-Theros-Heros-Path.csv`](Memorabilia/MTG-Theros-Heros-Path.csv) |
| [Face the Hydra](https://magic.tradingcarddex.com/sets/face-the-hydra-card-list) | 15 | [`Memorabilia/MTG-Face-the-Hydra.csv`](Memorabilia/MTG-Face-the-Hydra.csv) |
| [Commander 2013 Oversized](https://magic.tradingcarddex.com/sets/commander-2013-oversized-card-list) | 15 | [`Memorabilia/MTG-Commander-2013-Oversized.csv`](Memorabilia/MTG-Commander-2013-Oversized.csv) |
| [Born of the Gods Hero's Path](https://magic.tradingcarddex.com/sets/born-of-the-gods-heros-path-card-list) | 7 | [`Memorabilia/MTG-Born-of-the-Gods-Heros-Path.csv`](Memorabilia/MTG-Born-of-the-Gods-Heros-Path.csv) |
| [Battle the Horde](https://magic.tradingcarddex.com/sets/battle-the-horde-card-list) | 15 | [`Memorabilia/MTG-Battle-the-Horde.csv`](Memorabilia/MTG-Battle-the-Horde.csv) |
| [Journey into Nyx Hero's Path](https://magic.tradingcarddex.com/sets/journey-into-nyx-heros-path-card-list) | 8 | [`Memorabilia/MTG-Journey-into-Nyx-Heros-Path.csv`](Memorabilia/MTG-Journey-into-Nyx-Heros-Path.csv) |
| [Defeat a God](https://magic.tradingcarddex.com/sets/defeat-a-god-card-list) | 15 | [`Memorabilia/MTG-Defeat-a-God.csv`](Memorabilia/MTG-Defeat-a-God.csv) |
| [M15 Prerelease Challenge](https://magic.tradingcarddex.com/sets/m15-prerelease-challenge-card-list) | 2 | [`Memorabilia/MTG-M15-Prerelease-Challenge.csv`](Memorabilia/MTG-M15-Prerelease-Challenge.csv) |
| [Commander 2014 Oversized](https://magic.tradingcarddex.com/sets/commander-2014-oversized-card-list) | 5 | [`Memorabilia/MTG-Commander-2014-Oversized.csv`](Memorabilia/MTG-Commander-2014-Oversized.csv) |
| [Commander 2015 Oversized](https://magic.tradingcarddex.com/sets/commander-2015-oversized-card-list) | 5 | [`Memorabilia/MTG-Commander-2015-Oversized.csv`](Memorabilia/MTG-Commander-2015-Oversized.csv) |
| [Commander 2016 Oversized](https://magic.tradingcarddex.com/sets/commander-2016-oversized-card-list) | 5 | [`Memorabilia/MTG-Commander-2016-Oversized.csv`](Memorabilia/MTG-Commander-2016-Oversized.csv) |
| [Commander 2017 Oversized](https://magic.tradingcarddex.com/sets/commander-2017-oversized-card-list) | 4 | [`Memorabilia/MTG-Commander-2017-Oversized.csv`](Memorabilia/MTG-Commander-2017-Oversized.csv) |
| [Arena New Player Experience Extras](https://magic.tradingcarddex.com/sets/arena-new-player-experience-extras-card-list) | 20 | [`Memorabilia/MTG-Arena-New-Player-Experience-Extras.csv`](Memorabilia/MTG-Arena-New-Player-Experience-Extras.csv) |
| [Commander 2018 Oversized](https://magic.tradingcarddex.com/sets/commander-2018-oversized-card-list) | 4 | [`Memorabilia/MTG-Commander-2018-Oversized.csv`](Memorabilia/MTG-Commander-2018-Oversized.csv) |
| [Modern Horizons Art Series](https://magic.tradingcarddex.com/sets/modern-horizons-art-series-card-list) | 54 | [`Memorabilia/MTG-Modern-Horizons-Art-Series.csv`](Memorabilia/MTG-Modern-Horizons-Art-Series.csv) |
| [Commander 2019 Oversized](https://magic.tradingcarddex.com/sets/commander-2019-oversized-card-list) | 4 | [`Memorabilia/MTG-Commander-2019-Oversized.csv`](Memorabilia/MTG-Commander-2019-Oversized.csv) |
| [Commander 2020 Oversized](https://magic.tradingcarddex.com/sets/commander-2020-oversized-card-list) | 5 | [`Memorabilia/MTG-Commander-2020-Oversized.csv`](Memorabilia/MTG-Commander-2020-Oversized.csv) |
| [Jumpstart Front Cards](https://magic.tradingcarddex.com/sets/jumpstart-front-cards-card-list) | 46 | [`Memorabilia/MTG-Jumpstart-Front-Cards.csv`](Memorabilia/MTG-Jumpstart-Front-Cards.csv) |
| [Zendikar Rising Art Series](https://magic.tradingcarddex.com/sets/zendikar-rising-art-series-card-list) | 81 | [`Memorabilia/MTG-Zendikar-Rising-Art-Series.csv`](Memorabilia/MTG-Zendikar-Rising-Art-Series.csv) |
| [Kaldheim Art Series](https://magic.tradingcarddex.com/sets/kaldheim-art-series-card-list) | 81 | [`Memorabilia/MTG-Kaldheim-Art-Series.csv`](Memorabilia/MTG-Kaldheim-Art-Series.csv) |
| [Commander 2021 Display Commanders](https://magic.tradingcarddex.com/sets/commander-2021-display-commanders-card-list) | 5 | [`Memorabilia/MTG-Commander-2021-Display-Commanders.csv`](Memorabilia/MTG-Commander-2021-Display-Commanders.csv) |
| [Strixhaven Art Series](https://magic.tradingcarddex.com/sets/strixhaven-art-series-card-list) | 162 | [`Memorabilia/MTG-Strixhaven-Art-Series.csv`](Memorabilia/MTG-Strixhaven-Art-Series.csv) |
| [Modern Horizons 2 Art Series](https://magic.tradingcarddex.com/sets/modern-horizons-2-art-series-card-list) | 162 | [`Memorabilia/MTG-Modern-Horizons-2-Art-Series.csv`](Memorabilia/MTG-Modern-Horizons-2-Art-Series.csv) |
| [Adventures in the Forgotten Realms Art Series](https://magic.tradingcarddex.com/sets/adventures-in-the-forgotten-realms-art-series-card-list) | 81 | [`Memorabilia/MTG-Adventures-in-the-Forgotten-Realms-Art-Series.csv`](Memorabilia/MTG-Adventures-in-the-Forgotten-Realms-Art-Series.csv) |
| [Forgotten Realms Commander Display Commanders](https://magic.tradingcarddex.com/sets/forgotten-realms-commander-display-commanders-card-list) | 4 | [`Memorabilia/MTG-Forgotten-Realms-Commander-Display-Commanders.csv`](Memorabilia/MTG-Forgotten-Realms-Commander-Display-Commanders.csv) |
| [Forgotten Realms Oversized Cards](https://magic.tradingcarddex.com/sets/forgotten-realms-oversized-cards-card-list) | 3 | [`Memorabilia/MTG-Forgotten-Realms-Oversized-Cards.csv`](Memorabilia/MTG-Forgotten-Realms-Oversized-Cards.csv) |
| [Midnight Hunt Art Series](https://magic.tradingcarddex.com/sets/midnight-hunt-art-series-card-list) | 81 | [`Memorabilia/MTG-Midnight-Hunt-Art-Series.csv`](Memorabilia/MTG-Midnight-Hunt-Art-Series.csv) |
| [Midnight Hunt Commander Display Commanders](https://magic.tradingcarddex.com/sets/midnight-hunt-commander-display-commanders-card-list) | 2 | [`Memorabilia/MTG-Midnight-Hunt-Commander-Display-Commanders.csv`](Memorabilia/MTG-Midnight-Hunt-Commander-Display-Commanders.csv) |
| [Crimson Vow Art Series](https://magic.tradingcarddex.com/sets/crimson-vow-art-series-card-list) | 81 | [`Memorabilia/MTG-Crimson-Vow-Art-Series.csv`](Memorabilia/MTG-Crimson-Vow-Art-Series.csv) |
| [Crimson Vow Commander Display Commanders](https://magic.tradingcarddex.com/sets/crimson-vow-commander-display-commanders-card-list) | 2 | [`Memorabilia/MTG-Crimson-Vow-Commander-Display-Commanders.csv`](Memorabilia/MTG-Crimson-Vow-Commander-Display-Commanders.csv) |
| [Neon Dynasty Art Series](https://magic.tradingcarddex.com/sets/neon-dynasty-art-series-card-list) | 81 | [`Memorabilia/MTG-Neon-Dynasty-Art-Series.csv`](Memorabilia/MTG-Neon-Dynasty-Art-Series.csv) |
| [New Capenna Art Series](https://magic.tradingcarddex.com/sets/new-capenna-art-series-card-list) | 81 | [`Memorabilia/MTG-New-Capenna-Art-Series.csv`](Memorabilia/MTG-New-Capenna-Art-Series.csv) |
| [Battle for Baldur's Gate Art Series](https://magic.tradingcarddex.com/sets/battle-for-baldurs-gate-art-series-card-list) | 81 | [`Memorabilia/MTG-Battle-for-Baldurs-Gate-Art-Series.csv`](Memorabilia/MTG-Battle-for-Baldurs-Gate-Art-Series.csv) |
| [Battle for Baldur's Gate Oversized Cards](https://magic.tradingcarddex.com/sets/battle-for-baldurs-gate-oversized-cards-card-list) | 1 | [`Memorabilia/MTG-Battle-for-Baldurs-Gate-Oversized-Cards.csv`](Memorabilia/MTG-Battle-for-Baldurs-Gate-Oversized-Cards.csv) |
| [Dominaria United Art Series](https://magic.tradingcarddex.com/sets/dominaria-united-art-series-card-list) | 81 | [`Memorabilia/MTG-Dominaria-United-Art-Series.csv`](Memorabilia/MTG-Dominaria-United-Art-Series.csv) |
| [Dominaria United Jumpstart Front Cards](https://magic.tradingcarddex.com/sets/dominaria-united-jumpstart-front-cards-card-list) | 10 | [`Memorabilia/MTG-Dominaria-United-Jumpstart-Front-Cards.csv`](Memorabilia/MTG-Dominaria-United-Jumpstart-Front-Cards.csv) |
| [The Brothers' War Art Series](https://magic.tradingcarddex.com/sets/the-brothers-war-art-series-card-list) | 81 | [`Memorabilia/MTG-The-Brothers-War-Art-Series.csv`](Memorabilia/MTG-The-Brothers-War-Art-Series.csv) |
| [The Brothers' War Jumpstart Front Cards](https://magic.tradingcarddex.com/sets/the-brothers-war-jumpstart-front-cards-card-list) | 5 | [`Memorabilia/MTG-The-Brothers-War-Jumpstart-Front-Cards.csv`](Memorabilia/MTG-The-Brothers-War-Jumpstart-Front-Cards.csv) |
| [30th Anniversary Edition](https://magic.tradingcarddex.com/sets/30th-anniversary-edition-card-list) | 594 | [`Memorabilia/MTG-30th-Anniversary-Edition.csv`](Memorabilia/MTG-30th-Anniversary-Edition.csv) |
| [Jumpstart 2022 Front Cards](https://magic.tradingcarddex.com/sets/jumpstart-2022-front-cards-card-list) | 46 | [`Memorabilia/MTG-Jumpstart-2022-Front-Cards.csv`](Memorabilia/MTG-Jumpstart-2022-Front-Cards.csv) |
| [Phyrexia: All Will Be One Art Series](https://magic.tradingcarddex.com/sets/phyrexia-all-will-be-one-art-series-card-list) | 81 | [`Memorabilia/MTG-Phyrexia-All-Will-Be-One-Art-Series.csv`](Memorabilia/MTG-Phyrexia-All-Will-Be-One-Art-Series.csv) |
| [Phyrexia: All Will Be One Jumpstart Front Cards](https://magic.tradingcarddex.com/sets/phyrexia-all-will-be-one-jumpstart-front-cards-card-list) | 5 | [`Memorabilia/MTG-Phyrexia-All-Will-Be-One-Jumpstart-Front-Cards.csv`](Memorabilia/MTG-Phyrexia-All-Will-Be-One-Jumpstart-Front-Cards.csv) |
| [March of the Machine Art Series](https://magic.tradingcarddex.com/sets/march-of-the-machine-art-series-card-list) | 81 | [`Memorabilia/MTG-March-of-the-Machine-Art-Series.csv`](Memorabilia/MTG-March-of-the-Machine-Art-Series.csv) |
| [March of the Machine Jumpstart Front Cards](https://magic.tradingcarddex.com/sets/march-of-the-machine-jumpstart-front-cards-card-list) | 5 | [`Memorabilia/MTG-March-of-the-Machine-Jumpstart-Front-Cards.csv`](Memorabilia/MTG-March-of-the-Machine-Jumpstart-Front-Cards.csv) |
| [Tales of Middle-earth Art Series](https://magic.tradingcarddex.com/sets/tales-of-middleearth-art-series-card-list) | 81 | [`Memorabilia/MTG-Tales-of-Middle-earth-Art-Series.csv`](Memorabilia/MTG-Tales-of-Middle-earth-Art-Series.csv) |
| [Tales of Middle-earth Front Cards](https://magic.tradingcarddex.com/sets/tales-of-middleearth-front-cards-card-list) | 10 | [`Memorabilia/MTG-Tales-of-Middle-earth-Front-Cards.csv`](Memorabilia/MTG-Tales-of-Middle-earth-Front-Cards.csv) |
| [Commander Masters Art Series](https://magic.tradingcarddex.com/sets/commander-masters-art-series-card-list) | 81 | [`Memorabilia/MTG-Commander-Masters-Art-Series.csv`](Memorabilia/MTG-Commander-Masters-Art-Series.csv) |
| [Wilds of Eldraine Art Series](https://magic.tradingcarddex.com/sets/wilds-of-eldraine-art-series-card-list) | 81 | [`Memorabilia/MTG-Wilds-of-Eldraine-Art-Series.csv`](Memorabilia/MTG-Wilds-of-Eldraine-Art-Series.csv) |
| [Tales of Middle-earth Scene Box](https://magic.tradingcarddex.com/sets/tales-of-middleearth-scene-box-card-list) | 24 | [`Memorabilia/MTG-Tales-of-Middle-earth-Scene-Box.csv`](Memorabilia/MTG-Tales-of-Middle-earth-Scene-Box.csv) |
| [The Lost Caverns of Ixalan Art Series](https://magic.tradingcarddex.com/sets/the-lost-caverns-of-ixalan-art-series-card-list) | 81 | [`Memorabilia/MTG-The-Lost-Caverns-of-Ixalan-Art-Series.csv`](Memorabilia/MTG-The-Lost-Caverns-of-Ixalan-Art-Series.csv) |
| [Murders at Karlov Manor Art Series](https://magic.tradingcarddex.com/sets/murders-at-karlov-manor-art-series-card-list) | 49 | [`Memorabilia/MTG-Murders-at-Karlov-Manor-Art-Series.csv`](Memorabilia/MTG-Murders-at-Karlov-Manor-Art-Series.csv) |
| [Ravnica: Clue Edition Front Cards](https://magic.tradingcarddex.com/sets/ravnica-clue-edition-front-cards-card-list) | 10 | [`Memorabilia/MTG-Ravnica-Clue-Edition-Front-Cards.csv`](Memorabilia/MTG-Ravnica-Clue-Edition-Front-Cards.csv) |
| [Outlaws of Thunder Junction Art Series](https://magic.tradingcarddex.com/sets/outlaws-of-thunder-junction-art-series-card-list) | 54 | [`Memorabilia/MTG-Outlaws-of-Thunder-Junction-Art-Series.csv`](Memorabilia/MTG-Outlaws-of-Thunder-Junction-Art-Series.csv) |
| [Modern Horizons 3 Art Series](https://magic.tradingcarddex.com/sets/modern-horizons-3-art-series-card-list) | 54 | [`Memorabilia/MTG-Modern-Horizons-3-Art-Series.csv`](Memorabilia/MTG-Modern-Horizons-3-Art-Series.csv) |
| [Assassin's Creed Art Series](https://magic.tradingcarddex.com/sets/assassins-creed-art-series-card-list) | 20 | [`Memorabilia/MTG-Assassins-Creed-Art-Series.csv`](Memorabilia/MTG-Assassins-Creed-Art-Series.csv) |
| [Bloomburrow Art Series](https://magic.tradingcarddex.com/sets/bloomburrow-art-series-card-list) | 54 | [`Memorabilia/MTG-Bloomburrow-Art-Series.csv`](Memorabilia/MTG-Bloomburrow-Art-Series.csv) |
| [Duskmourn: House of Horror Art Series](https://magic.tradingcarddex.com/sets/duskmourn-house-of-horror-art-series-card-list) | 54 | [`Memorabilia/MTG-Duskmourn-House-of-Horror-Art-Series.csv`](Memorabilia/MTG-Duskmourn-House-of-Horror-Art-Series.csv) |
| [Foundations Art Series](https://magic.tradingcarddex.com/sets/foundations-art-series-card-list) | 54 | [`Memorabilia/MTG-Foundations-Art-Series.csv`](Memorabilia/MTG-Foundations-Art-Series.csv) |
| [Foundations Front Cards](https://magic.tradingcarddex.com/sets/foundations-front-cards-card-list) | 2 | [`Memorabilia/MTG-Foundations-Front-Cards.csv`](Memorabilia/MTG-Foundations-Front-Cards.csv) |
| [Foundations Jumpstart Front Cards](https://magic.tradingcarddex.com/sets/foundations-jumpstart-front-cards-card-list) | 46 | [`Memorabilia/MTG-Foundations-Jumpstart-Front-Cards.csv`](Memorabilia/MTG-Foundations-Jumpstart-Front-Cards.csv) |
| [Innistrad Remastered Art Series](https://magic.tradingcarddex.com/sets/innistrad-remastered-art-series-card-list) | 25 | [`Memorabilia/MTG-Innistrad-Remastered-Art-Series.csv`](Memorabilia/MTG-Innistrad-Remastered-Art-Series.csv) |
| [Aetherdrift Art Series](https://magic.tradingcarddex.com/sets/aetherdrift-art-series-card-list) | 54 | [`Memorabilia/MTG-Aetherdrift-Art-Series.csv`](Memorabilia/MTG-Aetherdrift-Art-Series.csv) |
| [Secret Lair Showcase Planes](https://magic.tradingcarddex.com/sets/secret-lair-showcase-planes-card-list) | 10 | [`Memorabilia/MTG-Secret-Lair-Showcase-Planes.csv`](Memorabilia/MTG-Secret-Lair-Showcase-Planes.csv) |
| [Tarkir: Dragonstorm Art Series](https://magic.tradingcarddex.com/sets/tarkir-dragonstorm-art-series-card-list) | 54 | [`Memorabilia/MTG-Tarkir-Dragonstorm-Art-Series.csv`](Memorabilia/MTG-Tarkir-Dragonstorm-Art-Series.csv) |
| [Final Fantasy Art Series](https://magic.tradingcarddex.com/sets/final-fantasy-art-series-card-list) | 53 | [`Memorabilia/MTG-Final-Fantasy-Art-Series.csv`](Memorabilia/MTG-Final-Fantasy-Art-Series.csv) |
| [Edge of Eternities Art Series](https://magic.tradingcarddex.com/sets/edge-of-eternities-art-series-card-list) | 54 | [`Memorabilia/MTG-Edge-of-Eternities-Art-Series.csv`](Memorabilia/MTG-Edge-of-Eternities-Art-Series.csv) |
| [Avatar: The Last Airbender Front Cards](https://magic.tradingcarddex.com/sets/avatar-the-last-airbender-front-cards-card-list) | 10 | [`Memorabilia/MTG-Avatar-The-Last-Airbender-Front-Cards.csv`](Memorabilia/MTG-Avatar-The-Last-Airbender-Front-Cards.csv) |

### Expansion (124 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Arabian Nights](https://magic.tradingcarddex.com/sets/arabian-nights-card-list) | 92 | [`Expansion/MTG-Arabian-Nights.csv`](Expansion/MTG-Arabian-Nights.csv) |
| [Antiquities](https://magic.tradingcarddex.com/sets/antiquities-card-list) | 102 | [`Expansion/MTG-Antiquities.csv`](Expansion/MTG-Antiquities.csv) |
| [Legends](https://magic.tradingcarddex.com/sets/legends-card-list) | 310 | [`Expansion/MTG-Legends.csv`](Expansion/MTG-Legends.csv) |
| [The Dark](https://magic.tradingcarddex.com/sets/the-dark-card-list) | 122 | [`Expansion/MTG-The-Dark.csv`](Expansion/MTG-The-Dark.csv) |
| [Fallen Empires](https://magic.tradingcarddex.com/sets/fallen-empires-card-list) | 187 | [`Expansion/MTG-Fallen-Empires.csv`](Expansion/MTG-Fallen-Empires.csv) |
| [Ice Age](https://magic.tradingcarddex.com/sets/ice-age-card-list) | 383 | [`Expansion/MTG-Ice-Age.csv`](Expansion/MTG-Ice-Age.csv) |
| [Homelands](https://magic.tradingcarddex.com/sets/homelands-card-list) | 140 | [`Expansion/MTG-Homelands.csv`](Expansion/MTG-Homelands.csv) |
| [Alliances](https://magic.tradingcarddex.com/sets/alliances-card-list) | 199 | [`Expansion/MTG-Alliances.csv`](Expansion/MTG-Alliances.csv) |
| [Mirage](https://magic.tradingcarddex.com/sets/mirage-card-list) | 351 | [`Expansion/MTG-Mirage.csv`](Expansion/MTG-Mirage.csv) |
| [Visions](https://magic.tradingcarddex.com/sets/visions-card-list) | 167 | [`Expansion/MTG-Visions.csv`](Expansion/MTG-Visions.csv) |
| [Weatherlight](https://magic.tradingcarddex.com/sets/weatherlight-card-list) | 167 | [`Expansion/MTG-Weatherlight.csv`](Expansion/MTG-Weatherlight.csv) |
| [Tempest](https://magic.tradingcarddex.com/sets/tempest-card-list) | 350 | [`Expansion/MTG-Tempest.csv`](Expansion/MTG-Tempest.csv) |
| [Stronghold](https://magic.tradingcarddex.com/sets/stronghold-card-list) | 143 | [`Expansion/MTG-Stronghold.csv`](Expansion/MTG-Stronghold.csv) |
| [Exodus](https://magic.tradingcarddex.com/sets/exodus-card-list) | 143 | [`Expansion/MTG-Exodus.csv`](Expansion/MTG-Exodus.csv) |
| [Urza's Saga](https://magic.tradingcarddex.com/sets/urzas-saga-card-list) | 350 | [`Expansion/MTG-Urzas-Saga.csv`](Expansion/MTG-Urzas-Saga.csv) |
| [Urza's Legacy](https://magic.tradingcarddex.com/sets/urzas-legacy-card-list) | 143 | [`Expansion/MTG-Urzas-Legacy.csv`](Expansion/MTG-Urzas-Legacy.csv) |
| [Urza's Destiny](https://magic.tradingcarddex.com/sets/urzas-destiny-card-list) | 143 | [`Expansion/MTG-Urzas-Destiny.csv`](Expansion/MTG-Urzas-Destiny.csv) |
| [Mercadian Masques](https://magic.tradingcarddex.com/sets/mercadian-masques-card-list) | 350 | [`Expansion/MTG-Mercadian-Masques.csv`](Expansion/MTG-Mercadian-Masques.csv) |
| [Nemesis](https://magic.tradingcarddex.com/sets/nemesis-card-list) | 143 | [`Expansion/MTG-Nemesis.csv`](Expansion/MTG-Nemesis.csv) |
| [Prophecy](https://magic.tradingcarddex.com/sets/prophecy-card-list) | 143 | [`Expansion/MTG-Prophecy.csv`](Expansion/MTG-Prophecy.csv) |
| [Invasion](https://magic.tradingcarddex.com/sets/invasion-card-list) | 352 | [`Expansion/MTG-Invasion.csv`](Expansion/MTG-Invasion.csv) |
| [Planeshift](https://magic.tradingcarddex.com/sets/planeshift-card-list) | 146 | [`Expansion/MTG-Planeshift.csv`](Expansion/MTG-Planeshift.csv) |
| [Apocalypse](https://magic.tradingcarddex.com/sets/apocalypse-card-list) | 143 | [`Expansion/MTG-Apocalypse.csv`](Expansion/MTG-Apocalypse.csv) |
| [Odyssey](https://magic.tradingcarddex.com/sets/odyssey-card-list) | 352 | [`Expansion/MTG-Odyssey.csv`](Expansion/MTG-Odyssey.csv) |
| [Torment](https://magic.tradingcarddex.com/sets/torment-card-list) | 143 | [`Expansion/MTG-Torment.csv`](Expansion/MTG-Torment.csv) |
| [Judgment](https://magic.tradingcarddex.com/sets/judgment-card-list) | 143 | [`Expansion/MTG-Judgment.csv`](Expansion/MTG-Judgment.csv) |
| [Onslaught](https://magic.tradingcarddex.com/sets/onslaught-card-list) | 351 | [`Expansion/MTG-Onslaught.csv`](Expansion/MTG-Onslaught.csv) |
| [Legions](https://magic.tradingcarddex.com/sets/legions-card-list) | 145 | [`Expansion/MTG-Legions.csv`](Expansion/MTG-Legions.csv) |
| [Scourge](https://magic.tradingcarddex.com/sets/scourge-card-list) | 143 | [`Expansion/MTG-Scourge.csv`](Expansion/MTG-Scourge.csv) |
| [Mirrodin](https://magic.tradingcarddex.com/sets/mirrodin-card-list) | 306 | [`Expansion/MTG-Mirrodin.csv`](Expansion/MTG-Mirrodin.csv) |
| [Darksteel](https://magic.tradingcarddex.com/sets/darksteel-card-list) | 165 | [`Expansion/MTG-Darksteel.csv`](Expansion/MTG-Darksteel.csv) |
| [Fifth Dawn](https://magic.tradingcarddex.com/sets/fifth-dawn-card-list) | 165 | [`Expansion/MTG-Fifth-Dawn.csv`](Expansion/MTG-Fifth-Dawn.csv) |
| [Champions of Kamigawa](https://magic.tradingcarddex.com/sets/champions-of-kamigawa-card-list) | 307 | [`Expansion/MTG-Champions-of-Kamigawa.csv`](Expansion/MTG-Champions-of-Kamigawa.csv) |
| [Betrayers of Kamigawa](https://magic.tradingcarddex.com/sets/betrayers-of-kamigawa-card-list) | 165 | [`Expansion/MTG-Betrayers-of-Kamigawa.csv`](Expansion/MTG-Betrayers-of-Kamigawa.csv) |
| [Saviors of Kamigawa](https://magic.tradingcarddex.com/sets/saviors-of-kamigawa-card-list) | 165 | [`Expansion/MTG-Saviors-of-Kamigawa.csv`](Expansion/MTG-Saviors-of-Kamigawa.csv) |
| [Ravnica: City of Guilds](https://magic.tradingcarddex.com/sets/ravnica-city-of-guilds-card-list) | 306 | [`Expansion/MTG-Ravnica-City-of-Guilds.csv`](Expansion/MTG-Ravnica-City-of-Guilds.csv) |
| [Guildpact](https://magic.tradingcarddex.com/sets/guildpact-card-list) | 167 | [`Expansion/MTG-Guildpact.csv`](Expansion/MTG-Guildpact.csv) |
| [Dissension](https://magic.tradingcarddex.com/sets/dissension-card-list) | 180 | [`Expansion/MTG-Dissension.csv`](Expansion/MTG-Dissension.csv) |
| [Coldsnap](https://magic.tradingcarddex.com/sets/coldsnap-card-list) | 155 | [`Expansion/MTG-Coldsnap.csv`](Expansion/MTG-Coldsnap.csv) |
| [Time Spiral](https://magic.tradingcarddex.com/sets/time-spiral-card-list) | 301 | [`Expansion/MTG-Time-Spiral.csv`](Expansion/MTG-Time-Spiral.csv) |
| [Time Spiral Timeshifted](https://magic.tradingcarddex.com/sets/time-spiral-timeshifted-card-list) | 121 | [`Expansion/MTG-Time-Spiral-Timeshifted.csv`](Expansion/MTG-Time-Spiral-Timeshifted.csv) |
| [Planar Chaos](https://magic.tradingcarddex.com/sets/planar-chaos-card-list) | 165 | [`Expansion/MTG-Planar-Chaos.csv`](Expansion/MTG-Planar-Chaos.csv) |
| [Future Sight](https://magic.tradingcarddex.com/sets/future-sight-card-list) | 180 | [`Expansion/MTG-Future-Sight.csv`](Expansion/MTG-Future-Sight.csv) |
| [Lorwyn](https://magic.tradingcarddex.com/sets/lorwyn-card-list) | 301 | [`Expansion/MTG-Lorwyn.csv`](Expansion/MTG-Lorwyn.csv) |
| [Morningtide](https://magic.tradingcarddex.com/sets/morningtide-card-list) | 150 | [`Expansion/MTG-Morningtide.csv`](Expansion/MTG-Morningtide.csv) |
| [Shadowmoor](https://magic.tradingcarddex.com/sets/shadowmoor-card-list) | 302 | [`Expansion/MTG-Shadowmoor.csv`](Expansion/MTG-Shadowmoor.csv) |
| [Eventide](https://magic.tradingcarddex.com/sets/eventide-card-list) | 180 | [`Expansion/MTG-Eventide.csv`](Expansion/MTG-Eventide.csv) |
| [Shards of Alara](https://magic.tradingcarddex.com/sets/shards-of-alara-card-list) | 250 | [`Expansion/MTG-Shards-of-Alara.csv`](Expansion/MTG-Shards-of-Alara.csv) |
| [Conflux](https://magic.tradingcarddex.com/sets/conflux-card-list) | 145 | [`Expansion/MTG-Conflux.csv`](Expansion/MTG-Conflux.csv) |
| [Alara Reborn](https://magic.tradingcarddex.com/sets/alara-reborn-card-list) | 145 | [`Expansion/MTG-Alara-Reborn.csv`](Expansion/MTG-Alara-Reborn.csv) |
| [Zendikar](https://magic.tradingcarddex.com/sets/zendikar-card-list) | 269 | [`Expansion/MTG-Zendikar.csv`](Expansion/MTG-Zendikar.csv) |
| [Worldwake](https://magic.tradingcarddex.com/sets/worldwake-card-list) | 145 | [`Expansion/MTG-Worldwake.csv`](Expansion/MTG-Worldwake.csv) |
| [Rise of the Eldrazi](https://magic.tradingcarddex.com/sets/rise-of-the-eldrazi-card-list) | 248 | [`Expansion/MTG-Rise-of-the-Eldrazi.csv`](Expansion/MTG-Rise-of-the-Eldrazi.csv) |
| [Scars of Mirrodin](https://magic.tradingcarddex.com/sets/scars-of-mirrodin-card-list) | 249 | [`Expansion/MTG-Scars-of-Mirrodin.csv`](Expansion/MTG-Scars-of-Mirrodin.csv) |
| [Mirrodin Besieged](https://magic.tradingcarddex.com/sets/mirrodin-besieged-card-list) | 155 | [`Expansion/MTG-Mirrodin-Besieged.csv`](Expansion/MTG-Mirrodin-Besieged.csv) |
| [New Phyrexia](https://magic.tradingcarddex.com/sets/new-phyrexia-card-list) | 175 | [`Expansion/MTG-New-Phyrexia.csv`](Expansion/MTG-New-Phyrexia.csv) |
| [Innistrad](https://magic.tradingcarddex.com/sets/innistrad-card-list) | 264 | [`Expansion/MTG-Innistrad.csv`](Expansion/MTG-Innistrad.csv) |
| [Dark Ascension](https://magic.tradingcarddex.com/sets/dark-ascension-card-list) | 158 | [`Expansion/MTG-Dark-Ascension.csv`](Expansion/MTG-Dark-Ascension.csv) |
| [Avacyn Restored](https://magic.tradingcarddex.com/sets/avacyn-restored-card-list) | 244 | [`Expansion/MTG-Avacyn-Restored.csv`](Expansion/MTG-Avacyn-Restored.csv) |
| [Return to Ravnica](https://magic.tradingcarddex.com/sets/return-to-ravnica-card-list) | 274 | [`Expansion/MTG-Return-to-Ravnica.csv`](Expansion/MTG-Return-to-Ravnica.csv) |
| [Gatecrash](https://magic.tradingcarddex.com/sets/gatecrash-card-list) | 249 | [`Expansion/MTG-Gatecrash.csv`](Expansion/MTG-Gatecrash.csv) |
| [Dragon's Maze](https://magic.tradingcarddex.com/sets/dragons-maze-card-list) | 156 | [`Expansion/MTG-Dragons-Maze.csv`](Expansion/MTG-Dragons-Maze.csv) |
| [Theros](https://magic.tradingcarddex.com/sets/theros-card-list) | 249 | [`Expansion/MTG-Theros.csv`](Expansion/MTG-Theros.csv) |
| [Born of the Gods](https://magic.tradingcarddex.com/sets/born-of-the-gods-card-list) | 165 | [`Expansion/MTG-Born-of-the-Gods.csv`](Expansion/MTG-Born-of-the-Gods.csv) |
| [Journey into Nyx](https://magic.tradingcarddex.com/sets/journey-into-nyx-card-list) | 165 | [`Expansion/MTG-Journey-into-Nyx.csv`](Expansion/MTG-Journey-into-Nyx.csv) |
| [Khans of Tarkir](https://magic.tradingcarddex.com/sets/khans-of-tarkir-card-list) | 293 | [`Expansion/MTG-Khans-of-Tarkir.csv`](Expansion/MTG-Khans-of-Tarkir.csv) |
| [Fate Reforged](https://magic.tradingcarddex.com/sets/fate-reforged-card-list) | 191 | [`Expansion/MTG-Fate-Reforged.csv`](Expansion/MTG-Fate-Reforged.csv) |
| [Dragons of Tarkir](https://magic.tradingcarddex.com/sets/dragons-of-tarkir-card-list) | 264 | [`Expansion/MTG-Dragons-of-Tarkir.csv`](Expansion/MTG-Dragons-of-Tarkir.csv) |
| [Battle for Zendikar](https://magic.tradingcarddex.com/sets/battle-for-zendikar-card-list) | 299 | [`Expansion/MTG-Battle-for-Zendikar.csv`](Expansion/MTG-Battle-for-Zendikar.csv) |
| [Oath of the Gatewatch](https://magic.tradingcarddex.com/sets/oath-of-the-gatewatch-card-list) | 187 | [`Expansion/MTG-Oath-of-the-Gatewatch.csv`](Expansion/MTG-Oath-of-the-Gatewatch.csv) |
| [Shadows over Innistrad](https://magic.tradingcarddex.com/sets/shadows-over-innistrad-card-list) | 302 | [`Expansion/MTG-Shadows-over-Innistrad.csv`](Expansion/MTG-Shadows-over-Innistrad.csv) |
| [Eldritch Moon](https://magic.tradingcarddex.com/sets/eldritch-moon-card-list) | 208 | [`Expansion/MTG-Eldritch-Moon.csv`](Expansion/MTG-Eldritch-Moon.csv) |
| [Kaladesh](https://magic.tradingcarddex.com/sets/kaladesh-card-list) | 278 | [`Expansion/MTG-Kaladesh.csv`](Expansion/MTG-Kaladesh.csv) |
| [Aether Revolt](https://magic.tradingcarddex.com/sets/aether-revolt-card-list) | 197 | [`Expansion/MTG-Aether-Revolt.csv`](Expansion/MTG-Aether-Revolt.csv) |
| [Amonkhet](https://magic.tradingcarddex.com/sets/amonkhet-card-list) | 287 | [`Expansion/MTG-Amonkhet.csv`](Expansion/MTG-Amonkhet.csv) |
| [Hour of Devastation](https://magic.tradingcarddex.com/sets/hour-of-devastation-card-list) | 209 | [`Expansion/MTG-Hour-of-Devastation.csv`](Expansion/MTG-Hour-of-Devastation.csv) |
| [Ixalan](https://magic.tradingcarddex.com/sets/ixalan-card-list) | 289 | [`Expansion/MTG-Ixalan.csv`](Expansion/MTG-Ixalan.csv) |
| [Rivals of Ixalan](https://magic.tradingcarddex.com/sets/rivals-of-ixalan-card-list) | 205 | [`Expansion/MTG-Rivals-of-Ixalan.csv`](Expansion/MTG-Rivals-of-Ixalan.csv) |
| [Dominaria](https://magic.tradingcarddex.com/sets/dominaria-card-list) | 280 | [`Expansion/MTG-Dominaria.csv`](Expansion/MTG-Dominaria.csv) |
| [Guilds of Ravnica](https://magic.tradingcarddex.com/sets/guilds-of-ravnica-card-list) | 273 | [`Expansion/MTG-Guilds-of-Ravnica.csv`](Expansion/MTG-Guilds-of-Ravnica.csv) |
| [Ravnica Allegiance](https://magic.tradingcarddex.com/sets/ravnica-allegiance-card-list) | 273 | [`Expansion/MTG-Ravnica-Allegiance.csv`](Expansion/MTG-Ravnica-Allegiance.csv) |
| [War of the Spark](https://magic.tradingcarddex.com/sets/war-of-the-spark-card-list) | 276 | [`Expansion/MTG-War-of-the-Spark.csv`](Expansion/MTG-War-of-the-Spark.csv) |
| [Throne of Eldraine](https://magic.tradingcarddex.com/sets/throne-of-eldraine-card-list) | 399 | [`Expansion/MTG-Throne-of-Eldraine.csv`](Expansion/MTG-Throne-of-Eldraine.csv) |
| [Theros Beyond Death](https://magic.tradingcarddex.com/sets/theros-beyond-death-card-list) | 358 | [`Expansion/MTG-Theros-Beyond-Death.csv`](Expansion/MTG-Theros-Beyond-Death.csv) |
| [Ikoria: Lair of Behemoths](https://magic.tradingcarddex.com/sets/ikoria-lair-of-behemoths-card-list) | 387 | [`Expansion/MTG-Ikoria-Lair-of-Behemoths.csv`](Expansion/MTG-Ikoria-Lair-of-Behemoths.csv) |
| [Zendikar Rising](https://magic.tradingcarddex.com/sets/zendikar-rising-card-list) | 408 | [`Expansion/MTG-Zendikar-Rising.csv`](Expansion/MTG-Zendikar-Rising.csv) |
| [Kaldheim](https://magic.tradingcarddex.com/sets/kaldheim-card-list) | 425 | [`Expansion/MTG-Kaldheim.csv`](Expansion/MTG-Kaldheim.csv) |
| [Strixhaven: School of Mages](https://magic.tradingcarddex.com/sets/strixhaven-school-of-mages-card-list) | 393 | [`Expansion/MTG-Strixhaven-School-of-Mages.csv`](Expansion/MTG-Strixhaven-School-of-Mages.csv) |
| [Adventures in the Forgotten Realms](https://magic.tradingcarddex.com/sets/adventures-in-the-forgotten-realms-card-list) | 424 | [`Expansion/MTG-Adventures-in-the-Forgotten-Realms.csv`](Expansion/MTG-Adventures-in-the-Forgotten-Realms.csv) |
| [Innistrad: Midnight Hunt](https://magic.tradingcarddex.com/sets/innistrad-midnight-hunt-card-list) | 400 | [`Expansion/MTG-Innistrad-Midnight-Hunt.csv`](Expansion/MTG-Innistrad-Midnight-Hunt.csv) |
| [Innistrad: Crimson Vow](https://magic.tradingcarddex.com/sets/innistrad-crimson-vow-card-list) | 423 | [`Expansion/MTG-Innistrad-Crimson-Vow.csv`](Expansion/MTG-Innistrad-Crimson-Vow.csv) |
| [Kamigawa: Neon Dynasty](https://magic.tradingcarddex.com/sets/kamigawa-neon-dynasty-card-list) | 517 | [`Expansion/MTG-Kamigawa-Neon-Dynasty.csv`](Expansion/MTG-Kamigawa-Neon-Dynasty.csv) |
| [Streets of New Capenna](https://magic.tradingcarddex.com/sets/streets-of-new-capenna-card-list) | 502 | [`Expansion/MTG-Streets-of-New-Capenna.csv`](Expansion/MTG-Streets-of-New-Capenna.csv) |
| [Dominaria United](https://magic.tradingcarddex.com/sets/dominaria-united-card-list) | 451 | [`Expansion/MTG-Dominaria-United.csv`](Expansion/MTG-Dominaria-United.csv) |
| [The Brothers' War](https://magic.tradingcarddex.com/sets/the-brothers-war-card-list) | 399 | [`Expansion/MTG-The-Brothers-War.csv`](Expansion/MTG-The-Brothers-War.csv) |
| [Phyrexia: All Will Be One](https://magic.tradingcarddex.com/sets/phyrexia-all-will-be-one-card-list) | 456 | [`Expansion/MTG-Phyrexia-All-Will-Be-One.csv`](Expansion/MTG-Phyrexia-All-Will-Be-One.csv) |
| [March of the Machine](https://magic.tradingcarddex.com/sets/march-of-the-machine-card-list) | 387 | [`Expansion/MTG-March-of-the-Machine.csv`](Expansion/MTG-March-of-the-Machine.csv) |
| [March of the Machine: The Aftermath](https://magic.tradingcarddex.com/sets/march-of-the-machine-the-aftermath-card-list) | 230 | [`Expansion/MTG-March-of-the-Machine-The-Aftermath.csv`](Expansion/MTG-March-of-the-Machine-The-Aftermath.csv) |
| [Wilds of Eldraine](https://magic.tradingcarddex.com/sets/wilds-of-eldraine-card-list) | 381 | [`Expansion/MTG-Wilds-of-Eldraine.csv`](Expansion/MTG-Wilds-of-Eldraine.csv) |
| [The Lost Caverns of Ixalan](https://magic.tradingcarddex.com/sets/the-lost-caverns-of-ixalan-card-list) | 416 | [`Expansion/MTG-The-Lost-Caverns-of-Ixalan.csv`](Expansion/MTG-The-Lost-Caverns-of-Ixalan.csv) |
| [Murders at Karlov Manor](https://magic.tradingcarddex.com/sets/murders-at-karlov-manor-card-list) | 451 | [`Expansion/MTG-Murders-at-Karlov-Manor.csv`](Expansion/MTG-Murders-at-Karlov-Manor.csv) |
| [Outlaws of Thunder Junction](https://magic.tradingcarddex.com/sets/outlaws-of-thunder-junction-card-list) | 374 | [`Expansion/MTG-Outlaws-of-Thunder-Junction.csv`](Expansion/MTG-Outlaws-of-Thunder-Junction.csv) |
| [The Big Score](https://magic.tradingcarddex.com/sets/the-big-score-card-list) | 95 | [`Expansion/MTG-The-Big-Score.csv`](Expansion/MTG-The-Big-Score.csv) |
| [Bloomburrow](https://magic.tradingcarddex.com/sets/bloomburrow-card-list) | 398 | [`Expansion/MTG-Bloomburrow.csv`](Expansion/MTG-Bloomburrow.csv) |
| [Duskmourn: House of Horror](https://magic.tradingcarddex.com/sets/duskmourn-house-of-horror-card-list) | 418 | [`Expansion/MTG-Duskmourn-House-of-Horror.csv`](Expansion/MTG-Duskmourn-House-of-Horror.csv) |
| [Aetherdrift](https://magic.tradingcarddex.com/sets/aetherdrift-card-list) | 553 | [`Expansion/MTG-Aetherdrift.csv`](Expansion/MTG-Aetherdrift.csv) |
| [Tarkir: Dragonstorm](https://magic.tradingcarddex.com/sets/tarkir-dragonstorm-card-list) | 427 | [`Expansion/MTG-Tarkir-Dragonstorm.csv`](Expansion/MTG-Tarkir-Dragonstorm.csv) |
| [Final Fantasy](https://magic.tradingcarddex.com/sets/final-fantasy-card-list) | 585 | [`Expansion/MTG-Final-Fantasy.csv`](Expansion/MTG-Final-Fantasy.csv) |
| [Edge of Eternities](https://magic.tradingcarddex.com/sets/edge-of-eternities-card-list) | 399 | [`Expansion/MTG-Edge-of-Eternities.csv`](Expansion/MTG-Edge-of-Eternities.csv) |
| [Through the Omenpaths](https://magic.tradingcarddex.com/sets/through-the-omenpaths-card-list) | 188 | [`Expansion/MTG-Through-the-Omenpaths.csv`](Expansion/MTG-Through-the-Omenpaths.csv) |
| [Through the Omenpaths Bonus Sheet](https://magic.tradingcarddex.com/sets/through-the-omenpaths-bonus-sheet-card-list) | 40 | [`Expansion/MTG-Through-the-Omenpaths-Bonus-Sheet.csv`](Expansion/MTG-Through-the-Omenpaths-Bonus-Sheet.csv) |
| [Marvel Universe](https://magic.tradingcarddex.com/sets/marvel-universe-card-list) | 40 | [`Expansion/MTG-Marvel-Universe.csv`](Expansion/MTG-Marvel-Universe.csv) |
| [Marvel's Spider-Man](https://magic.tradingcarddex.com/sets/marvels-spiderman-card-list) | 286 | [`Expansion/MTG-Marvels-Spider-Man.csv`](Expansion/MTG-Marvels-Spider-Man.csv) |
| [Marvel's Spider-Man Eternal](https://magic.tradingcarddex.com/sets/marvels-spiderman-eternal-card-list) | 26 | [`Expansion/MTG-Marvels-Spider-Man-Eternal.csv`](Expansion/MTG-Marvels-Spider-Man-Eternal.csv) |
| [Avatar: The Last Airbender](https://magic.tradingcarddex.com/sets/avatar-the-last-airbender-card-list) | 110 | [`Expansion/MTG-Avatar-The-Last-Airbender.csv`](Expansion/MTG-Avatar-The-Last-Airbender.csv) |
| [Avatar: The Last Airbender Eternal](https://magic.tradingcarddex.com/sets/avatar-the-last-airbender-eternal-card-list) | 101 | [`Expansion/MTG-Avatar-The-Last-Airbender-Eternal.csv`](Expansion/MTG-Avatar-The-Last-Airbender-Eternal.csv) |
| [Lorwyn Eclipsed](https://magic.tradingcarddex.com/sets/lorwyn-eclipsed-card-list) | 99 | [`Expansion/MTG-Lorwyn-Eclipsed.csv`](Expansion/MTG-Lorwyn-Eclipsed.csv) |
| [Teenage Mutant Ninja Turtles](https://magic.tradingcarddex.com/sets/teenage-mutant-ninja-turtles-card-list) | 320 | [`Expansion/MTG-Teenage-Mutant-Ninja-Turtles.csv`](Expansion/MTG-Teenage-Mutant-Ninja-Turtles.csv) |
| [Secrets of Strixhaven](https://magic.tradingcarddex.com/sets/secrets-of-strixhaven-card-list) | 368 | [`Expansion/MTG-Secrets-of-Strixhaven.csv`](Expansion/MTG-Secrets-of-Strixhaven.csv) |
| [Marvel Super Heroes](https://magic.tradingcarddex.com/sets/marvel-super-heroes-card-list) | 453 | [`Expansion/MTG-Marvel-Super-Heroes.csv`](Expansion/MTG-Marvel-Super-Heroes.csv) |
| [The Hobbit](https://magic.tradingcarddex.com/sets/the-hobbit-card-list) | 39 | [`Expansion/MTG-The-Hobbit.csv`](Expansion/MTG-The-Hobbit.csv) |
| [Reality Fracture](https://magic.tradingcarddex.com/sets/reality-fracture-card-list) | 461 | [`Expansion/MTG-Reality-Fracture.csv`](Expansion/MTG-Reality-Fracture.csv) |
| [Star Trek](https://magic.tradingcarddex.com/sets/star-trek-card-list) | 135 | [`Expansion/MTG-Star-Trek.csv`](Expansion/MTG-Star-Trek.csv) |
| [Marvel: Darkhold Destiny](https://magic.tradingcarddex.com/sets/marvel-darkhold-destiny-card-list) | 12 | [`Expansion/MTG-Marvel-Darkhold-Destiny.csv`](Expansion/MTG-Marvel-Darkhold-Destiny.csv) |

### Promo (269 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Dragon Con](https://magic.tradingcarddex.com/sets/dragon-con-card-list) | 1 | [`Promo/MTG-Dragon-Con.csv`](Promo/MTG-Dragon-Con.csv) |
| [HarperPrism Book Promos](https://magic.tradingcarddex.com/sets/harperprism-book-promos-card-list) | 5 | [`Promo/MTG-HarperPrism-Book-Promos.csv`](Promo/MTG-HarperPrism-Book-Promos.csv) |
| [Media and Collaboration Promos](https://magic.tradingcarddex.com/sets/media-and-collaboration-promos-card-list) | 28 | [`Promo/MTG-Media-and-Collaboration-Promos.csv`](Promo/MTG-Media-and-Collaboration-Promos.csv) |
| [DCI Legend Membership](https://magic.tradingcarddex.com/sets/dci-legend-membership-card-list) | 2 | [`Promo/MTG-DCI-Legend-Membership.csv`](Promo/MTG-DCI-Legend-Membership.csv) |
| [Arena League 1996](https://magic.tradingcarddex.com/sets/arena-league-1996-card-list) | 7 | [`Promo/MTG-Arena-League-1996.csv`](Promo/MTG-Arena-League-1996.csv) |
| [Tempest Promos](https://magic.tradingcarddex.com/sets/tempest-promos-card-list) | 1 | [`Promo/MTG-Tempest-Promos.csv`](Promo/MTG-Tempest-Promos.csv) |
| [Judge Gift Cards 1998](https://magic.tradingcarddex.com/sets/judge-gift-cards-1998-card-list) | 3 | [`Promo/MTG-Judge-Gift-Cards-1998.csv`](Promo/MTG-Judge-Gift-Cards-1998.csv) |
| [Stronghold Promos](https://magic.tradingcarddex.com/sets/stronghold-promos-card-list) | 1 | [`Promo/MTG-Stronghold-Promos.csv`](Promo/MTG-Stronghold-Promos.csv) |
| [Exodus Promos](https://magic.tradingcarddex.com/sets/exodus-promos-card-list) | 1 | [`Promo/MTG-Exodus-Promos.csv`](Promo/MTG-Exodus-Promos.csv) |
| [Asia Pacific Land Program](https://magic.tradingcarddex.com/sets/asia-pacific-land-program-card-list) | 15 | [`Promo/MTG-Asia-Pacific-Land-Program.csv`](Promo/MTG-Asia-Pacific-Land-Program.csv) |
| [Urza's Saga Promos](https://magic.tradingcarddex.com/sets/urzas-saga-promos-card-list) | 1 | [`Promo/MTG-Urzas-Saga-Promos.csv`](Promo/MTG-Urzas-Saga-Promos.csv) |
| [Arena League 1999](https://magic.tradingcarddex.com/sets/arena-league-1999-card-list) | 10 | [`Promo/MTG-Arena-League-1999.csv`](Promo/MTG-Arena-League-1999.csv) |
| [Judge Gift Cards 1999](https://magic.tradingcarddex.com/sets/judge-gift-cards-1999-card-list) | 1 | [`Promo/MTG-Judge-Gift-Cards-1999.csv`](Promo/MTG-Judge-Gift-Cards-1999.csv) |
| [Urza's Legacy Promos](https://magic.tradingcarddex.com/sets/urzas-legacy-promos-card-list) | 2 | [`Promo/MTG-Urzas-Legacy-Promos.csv`](Promo/MTG-Urzas-Legacy-Promos.csv) |
| [Portal: Three Kingdoms Promos](https://magic.tradingcarddex.com/sets/portal-three-kingdoms-promos-card-list) | 2 | [`Promo/MTG-Portal-Three-Kingdoms-Promos.csv`](Promo/MTG-Portal-Three-Kingdoms-Promos.csv) |
| [Urza's Destiny Promos](https://magic.tradingcarddex.com/sets/urzas-destiny-promos-card-list) | 1 | [`Promo/MTG-Urzas-Destiny-Promos.csv`](Promo/MTG-Urzas-Destiny-Promos.csv) |
| [Guru](https://magic.tradingcarddex.com/sets/guru-card-list) | 5 | [`Promo/MTG-Guru.csv`](Promo/MTG-Guru.csv) |
| [World Championship Promos](https://magic.tradingcarddex.com/sets/world-championship-promos-card-list) | 2 | [`Promo/MTG-World-Championship-Promos.csv`](Promo/MTG-World-Championship-Promos.csv) |
| [Wizards of the Coast Online Store](https://magic.tradingcarddex.com/sets/wizards-of-the-coast-online-store-card-list) | 1 | [`Promo/MTG-Wizards-of-the-Coast-Online-Store.csv`](Promo/MTG-Wizards-of-the-Coast-Online-Store.csv) |
| [Mercadian Masques Promos](https://magic.tradingcarddex.com/sets/mercadian-masques-promos-card-list) | 1 | [`Promo/MTG-Mercadian-Masques-Promos.csv`](Promo/MTG-Mercadian-Masques-Promos.csv) |
| [Junior Super Series](https://magic.tradingcarddex.com/sets/junior-super-series-card-list) | 18 | [`Promo/MTG-Junior-Super-Series.csv`](Promo/MTG-Junior-Super-Series.csv) |
| [Arena League 2000](https://magic.tradingcarddex.com/sets/arena-league-2000-card-list) | 11 | [`Promo/MTG-Arena-League-2000.csv`](Promo/MTG-Arena-League-2000.csv) |
| [Friday Night Magic 2000](https://magic.tradingcarddex.com/sets/friday-night-magic-2000-card-list) | 11 | [`Promo/MTG-Friday-Night-Magic-2000.csv`](Promo/MTG-Friday-Night-Magic-2000.csv) |
| [Judge Gift Cards 2000](https://magic.tradingcarddex.com/sets/judge-gift-cards-2000-card-list) | 2 | [`Promo/MTG-Judge-Gift-Cards-2000.csv`](Promo/MTG-Judge-Gift-Cards-2000.csv) |
| [European Land Program](https://magic.tradingcarddex.com/sets/european-land-program-card-list) | 15 | [`Promo/MTG-European-Land-Program.csv`](Promo/MTG-European-Land-Program.csv) |
| [Nemesis Promos](https://magic.tradingcarddex.com/sets/nemesis-promos-card-list) | 1 | [`Promo/MTG-Nemesis-Promos.csv`](Promo/MTG-Nemesis-Promos.csv) |
| [Prophecy Promos](https://magic.tradingcarddex.com/sets/prophecy-promos-card-list) | 1 | [`Promo/MTG-Prophecy-Promos.csv`](Promo/MTG-Prophecy-Promos.csv) |
| [Arena League 2001](https://magic.tradingcarddex.com/sets/arena-league-2001-card-list) | 12 | [`Promo/MTG-Arena-League-2001.csv`](Promo/MTG-Arena-League-2001.csv) |
| [Friday Night Magic 2001](https://magic.tradingcarddex.com/sets/friday-night-magic-2001-card-list) | 7 | [`Promo/MTG-Friday-Night-Magic-2001.csv`](Promo/MTG-Friday-Night-Magic-2001.csv) |
| [Judge Gift Cards 2001](https://magic.tradingcarddex.com/sets/judge-gift-cards-2001-card-list) | 2 | [`Promo/MTG-Judge-Gift-Cards-2001.csv`](Promo/MTG-Judge-Gift-Cards-2001.csv) |
| [Magic Player Rewards 2001](https://magic.tradingcarddex.com/sets/magic-player-rewards-2001-card-list) | 8 | [`Promo/MTG-Magic-Player-Rewards-2001.csv`](Promo/MTG-Magic-Player-Rewards-2001.csv) |
| [Arena League 2002](https://magic.tradingcarddex.com/sets/arena-league-2002-card-list) | 5 | [`Promo/MTG-Arena-League-2002.csv`](Promo/MTG-Arena-League-2002.csv) |
| [Friday Night Magic 2002](https://magic.tradingcarddex.com/sets/friday-night-magic-2002-card-list) | 12 | [`Promo/MTG-Friday-Night-Magic-2002.csv`](Promo/MTG-Friday-Night-Magic-2002.csv) |
| [Judge Gift Cards 2002](https://magic.tradingcarddex.com/sets/judge-gift-cards-2002-card-list) | 2 | [`Promo/MTG-Judge-Gift-Cards-2002.csv`](Promo/MTG-Judge-Gift-Cards-2002.csv) |
| [Magic Player Rewards 2002](https://magic.tradingcarddex.com/sets/magic-player-rewards-2002-card-list) | 6 | [`Promo/MTG-Magic-Player-Rewards-2002.csv`](Promo/MTG-Magic-Player-Rewards-2002.csv) |
| [Magic Online Promos](https://magic.tradingcarddex.com/sets/magic-online-promos-card-list) | 3110 | [`Promo/MTG-Magic-Online-Promos.csv`](Promo/MTG-Magic-Online-Promos.csv) |
| [Onslaught Promos](https://magic.tradingcarddex.com/sets/onslaught-promos-card-list) | 1 | [`Promo/MTG-Onslaught-Promos.csv`](Promo/MTG-Onslaught-Promos.csv) |
| [Arena League 2003](https://magic.tradingcarddex.com/sets/arena-league-2003-card-list) | 8 | [`Promo/MTG-Arena-League-2003.csv`](Promo/MTG-Arena-League-2003.csv) |
| [Friday Night Magic 2003](https://magic.tradingcarddex.com/sets/friday-night-magic-2003-card-list) | 13 | [`Promo/MTG-Friday-Night-Magic-2003.csv`](Promo/MTG-Friday-Night-Magic-2003.csv) |
| [Judge Gift Cards 2003](https://magic.tradingcarddex.com/sets/judge-gift-cards-2003-card-list) | 3 | [`Promo/MTG-Judge-Gift-Cards-2003.csv`](Promo/MTG-Judge-Gift-Cards-2003.csv) |
| [Magic Player Rewards 2003](https://magic.tradingcarddex.com/sets/magic-player-rewards-2003-card-list) | 7 | [`Promo/MTG-Magic-Player-Rewards-2003.csv`](Promo/MTG-Magic-Player-Rewards-2003.csv) |
| [Legions Promos](https://magic.tradingcarddex.com/sets/legions-promos-card-list) | 1 | [`Promo/MTG-Legions-Promos.csv`](Promo/MTG-Legions-Promos.csv) |
| [Scourge Promos](https://magic.tradingcarddex.com/sets/scourge-promos-card-list) | 1 | [`Promo/MTG-Scourge-Promos.csv`](Promo/MTG-Scourge-Promos.csv) |
| [Eighth Edition Promos](https://magic.tradingcarddex.com/sets/eighth-edition-promos-card-list) | 1 | [`Promo/MTG-Eighth-Edition-Promos.csv`](Promo/MTG-Eighth-Edition-Promos.csv) |
| [Arena League 2004](https://magic.tradingcarddex.com/sets/arena-league-2004-card-list) | 14 | [`Promo/MTG-Arena-League-2004.csv`](Promo/MTG-Arena-League-2004.csv) |
| [Friday Night Magic 2004](https://magic.tradingcarddex.com/sets/friday-night-magic-2004-card-list) | 12 | [`Promo/MTG-Friday-Night-Magic-2004.csv`](Promo/MTG-Friday-Night-Magic-2004.csv) |
| [Judge Gift Cards 2004](https://magic.tradingcarddex.com/sets/judge-gift-cards-2004-card-list) | 6 | [`Promo/MTG-Judge-Gift-Cards-2004.csv`](Promo/MTG-Judge-Gift-Cards-2004.csv) |
| [Magic Player Rewards 2004](https://magic.tradingcarddex.com/sets/magic-player-rewards-2004-card-list) | 6 | [`Promo/MTG-Magic-Player-Rewards-2004.csv`](Promo/MTG-Magic-Player-Rewards-2004.csv) |
| [Darksteel Promos](https://magic.tradingcarddex.com/sets/darksteel-promos-card-list) | 1 | [`Promo/MTG-Darksteel-Promos.csv`](Promo/MTG-Darksteel-Promos.csv) |
| [Fifth Dawn Promos](https://magic.tradingcarddex.com/sets/fifth-dawn-promos-card-list) | 1 | [`Promo/MTG-Fifth-Dawn-Promos.csv`](Promo/MTG-Fifth-Dawn-Promos.csv) |
| [Mirrodin Promos](https://magic.tradingcarddex.com/sets/mirrodin-promos-card-list) | 1 | [`Promo/MTG-Mirrodin-Promos.csv`](Promo/MTG-Mirrodin-Promos.csv) |
| [Champions of Kamigawa Promos](https://magic.tradingcarddex.com/sets/champions-of-kamigawa-promos-card-list) | 1 | [`Promo/MTG-Champions-of-Kamigawa-Promos.csv`](Promo/MTG-Champions-of-Kamigawa-Promos.csv) |
| [Unhinged Promos](https://magic.tradingcarddex.com/sets/unhinged-promos-card-list) | 1 | [`Promo/MTG-Unhinged-Promos.csv`](Promo/MTG-Unhinged-Promos.csv) |
| [Arena League 2005](https://magic.tradingcarddex.com/sets/arena-league-2005-card-list) | 8 | [`Promo/MTG-Arena-League-2005.csv`](Promo/MTG-Arena-League-2005.csv) |
| [Friday Night Magic 2005](https://magic.tradingcarddex.com/sets/friday-night-magic-2005-card-list) | 12 | [`Promo/MTG-Friday-Night-Magic-2005.csv`](Promo/MTG-Friday-Night-Magic-2005.csv) |
| [Judge Gift Cards 2005](https://magic.tradingcarddex.com/sets/judge-gift-cards-2005-card-list) | 4 | [`Promo/MTG-Judge-Gift-Cards-2005.csv`](Promo/MTG-Judge-Gift-Cards-2005.csv) |
| [Junior Series Europe](https://magic.tradingcarddex.com/sets/junior-series-europe-card-list) | 8 | [`Promo/MTG-Junior-Series-Europe.csv`](Promo/MTG-Junior-Series-Europe.csv) |
| [Magic Player Rewards 2005](https://magic.tradingcarddex.com/sets/magic-player-rewards-2005-card-list) | 6 | [`Promo/MTG-Magic-Player-Rewards-2005.csv`](Promo/MTG-Magic-Player-Rewards-2005.csv) |
| [Betrayers of Kamigawa Promos](https://magic.tradingcarddex.com/sets/betrayers-of-kamigawa-promos-card-list) | 2 | [`Promo/MTG-Betrayers-of-Kamigawa-Promos.csv`](Promo/MTG-Betrayers-of-Kamigawa-Promos.csv) |
| [Saviors of Kamigawa Promos](https://magic.tradingcarddex.com/sets/saviors-of-kamigawa-promos-card-list) | 2 | [`Promo/MTG-Saviors-of-Kamigawa-Promos.csv`](Promo/MTG-Saviors-of-Kamigawa-Promos.csv) |
| [Ninth Edition Promos](https://magic.tradingcarddex.com/sets/ninth-edition-promos-card-list) | 1 | [`Promo/MTG-Ninth-Edition-Promos.csv`](Promo/MTG-Ninth-Edition-Promos.csv) |
| [Ravnica: City of Guilds Promos](https://magic.tradingcarddex.com/sets/ravnica-city-of-guilds-promos-card-list) | 2 | [`Promo/MTG-Ravnica-City-of-Guilds-Promos.csv`](Promo/MTG-Ravnica-City-of-Guilds-Promos.csv) |
| [Two-Headed Giant Tournament](https://magic.tradingcarddex.com/sets/twoheaded-giant-tournament-card-list) | 1 | [`Promo/MTG-Two-Headed-Giant-Tournament.csv`](Promo/MTG-Two-Headed-Giant-Tournament.csv) |
| [Arena League 2006](https://magic.tradingcarddex.com/sets/arena-league-2006-card-list) | 9 | [`Promo/MTG-Arena-League-2006.csv`](Promo/MTG-Arena-League-2006.csv) |
| [DCI Promos](https://magic.tradingcarddex.com/sets/dci-promos-card-list) | 79 | [`Promo/MTG-DCI-Promos.csv`](Promo/MTG-DCI-Promos.csv) |
| [Friday Night Magic 2006](https://magic.tradingcarddex.com/sets/friday-night-magic-2006-card-list) | 12 | [`Promo/MTG-Friday-Night-Magic-2006.csv`](Promo/MTG-Friday-Night-Magic-2006.csv) |
| [Judge Gift Cards 2006](https://magic.tradingcarddex.com/sets/judge-gift-cards-2006-card-list) | 4 | [`Promo/MTG-Judge-Gift-Cards-2006.csv`](Promo/MTG-Judge-Gift-Cards-2006.csv) |
| [Junior APAC Series](https://magic.tradingcarddex.com/sets/junior-apac-series-card-list) | 6 | [`Promo/MTG-Junior-APAC-Series.csv`](Promo/MTG-Junior-APAC-Series.csv) |
| [Magic Player Rewards 2006](https://magic.tradingcarddex.com/sets/magic-player-rewards-2006-card-list) | 7 | [`Promo/MTG-Magic-Player-Rewards-2006.csv`](Promo/MTG-Magic-Player-Rewards-2006.csv) |
| [Guildpact Promos](https://magic.tradingcarddex.com/sets/guildpact-promos-card-list) | 2 | [`Promo/MTG-Guildpact-Promos.csv`](Promo/MTG-Guildpact-Promos.csv) |
| [Champs and States](https://magic.tradingcarddex.com/sets/champs-and-states-card-list) | 12 | [`Promo/MTG-Champs-and-States.csv`](Promo/MTG-Champs-and-States.csv) |
| [Dissension Promos](https://magic.tradingcarddex.com/sets/dissension-promos-card-list) | 2 | [`Promo/MTG-Dissension-Promos.csv`](Promo/MTG-Dissension-Promos.csv) |
| [Coldsnap Promos](https://magic.tradingcarddex.com/sets/coldsnap-promos-card-list) | 2 | [`Promo/MTG-Coldsnap-Promos.csv`](Promo/MTG-Coldsnap-Promos.csv) |
| [Time Spiral Promos](https://magic.tradingcarddex.com/sets/time-spiral-promos-card-list) | 3 | [`Promo/MTG-Time-Spiral-Promos.csv`](Promo/MTG-Time-Spiral-Promos.csv) |
| [Friday Night Magic 2007](https://magic.tradingcarddex.com/sets/friday-night-magic-2007-card-list) | 12 | [`Promo/MTG-Friday-Night-Magic-2007.csv`](Promo/MTG-Friday-Night-Magic-2007.csv) |
| [Judge Gift Cards 2007](https://magic.tradingcarddex.com/sets/judge-gift-cards-2007-card-list) | 5 | [`Promo/MTG-Judge-Gift-Cards-2007.csv`](Promo/MTG-Judge-Gift-Cards-2007.csv) |
| [Magic Player Rewards 2007](https://magic.tradingcarddex.com/sets/magic-player-rewards-2007-card-list) | 7 | [`Promo/MTG-Magic-Player-Rewards-2007.csv`](Promo/MTG-Magic-Player-Rewards-2007.csv) |
| [Planar Chaos Promos](https://magic.tradingcarddex.com/sets/planar-chaos-promos-card-list) | 2 | [`Promo/MTG-Planar-Chaos-Promos.csv`](Promo/MTG-Planar-Chaos-Promos.csv) |
| [Pro Tour Promos](https://magic.tradingcarddex.com/sets/pro-tour-promos-card-list) | 17 | [`Promo/MTG-Pro-Tour-Promos.csv`](Promo/MTG-Pro-Tour-Promos.csv) |
| [Grand Prix Promos](https://magic.tradingcarddex.com/sets/grand-prix-promos-card-list) | 20 | [`Promo/MTG-Grand-Prix-Promos.csv`](Promo/MTG-Grand-Prix-Promos.csv) |
| [Future Sight Promos](https://magic.tradingcarddex.com/sets/future-sight-promos-card-list) | 2 | [`Promo/MTG-Future-Sight-Promos.csv`](Promo/MTG-Future-Sight-Promos.csv) |
| [Tenth Edition Promos](https://magic.tradingcarddex.com/sets/tenth-edition-promos-card-list) | 3 | [`Promo/MTG-Tenth-Edition-Promos.csv`](Promo/MTG-Tenth-Edition-Promos.csv) |
| [Lorwyn Promos](https://magic.tradingcarddex.com/sets/lorwyn-promos-card-list) | 3 | [`Promo/MTG-Lorwyn-Promos.csv`](Promo/MTG-Lorwyn-Promos.csv) |
| [Friday Night Magic 2008](https://magic.tradingcarddex.com/sets/friday-night-magic-2008-card-list) | 12 | [`Promo/MTG-Friday-Night-Magic-2008.csv`](Promo/MTG-Friday-Night-Magic-2008.csv) |
| [Judge Gift Cards 2008](https://magic.tradingcarddex.com/sets/judge-gift-cards-2008-card-list) | 5 | [`Promo/MTG-Judge-Gift-Cards-2008.csv`](Promo/MTG-Judge-Gift-Cards-2008.csv) |
| [Magic Player Rewards 2008](https://magic.tradingcarddex.com/sets/magic-player-rewards-2008-card-list) | 7 | [`Promo/MTG-Magic-Player-Rewards-2008.csv`](Promo/MTG-Magic-Player-Rewards-2008.csv) |
| [Morningtide Promos](https://magic.tradingcarddex.com/sets/morningtide-promos-card-list) | 2 | [`Promo/MTG-Morningtide-Promos.csv`](Promo/MTG-Morningtide-Promos.csv) |
| [15th Anniversary Cards](https://magic.tradingcarddex.com/sets/15th-anniversary-cards-card-list) | 2 | [`Promo/MTG-15th-Anniversary-Cards.csv`](Promo/MTG-15th-Anniversary-Cards.csv) |
| [Shadowmoor Promos](https://magic.tradingcarddex.com/sets/shadowmoor-promos-card-list) | 2 | [`Promo/MTG-Shadowmoor-Promos.csv`](Promo/MTG-Shadowmoor-Promos.csv) |
| [Eventide Promos](https://magic.tradingcarddex.com/sets/eventide-promos-card-list) | 2 | [`Promo/MTG-Eventide-Promos.csv`](Promo/MTG-Eventide-Promos.csv) |
| [Shards of Alara Promos](https://magic.tradingcarddex.com/sets/shards-of-alara-promos-card-list) | 2 | [`Promo/MTG-Shards-of-Alara-Promos.csv`](Promo/MTG-Shards-of-Alara-Promos.csv) |
| [Duels of the Planeswalkers 2009 Promos](https://magic.tradingcarddex.com/sets/duels-of-the-planeswalkers-2009-promos-card-list) | 1 | [`Promo/MTG-Duels-of-the-Planeswalkers-2009-Promos.csv`](Promo/MTG-Duels-of-the-Planeswalkers-2009-Promos.csv) |
| [Friday Night Magic 2009](https://magic.tradingcarddex.com/sets/friday-night-magic-2009-card-list) | 12 | [`Promo/MTG-Friday-Night-Magic-2009.csv`](Promo/MTG-Friday-Night-Magic-2009.csv) |
| [Judge Gift Cards 2009](https://magic.tradingcarddex.com/sets/judge-gift-cards-2009-card-list) | 10 | [`Promo/MTG-Judge-Gift-Cards-2009.csv`](Promo/MTG-Judge-Gift-Cards-2009.csv) |
| [Magic Player Rewards 2009](https://magic.tradingcarddex.com/sets/magic-player-rewards-2009-card-list) | 13 | [`Promo/MTG-Magic-Player-Rewards-2009.csv`](Promo/MTG-Magic-Player-Rewards-2009.csv) |
| [Conflux Promos](https://magic.tradingcarddex.com/sets/conflux-promos-card-list) | 2 | [`Promo/MTG-Conflux-Promos.csv`](Promo/MTG-Conflux-Promos.csv) |
| [URL/Convention Promos](https://magic.tradingcarddex.com/sets/urlconvention-promos-card-list) | 10 | [`Promo/MTG-URL-Convention-Promos.csv`](Promo/MTG-URL-Convention-Promos.csv) |
| [Alara Reborn Promos](https://magic.tradingcarddex.com/sets/alara-reborn-promos-card-list) | 3 | [`Promo/MTG-Alara-Reborn-Promos.csv`](Promo/MTG-Alara-Reborn-Promos.csv) |
| [Magic 2010 Promos](https://magic.tradingcarddex.com/sets/magic-2010-promos-card-list) | 3 | [`Promo/MTG-Magic-2010-Promos.csv`](Promo/MTG-Magic-2010-Promos.csv) |
| [Planechase Promos](https://magic.tradingcarddex.com/sets/planechase-promos-card-list) | 1 | [`Promo/MTG-Planechase-Promos.csv`](Promo/MTG-Planechase-Promos.csv) |
| [Zendikar Promos](https://magic.tradingcarddex.com/sets/zendikar-promos-card-list) | 4 | [`Promo/MTG-Zendikar-Promos.csv`](Promo/MTG-Zendikar-Promos.csv) |
| [Duels of the Planeswalkers 2010 Promos](https://magic.tradingcarddex.com/sets/duels-of-the-planeswalkers-2010-promos-card-list) | 2 | [`Promo/MTG-Duels-of-the-Planeswalkers-2010-Promos.csv`](Promo/MTG-Duels-of-the-Planeswalkers-2010-Promos.csv) |
| [Friday Night Magic 2010](https://magic.tradingcarddex.com/sets/friday-night-magic-2010-card-list) | 12 | [`Promo/MTG-Friday-Night-Magic-2010.csv`](Promo/MTG-Friday-Night-Magic-2010.csv) |
| [Judge Gift Cards 2010](https://magic.tradingcarddex.com/sets/judge-gift-cards-2010-card-list) | 8 | [`Promo/MTG-Judge-Gift-Cards-2010.csv`](Promo/MTG-Judge-Gift-Cards-2010.csv) |
| [Magic Player Rewards 2010](https://magic.tradingcarddex.com/sets/magic-player-rewards-2010-card-list) | 13 | [`Promo/MTG-Magic-Player-Rewards-2010.csv`](Promo/MTG-Magic-Player-Rewards-2010.csv) |
| [Worldwake Promos](https://magic.tradingcarddex.com/sets/worldwake-promos-card-list) | 4 | [`Promo/MTG-Worldwake-Promos.csv`](Promo/MTG-Worldwake-Promos.csv) |
| [Rise of the Eldrazi Promos](https://magic.tradingcarddex.com/sets/rise-of-the-eldrazi-promos-card-list) | 3 | [`Promo/MTG-Rise-of-the-Eldrazi-Promos.csv`](Promo/MTG-Rise-of-the-Eldrazi-Promos.csv) |
| [Magic 2011 Promos](https://magic.tradingcarddex.com/sets/magic-2011-promos-card-list) | 4 | [`Promo/MTG-Magic-2011-Promos.csv`](Promo/MTG-Magic-2011-Promos.csv) |
| [Scars of Mirrodin Promos](https://magic.tradingcarddex.com/sets/scars-of-mirrodin-promos-card-list) | 4 | [`Promo/MTG-Scars-of-Mirrodin-Promos.csv`](Promo/MTG-Scars-of-Mirrodin-Promos.csv) |
| [Duels of the Planeswalkers 2012 Promos](https://magic.tradingcarddex.com/sets/duels-of-the-planeswalkers-2012-promos-card-list) | 3 | [`Promo/MTG-Duels-of-the-Planeswalkers-2012-Promos.csv`](Promo/MTG-Duels-of-the-Planeswalkers-2012-Promos.csv) |
| [Friday Night Magic 2011](https://magic.tradingcarddex.com/sets/friday-night-magic-2011-card-list) | 12 | [`Promo/MTG-Friday-Night-Magic-2011.csv`](Promo/MTG-Friday-Night-Magic-2011.csv) |
| [Judge Gift Cards 2011](https://magic.tradingcarddex.com/sets/judge-gift-cards-2011-card-list) | 8 | [`Promo/MTG-Judge-Gift-Cards-2011.csv`](Promo/MTG-Judge-Gift-Cards-2011.csv) |
| [Magic Player Rewards 2011](https://magic.tradingcarddex.com/sets/magic-player-rewards-2011-card-list) | 7 | [`Promo/MTG-Magic-Player-Rewards-2011.csv`](Promo/MTG-Magic-Player-Rewards-2011.csv) |
| [Wizards Play Network 2011](https://magic.tradingcarddex.com/sets/wizards-play-network-2011-card-list) | 3 | [`Promo/MTG-Wizards-Play-Network-2011.csv`](Promo/MTG-Wizards-Play-Network-2011.csv) |
| [Mirrodin Besieged Promos](https://magic.tradingcarddex.com/sets/mirrodin-besieged-promos-card-list) | 4 | [`Promo/MTG-Mirrodin-Besieged-Promos.csv`](Promo/MTG-Mirrodin-Besieged-Promos.csv) |
| [New Phyrexia Promos](https://magic.tradingcarddex.com/sets/new-phyrexia-promos-card-list) | 4 | [`Promo/MTG-New-Phyrexia-Promos.csv`](Promo/MTG-New-Phyrexia-Promos.csv) |
| [Magic 2012 Promos](https://magic.tradingcarddex.com/sets/magic-2012-promos-card-list) | 3 | [`Promo/MTG-Magic-2012-Promos.csv`](Promo/MTG-Magic-2012-Promos.csv) |
| [Innistrad Promos](https://magic.tradingcarddex.com/sets/innistrad-promos-card-list) | 5 | [`Promo/MTG-Innistrad-Promos.csv`](Promo/MTG-Innistrad-Promos.csv) |
| [Duels of the Planeswalkers 2013 Promos](https://magic.tradingcarddex.com/sets/duels-of-the-planeswalkers-2013-promos-card-list) | 3 | [`Promo/MTG-Duels-of-the-Planeswalkers-2013-Promos.csv`](Promo/MTG-Duels-of-the-Planeswalkers-2013-Promos.csv) |
| [Friday Night Magic 2012](https://magic.tradingcarddex.com/sets/friday-night-magic-2012-card-list) | 13 | [`Promo/MTG-Friday-Night-Magic-2012.csv`](Promo/MTG-Friday-Night-Magic-2012.csv) |
| [IDW Comics Inserts](https://magic.tradingcarddex.com/sets/idw-comics-inserts-card-list) | 17 | [`Promo/MTG-IDW-Comics-Inserts.csv`](Promo/MTG-IDW-Comics-Inserts.csv) |
| [Judge Gift Cards 2012](https://magic.tradingcarddex.com/sets/judge-gift-cards-2012-card-list) | 9 | [`Promo/MTG-Judge-Gift-Cards-2012.csv`](Promo/MTG-Judge-Gift-Cards-2012.csv) |
| [Wizards Play Network 2012](https://magic.tradingcarddex.com/sets/wizards-play-network-2012-card-list) | 3 | [`Promo/MTG-Wizards-Play-Network-2012.csv`](Promo/MTG-Wizards-Play-Network-2012.csv) |
| [Dark Ascension Promos](https://magic.tradingcarddex.com/sets/dark-ascension-promos-card-list) | 5 | [`Promo/MTG-Dark-Ascension-Promos.csv`](Promo/MTG-Dark-Ascension-Promos.csv) |
| [Avacyn Restored Promos](https://magic.tradingcarddex.com/sets/avacyn-restored-promos-card-list) | 6 | [`Promo/MTG-Avacyn-Restored-Promos.csv`](Promo/MTG-Avacyn-Restored-Promos.csv) |
| [Magic 2013 Promos](https://magic.tradingcarddex.com/sets/magic-2013-promos-card-list) | 6 | [`Promo/MTG-Magic-2013-Promos.csv`](Promo/MTG-Magic-2013-Promos.csv) |
| [Return to Ravnica Promos](https://magic.tradingcarddex.com/sets/return-to-ravnica-promos-card-list) | 10 | [`Promo/MTG-Return-to-Ravnica-Promos.csv`](Promo/MTG-Return-to-Ravnica-Promos.csv) |
| [Duels of the Planeswalkers 2014 Promos](https://magic.tradingcarddex.com/sets/duels-of-the-planeswalkers-2014-promos-card-list) | 3 | [`Promo/MTG-Duels-of-the-Planeswalkers-2014-Promos.csv`](Promo/MTG-Duels-of-the-Planeswalkers-2014-Promos.csv) |
| [Friday Night Magic 2013](https://magic.tradingcarddex.com/sets/friday-night-magic-2013-card-list) | 12 | [`Promo/MTG-Friday-Night-Magic-2013.csv`](Promo/MTG-Friday-Night-Magic-2013.csv) |
| [Judge Gift Cards 2013](https://magic.tradingcarddex.com/sets/judge-gift-cards-2013-card-list) | 9 | [`Promo/MTG-Judge-Gift-Cards-2013.csv`](Promo/MTG-Judge-Gift-Cards-2013.csv) |
| [Gatecrash Promos](https://magic.tradingcarddex.com/sets/gatecrash-promos-card-list) | 10 | [`Promo/MTG-Gatecrash-Promos.csv`](Promo/MTG-Gatecrash-Promos.csv) |
| [World Magic Cup Qualifiers](https://magic.tradingcarddex.com/sets/world-magic-cup-qualifiers-card-list) | 5 | [`Promo/MTG-World-Magic-Cup-Qualifiers.csv`](Promo/MTG-World-Magic-Cup-Qualifiers.csv) |
| [Dragon's Maze Promos](https://magic.tradingcarddex.com/sets/dragons-maze-promos-card-list) | 6 | [`Promo/MTG-Dragons-Maze-Promos.csv`](Promo/MTG-Dragons-Maze-Promos.csv) |
| [Magic 2014 Promos](https://magic.tradingcarddex.com/sets/magic-2014-promos-card-list) | 6 | [`Promo/MTG-Magic-2014-Promos.csv`](Promo/MTG-Magic-2014-Promos.csv) |
| [San Diego Comic-Con 2013](https://magic.tradingcarddex.com/sets/san-diego-comiccon-2013-card-list) | 5 | [`Promo/MTG-San-Diego-Comic-Con-2013.csv`](Promo/MTG-San-Diego-Comic-Con-2013.csv) |
| [Theros Promos](https://magic.tradingcarddex.com/sets/theros-promos-card-list) | 10 | [`Promo/MTG-Theros-Promos.csv`](Promo/MTG-Theros-Promos.csv) |
| [Friday Night Magic 2014](https://magic.tradingcarddex.com/sets/friday-night-magic-2014-card-list) | 12 | [`Promo/MTG-Friday-Night-Magic-2014.csv`](Promo/MTG-Friday-Night-Magic-2014.csv) |
| [Judge Gift Cards 2014](https://magic.tradingcarddex.com/sets/judge-gift-cards-2014-card-list) | 13 | [`Promo/MTG-Judge-Gift-Cards-2014.csv`](Promo/MTG-Judge-Gift-Cards-2014.csv) |
| [Born of the Gods Promos](https://magic.tradingcarddex.com/sets/born-of-the-gods-promos-card-list) | 9 | [`Promo/MTG-Born-of-the-Gods-Promos.csv`](Promo/MTG-Born-of-the-Gods-Promos.csv) |
| [Journey into Nyx Promos](https://magic.tradingcarddex.com/sets/journey-into-nyx-promos-card-list) | 10 | [`Promo/MTG-Journey-into-Nyx-Promos.csv`](Promo/MTG-Journey-into-Nyx-Promos.csv) |
| [Conspiracy Promos](https://magic.tradingcarddex.com/sets/conspiracy-promos-card-list) | 1 | [`Promo/MTG-Conspiracy-Promos.csv`](Promo/MTG-Conspiracy-Promos.csv) |
| [San Diego Comic-Con 2014](https://magic.tradingcarddex.com/sets/san-diego-comiccon-2014-card-list) | 6 | [`Promo/MTG-San-Diego-Comic-Con-2014.csv`](Promo/MTG-San-Diego-Comic-Con-2014.csv) |
| [Duels of the Planeswalkers 2015 Promos](https://magic.tradingcarddex.com/sets/duels-of-the-planeswalkers-2015-promos-card-list) | 2 | [`Promo/MTG-Duels-of-the-Planeswalkers-2015-Promos.csv`](Promo/MTG-Duels-of-the-Planeswalkers-2015-Promos.csv) |
| [Magic 2015 Promos](https://magic.tradingcarddex.com/sets/magic-2015-promos-card-list) | 14 | [`Promo/MTG-Magic-2015-Promos.csv`](Promo/MTG-Magic-2015-Promos.csv) |
| [Khans of Tarkir Promos](https://magic.tradingcarddex.com/sets/khans-of-tarkir-promos-card-list) | 56 | [`Promo/MTG-Khans-of-Tarkir-Promos.csv`](Promo/MTG-Khans-of-Tarkir-Promos.csv) |
| [Friday Night Magic 2015](https://magic.tradingcarddex.com/sets/friday-night-magic-2015-card-list) | 12 | [`Promo/MTG-Friday-Night-Magic-2015.csv`](Promo/MTG-Friday-Night-Magic-2015.csv) |
| [Judge Gift Cards 2015](https://magic.tradingcarddex.com/sets/judge-gift-cards-2015-card-list) | 8 | [`Promo/MTG-Judge-Gift-Cards-2015.csv`](Promo/MTG-Judge-Gift-Cards-2015.csv) |
| [Ugin's Fate](https://magic.tradingcarddex.com/sets/ugins-fate-card-list) | 26 | [`Promo/MTG-Ugins-Fate.csv`](Promo/MTG-Ugins-Fate.csv) |
| [Fate Reforged Promos](https://magic.tradingcarddex.com/sets/fate-reforged-promos-card-list) | 43 | [`Promo/MTG-Fate-Reforged-Promos.csv`](Promo/MTG-Fate-Reforged-Promos.csv) |
| [Dragons of Tarkir Promos](https://magic.tradingcarddex.com/sets/dragons-of-tarkir-promos-card-list) | 51 | [`Promo/MTG-Dragons-of-Tarkir-Promos.csv`](Promo/MTG-Dragons-of-Tarkir-Promos.csv) |
| [Tarkir Dragonfury](https://magic.tradingcarddex.com/sets/tarkir-dragonfury-card-list) | 4 | [`Promo/MTG-Tarkir-Dragonfury.csv`](Promo/MTG-Tarkir-Dragonfury.csv) |
| [San Diego Comic-Con 2015](https://magic.tradingcarddex.com/sets/san-diego-comiccon-2015-card-list) | 5 | [`Promo/MTG-San-Diego-Comic-Con-2015.csv`](Promo/MTG-San-Diego-Comic-Con-2015.csv) |
| [Magic Origins Promos](https://magic.tradingcarddex.com/sets/magic-origins-promos-card-list) | 54 | [`Promo/MTG-Magic-Origins-Promos.csv`](Promo/MTG-Magic-Origins-Promos.csv) |
| [Battle for Zendikar Promos](https://magic.tradingcarddex.com/sets/battle-for-zendikar-promos-card-list) | 90 | [`Promo/MTG-Battle-for-Zendikar-Promos.csv`](Promo/MTG-Battle-for-Zendikar-Promos.csv) |
| [BFZ Standard Series](https://magic.tradingcarddex.com/sets/bfz-standard-series-card-list) | 5 | [`Promo/MTG-BFZ-Standard-Series.csv`](Promo/MTG-BFZ-Standard-Series.csv) |
| [Friday Night Magic 2016](https://magic.tradingcarddex.com/sets/friday-night-magic-2016-card-list) | 12 | [`Promo/MTG-Friday-Night-Magic-2016.csv`](Promo/MTG-Friday-Night-Magic-2016.csv) |
| [Judge Gift Cards 2016](https://magic.tradingcarddex.com/sets/judge-gift-cards-2016-card-list) | 8 | [`Promo/MTG-Judge-Gift-Cards-2016.csv`](Promo/MTG-Judge-Gift-Cards-2016.csv) |
| [Oath of the Gatewatch Promos](https://magic.tradingcarddex.com/sets/oath-of-the-gatewatch-promos-card-list) | 65 | [`Promo/MTG-Oath-of-the-Gatewatch-Promos.csv`](Promo/MTG-Oath-of-the-Gatewatch-Promos.csv) |
| [Shadows over Innistrad Promos](https://magic.tradingcarddex.com/sets/shadows-over-innistrad-promos-card-list) | 90 | [`Promo/MTG-Shadows-over-Innistrad-Promos.csv`](Promo/MTG-Shadows-over-Innistrad-Promos.csv) |
| [Eldritch Moon Promos](https://magic.tradingcarddex.com/sets/eldritch-moon-promos-card-list) | 77 | [`Promo/MTG-Eldritch-Moon-Promos.csv`](Promo/MTG-Eldritch-Moon-Promos.csv) |
| [Kaladesh Promos](https://magic.tradingcarddex.com/sets/kaladesh-promos-card-list) | 83 | [`Promo/MTG-Kaladesh-Promos.csv`](Promo/MTG-Kaladesh-Promos.csv) |
| [San Diego Comic-Con 2016](https://magic.tradingcarddex.com/sets/san-diego-comiccon-2016-card-list) | 5 | [`Promo/MTG-San-Diego-Comic-Con-2016.csv`](Promo/MTG-San-Diego-Comic-Con-2016.csv) |
| [Friday Night Magic 2017](https://magic.tradingcarddex.com/sets/friday-night-magic-2017-card-list) | 12 | [`Promo/MTG-Friday-Night-Magic-2017.csv`](Promo/MTG-Friday-Night-Magic-2017.csv) |
| [Judge Gift Cards 2017](https://magic.tradingcarddex.com/sets/judge-gift-cards-2017-card-list) | 9 | [`Promo/MTG-Judge-Gift-Cards-2017.csv`](Promo/MTG-Judge-Gift-Cards-2017.csv) |
| [Aether Revolt Promos](https://magic.tradingcarddex.com/sets/aether-revolt-promos-card-list) | 65 | [`Promo/MTG-Aether-Revolt-Promos.csv`](Promo/MTG-Aether-Revolt-Promos.csv) |
| [Amonkhet Promos](https://magic.tradingcarddex.com/sets/amonkhet-promos-card-list) | 77 | [`Promo/MTG-Amonkhet-Promos.csv`](Promo/MTG-Amonkhet-Promos.csv) |
| [Hour of Devastation Promos](https://magic.tradingcarddex.com/sets/hour-of-devastation-promos-card-list) | 62 | [`Promo/MTG-Hour-of-Devastation-Promos.csv`](Promo/MTG-Hour-of-Devastation-Promos.csv) |
| [San Diego Comic-Con 2017](https://magic.tradingcarddex.com/sets/san-diego-comiccon-2017-card-list) | 6 | [`Promo/MTG-San-Diego-Comic-Con-2017.csv`](Promo/MTG-San-Diego-Comic-Con-2017.csv) |
| [Ixalan Promos](https://magic.tradingcarddex.com/sets/ixalan-promos-card-list) | 120 | [`Promo/MTG-Ixalan-Promos.csv`](Promo/MTG-Ixalan-Promos.csv) |
| [XLN Standard Showdown](https://magic.tradingcarddex.com/sets/xln-standard-showdown-card-list) | 5 | [`Promo/MTG-XLN-Standard-Showdown.csv`](Promo/MTG-XLN-Standard-Showdown.csv) |
| [XLN Treasure Chest](https://magic.tradingcarddex.com/sets/xln-treasure-chest-card-list) | 10 | [`Promo/MTG-XLN-Treasure-Chest.csv`](Promo/MTG-XLN-Treasure-Chest.csv) |
| [Unstable Promos](https://magic.tradingcarddex.com/sets/unstable-promos-card-list) | 1 | [`Promo/MTG-Unstable-Promos.csv`](Promo/MTG-Unstable-Promos.csv) |
| [Friday Night Magic 2018](https://magic.tradingcarddex.com/sets/friday-night-magic-2018-card-list) | 3 | [`Promo/MTG-Friday-Night-Magic-2018.csv`](Promo/MTG-Friday-Night-Magic-2018.csv) |
| [Judge Gift Cards 2018](https://magic.tradingcarddex.com/sets/judge-gift-cards-2018-card-list) | 8 | [`Promo/MTG-Judge-Gift-Cards-2018.csv`](Promo/MTG-Judge-Gift-Cards-2018.csv) |
| [Rivals of Ixalan Promos](https://magic.tradingcarddex.com/sets/rivals-of-ixalan-promos-card-list) | 98 | [`Promo/MTG-Rivals-of-Ixalan-Promos.csv`](Promo/MTG-Rivals-of-Ixalan-Promos.csv) |
| [Nationals Promos](https://magic.tradingcarddex.com/sets/nationals-promos-card-list) | 1 | [`Promo/MTG-Nationals-Promos.csv`](Promo/MTG-Nationals-Promos.csv) |
| [Lunar New Year 2018](https://magic.tradingcarddex.com/sets/lunar-new-year-2018-card-list) | 1 | [`Promo/MTG-Lunar-New-Year-2018.csv`](Promo/MTG-Lunar-New-Year-2018.csv) |
| [Dominaria Promos](https://magic.tradingcarddex.com/sets/dominaria-promos-card-list) | 117 | [`Promo/MTG-Dominaria-Promos.csv`](Promo/MTG-Dominaria-Promos.csv) |
| [Battlebond Promos](https://magic.tradingcarddex.com/sets/battlebond-promos-card-list) | 22 | [`Promo/MTG-Battlebond-Promos.csv`](Promo/MTG-Battlebond-Promos.csv) |
| [Core Set 2019 Promos](https://magic.tradingcarddex.com/sets/core-set-2019-promos-card-list) | 95 | [`Promo/MTG-Core-Set-2019-Promos.csv`](Promo/MTG-Core-Set-2019-Promos.csv) |
| [M19 Standard Showdown](https://magic.tradingcarddex.com/sets/m19-standard-showdown-card-list) | 5 | [`Promo/MTG-M19-Standard-Showdown.csv`](Promo/MTG-M19-Standard-Showdown.csv) |
| [MTG Arena Promos](https://magic.tradingcarddex.com/sets/mtg-arena-promos-card-list) | 78 | [`Promo/MTG-MTG-Arena-Promos.csv`](Promo/MTG-MTG-Arena-Promos.csv) |
| [San Diego Comic-Con 2018](https://magic.tradingcarddex.com/sets/san-diego-comiccon-2018-card-list) | 5 | [`Promo/MTG-San-Diego-Comic-Con-2018.csv`](Promo/MTG-San-Diego-Comic-Con-2018.csv) |
| [Guilds of Ravnica Promos](https://magic.tradingcarddex.com/sets/guilds-of-ravnica-promos-card-list) | 84 | [`Promo/MTG-Guilds-of-Ravnica-Promos.csv`](Promo/MTG-Guilds-of-Ravnica-Promos.csv) |
| [GRN Ravnica Weekend](https://magic.tradingcarddex.com/sets/grn-ravnica-weekend-card-list) | 10 | [`Promo/MTG-GRN-Ravnica-Weekend.csv`](Promo/MTG-GRN-Ravnica-Weekend.csv) |
| [MagicFest 2019](https://magic.tradingcarddex.com/sets/magicfest-2019-card-list) | 7 | [`Promo/MTG-MagicFest-2019.csv`](Promo/MTG-MagicFest-2019.csv) |
| [Ravnica Allegiance Promos](https://magic.tradingcarddex.com/sets/ravnica-allegiance-promos-card-list) | 81 | [`Promo/MTG-Ravnica-Allegiance-Promos.csv`](Promo/MTG-Ravnica-Allegiance-Promos.csv) |
| [RNA Ravnica Weekend](https://magic.tradingcarddex.com/sets/rna-ravnica-weekend-card-list) | 10 | [`Promo/MTG-RNA-Ravnica-Weekend.csv`](Promo/MTG-RNA-Ravnica-Weekend.csv) |
| [Judge Gift Cards 2019](https://magic.tradingcarddex.com/sets/judge-gift-cards-2019-card-list) | 8 | [`Promo/MTG-Judge-Gift-Cards-2019.csv`](Promo/MTG-Judge-Gift-Cards-2019.csv) |
| [War of the Spark Promos](https://magic.tradingcarddex.com/sets/war-of-the-spark-promos-card-list) | 140 | [`Promo/MTG-War-of-the-Spark-Promos.csv`](Promo/MTG-War-of-the-Spark-Promos.csv) |
| [Modern Horizons Promos](https://magic.tradingcarddex.com/sets/modern-horizons-promos-card-list) | 2 | [`Promo/MTG-Modern-Horizons-Promos.csv`](Promo/MTG-Modern-Horizons-Promos.csv) |
| [Core Set 2020 Promos](https://magic.tradingcarddex.com/sets/core-set-2020-promos-card-list) | 144 | [`Promo/MTG-Core-Set-2020-Promos.csv`](Promo/MTG-Core-Set-2020-Promos.csv) |
| [M20 Promo Packs](https://magic.tradingcarddex.com/sets/m20-promo-packs-card-list) | 5 | [`Promo/MTG-M20-Promo-Packs.csv`](Promo/MTG-M20-Promo-Packs.csv) |
| [San Diego Comic-Con 2019](https://magic.tradingcarddex.com/sets/san-diego-comiccon-2019-card-list) | 5 | [`Promo/MTG-San-Diego-Comic-Con-2019.csv`](Promo/MTG-San-Diego-Comic-Con-2019.csv) |
| [Throne of Eldraine Promos](https://magic.tradingcarddex.com/sets/throne-of-eldraine-promos-card-list) | 138 | [`Promo/MTG-Throne-of-Eldraine-Promos.csv`](Promo/MTG-Throne-of-Eldraine-Promos.csv) |
| [Judge Gift Cards 2020](https://magic.tradingcarddex.com/sets/judge-gift-cards-2020-card-list) | 10 | [`Promo/MTG-Judge-Gift-Cards-2020.csv`](Promo/MTG-Judge-Gift-Cards-2020.csv) |
| [MagicFest 2020](https://magic.tradingcarddex.com/sets/magicfest-2020-card-list) | 6 | [`Promo/MTG-MagicFest-2020.csv`](Promo/MTG-MagicFest-2020.csv) |
| [Theros Beyond Death Promos](https://magic.tradingcarddex.com/sets/theros-beyond-death-promos-card-list) | 137 | [`Promo/MTG-Theros-Beyond-Death-Promos.csv`](Promo/MTG-Theros-Beyond-Death-Promos.csv) |
| [Ikoria: Lair of Behemoths Promos](https://magic.tradingcarddex.com/sets/ikoria-lair-of-behemoths-promos-card-list) | 137 | [`Promo/MTG-Ikoria-Lair-of-Behemoths-Promos.csv`](Promo/MTG-Ikoria-Lair-of-Behemoths-Promos.csv) |
| [Love Your LGS 2020](https://magic.tradingcarddex.com/sets/love-your-lgs-2020-card-list) | 2 | [`Promo/MTG-Love-Your-LGS-2020.csv`](Promo/MTG-Love-Your-LGS-2020.csv) |
| [Core Set 2021 Promos](https://magic.tradingcarddex.com/sets/core-set-2021-promos-card-list) | 137 | [`Promo/MTG-Core-Set-2021-Promos.csv`](Promo/MTG-Core-Set-2021-Promos.csv) |
| [Zendikar Rising Promos](https://magic.tradingcarddex.com/sets/zendikar-rising-promos-card-list) | 153 | [`Promo/MTG-Zendikar-Rising-Promos.csv`](Promo/MTG-Zendikar-Rising-Promos.csv) |
| [Commander Legends Promos](https://magic.tradingcarddex.com/sets/commander-legends-promos-card-list) | 6 | [`Promo/MTG-Commander-Legends-Promos.csv`](Promo/MTG-Commander-Legends-Promos.csv) |
| [Judge Gift Cards 2021](https://magic.tradingcarddex.com/sets/judge-gift-cards-2021-card-list) | 10 | [`Promo/MTG-Judge-Gift-Cards-2021.csv`](Promo/MTG-Judge-Gift-Cards-2021.csv) |
| [Year of the Ox 2021](https://magic.tradingcarddex.com/sets/year-of-the-ox-2021-card-list) | 6 | [`Promo/MTG-Year-of-the-Ox-2021.csv`](Promo/MTG-Year-of-the-Ox-2021.csv) |
| [Kaldheim Promos](https://magic.tradingcarddex.com/sets/kaldheim-promos-card-list) | 157 | [`Promo/MTG-Kaldheim-Promos.csv`](Promo/MTG-Kaldheim-Promos.csv) |
| [Strixhaven: School of Mages Promos](https://magic.tradingcarddex.com/sets/strixhaven-school-of-mages-promos-card-list) | 164 | [`Promo/MTG-Strixhaven-School-of-Mages-Promos.csv`](Promo/MTG-Strixhaven-School-of-Mages-Promos.csv) |
| [Modern Horizons 2 Promos](https://magic.tradingcarddex.com/sets/modern-horizons-2-promos-card-list) | 86 | [`Promo/MTG-Modern-Horizons-2-Promos.csv`](Promo/MTG-Modern-Horizons-2-Promos.csv) |
| [Wizards Play Network 2021](https://magic.tradingcarddex.com/sets/wizards-play-network-2021-card-list) | 6 | [`Promo/MTG-Wizards-Play-Network-2021.csv`](Promo/MTG-Wizards-Play-Network-2021.csv) |
| [Love Your LGS 2021](https://magic.tradingcarddex.com/sets/love-your-lgs-2021-card-list) | 6 | [`Promo/MTG-Love-Your-LGS-2021.csv`](Promo/MTG-Love-Your-LGS-2021.csv) |
| [Adventures in the Forgotten Realms Promos](https://magic.tradingcarddex.com/sets/adventures-in-the-forgotten-realms-promos-card-list) | 241 | [`Promo/MTG-Adventures-in-the-Forgotten-Realms-Promos.csv`](Promo/MTG-Adventures-in-the-Forgotten-Realms-Promos.csv) |
| [Innistrad: Midnight Hunt Promos](https://magic.tradingcarddex.com/sets/innistrad-midnight-hunt-promos-card-list) | 155 | [`Promo/MTG-Innistrad-Midnight-Hunt-Promos.csv`](Promo/MTG-Innistrad-Midnight-Hunt-Promos.csv) |
| [Innistrad: Crimson Vow Promos](https://magic.tradingcarddex.com/sets/innistrad-crimson-vow-promos-card-list) | 120 | [`Promo/MTG-Innistrad-Crimson-Vow-Promos.csv`](Promo/MTG-Innistrad-Crimson-Vow-Promos.csv) |
| [Judge Gift Cards 2022](https://magic.tradingcarddex.com/sets/judge-gift-cards-2022-card-list) | 10 | [`Promo/MTG-Judge-Gift-Cards-2022.csv`](Promo/MTG-Judge-Gift-Cards-2022.csv) |
| [Kamigawa: Neon Dynasty Promos](https://magic.tradingcarddex.com/sets/kamigawa-neon-dynasty-promos-card-list) | 148 | [`Promo/MTG-Kamigawa-Neon-Dynasty-Promos.csv`](Promo/MTG-Kamigawa-Neon-Dynasty-Promos.csv) |
| [Year of the Tiger 2022](https://magic.tradingcarddex.com/sets/year-of-the-tiger-2022-card-list) | 5 | [`Promo/MTG-Year-of-the-Tiger-2022.csv`](Promo/MTG-Year-of-the-Tiger-2022.csv) |
| [Wizards Play Network 2022](https://magic.tradingcarddex.com/sets/wizards-play-network-2022-card-list) | 4 | [`Promo/MTG-Wizards-Play-Network-2022.csv`](Promo/MTG-Wizards-Play-Network-2022.csv) |
| [Game Day Promos](https://magic.tradingcarddex.com/sets/game-day-promos-card-list) | 9 | [`Promo/MTG-Game-Day-Promos.csv`](Promo/MTG-Game-Day-Promos.csv) |
| [New Capenna Commander Promos](https://magic.tradingcarddex.com/sets/new-capenna-commander-promos-card-list) | 75 | [`Promo/MTG-New-Capenna-Commander-Promos.csv`](Promo/MTG-New-Capenna-Commander-Promos.csv) |
| [Streets of New Capenna Promos](https://magic.tradingcarddex.com/sets/streets-of-new-capenna-promos-card-list) | 161 | [`Promo/MTG-Streets-of-New-Capenna-Promos.csv`](Promo/MTG-Streets-of-New-Capenna-Promos.csv) |
| [Streets of New Capenna Southeast Asia Tokens](https://magic.tradingcarddex.com/sets/streets-of-new-capenna-southeast-asia-tokens-card-list) | 6 | [`Promo/MTG-Streets-of-New-Capenna-Southeast-Asia-Tokens.csv`](Promo/MTG-Streets-of-New-Capenna-Southeast-Asia-Tokens.csv) |
| [Battle for Baldur's Gate Promos](https://magic.tradingcarddex.com/sets/battle-for-baldurs-gate-promos-card-list) | 104 | [`Promo/MTG-Battle-for-Baldurs-Gate-Promos.csv`](Promo/MTG-Battle-for-Baldurs-Gate-Promos.csv) |
| [Love Your LGS 2022](https://magic.tradingcarddex.com/sets/love-your-lgs-2022-card-list) | 2 | [`Promo/MTG-Love-Your-LGS-2022.csv`](Promo/MTG-Love-Your-LGS-2022.csv) |
| [Store Championships](https://magic.tradingcarddex.com/sets/store-championships-card-list) | 44 | [`Promo/MTG-Store-Championships.csv`](Promo/MTG-Store-Championships.csv) |
| [30th Anniversary Misc Promos](https://magic.tradingcarddex.com/sets/30th-anniversary-misc-promos-card-list) | 5 | [`Promo/MTG-30th-Anniversary-Misc-Promos.csv`](Promo/MTG-30th-Anniversary-Misc-Promos.csv) |
| [30th Anniversary Play Promos](https://magic.tradingcarddex.com/sets/30th-anniversary-play-promos-card-list) | 23 | [`Promo/MTG-30th-Anniversary-Play-Promos.csv`](Promo/MTG-30th-Anniversary-Play-Promos.csv) |
| [30th Anniversary History Promos](https://magic.tradingcarddex.com/sets/30th-anniversary-history-promos-card-list) | 10 | [`Promo/MTG-30th-Anniversary-History-Promos.csv`](Promo/MTG-30th-Anniversary-History-Promos.csv) |
| [Dominaria United Promos](https://magic.tradingcarddex.com/sets/dominaria-united-promos-card-list) | 161 | [`Promo/MTG-Dominaria-United-Promos.csv`](Promo/MTG-Dominaria-United-Promos.csv) |
| [Regional Championship Qualifiers 2022](https://magic.tradingcarddex.com/sets/regional-championship-qualifiers-2022-card-list) | 3 | [`Promo/MTG-Regional-Championship-Qualifiers-2022.csv`](Promo/MTG-Regional-Championship-Qualifiers-2022.csv) |
| [The Brothers' War Promos](https://magic.tradingcarddex.com/sets/the-brothers-war-promos-card-list) | 171 | [`Promo/MTG-The-Brothers-War-Promos.csv`](Promo/MTG-The-Brothers-War-Promos.csv) |
| [Eternal Weekend](https://magic.tradingcarddex.com/sets/eternal-weekend-card-list) | 8 | [`Promo/MTG-Eternal-Weekend.csv`](Promo/MTG-Eternal-Weekend.csv) |
| [Judge Gift Cards 2023](https://magic.tradingcarddex.com/sets/judge-gift-cards-2023-card-list) | 10 | [`Promo/MTG-Judge-Gift-Cards-2023.csv`](Promo/MTG-Judge-Gift-Cards-2023.csv) |
| [Wizards Play Network 2023](https://magic.tradingcarddex.com/sets/wizards-play-network-2023-card-list) | 9 | [`Promo/MTG-Wizards-Play-Network-2023.csv`](Promo/MTG-Wizards-Play-Network-2023.csv) |
| [Regional Championship Qualifiers 2023](https://magic.tradingcarddex.com/sets/regional-championship-qualifiers-2023-card-list) | 3 | [`Promo/MTG-Regional-Championship-Qualifiers-2023.csv`](Promo/MTG-Regional-Championship-Qualifiers-2023.csv) |
| [Phyrexia: All Will Be One Promos](https://magic.tradingcarddex.com/sets/phyrexia-all-will-be-one-promos-card-list) | 160 | [`Promo/MTG-Phyrexia-All-Will-Be-One-Promos.csv`](Promo/MTG-Phyrexia-All-Will-Be-One-Promos.csv) |
| [Year of the Rabbit 2023](https://magic.tradingcarddex.com/sets/year-of-the-rabbit-2023-card-list) | 6 | [`Promo/MTG-Year-of-the-Rabbit-2023.csv`](Promo/MTG-Year-of-the-Rabbit-2023.csv) |
| [Secret Lair Showdown](https://magic.tradingcarddex.com/sets/secret-lair-showdown-card-list) | 43 | [`Promo/MTG-Secret-Lair-Showdown.csv`](Promo/MTG-Secret-Lair-Showdown.csv) |
| [March of the Machine Promos](https://magic.tradingcarddex.com/sets/march-of-the-machine-promos-card-list) | 134 | [`Promo/MTG-March-of-the-Machine-Promos.csv`](Promo/MTG-March-of-the-Machine-Promos.csv) |
| [Tales of Middle-earth Promos](https://magic.tradingcarddex.com/sets/tales-of-middleearth-promos-card-list) | 86 | [`Promo/MTG-Tales-of-Middle-earth-Promos.csv`](Promo/MTG-Tales-of-Middle-earth-Promos.csv) |
| [MagicFest 2023](https://magic.tradingcarddex.com/sets/magicfest-2023-card-list) | 4 | [`Promo/MTG-MagicFest-2023.csv`](Promo/MTG-MagicFest-2023.csv) |
| [Time Spiral Remastered Promos](https://magic.tradingcarddex.com/sets/time-spiral-remastered-promos-card-list) | 3 | [`Promo/MTG-Time-Spiral-Remastered-Promos.csv`](Promo/MTG-Time-Spiral-Remastered-Promos.csv) |
| [Wilds of Eldraine Promos](https://magic.tradingcarddex.com/sets/wilds-of-eldraine-promos-card-list) | 160 | [`Promo/MTG-Wilds-of-Eldraine-Promos.csv`](Promo/MTG-Wilds-of-Eldraine-Promos.csv) |
| [March of the Machine: The Aftermath Promos](https://magic.tradingcarddex.com/sets/march-of-the-machine-the-aftermath-promos-card-list) | 8 | [`Promo/MTG-March-of-the-Machine-The-Aftermath-Promos.csv`](Promo/MTG-March-of-the-Machine-The-Aftermath-Promos.csv) |
| [The Lost Caverns of Ixalan Promos](https://magic.tradingcarddex.com/sets/the-lost-caverns-of-ixalan-promos-card-list) | 136 | [`Promo/MTG-The-Lost-Caverns-of-Ixalan-Promos.csv`](Promo/MTG-The-Lost-Caverns-of-Ixalan-Promos.csv) |
| [MagicFest 2024](https://magic.tradingcarddex.com/sets/magicfest-2024-card-list) | 2 | [`Promo/MTG-MagicFest-2024.csv`](Promo/MTG-MagicFest-2024.csv) |
| [Wizards Play Network 2024](https://magic.tradingcarddex.com/sets/wizards-play-network-2024-card-list) | 18 | [`Promo/MTG-Wizards-Play-Network-2024.csv`](Promo/MTG-Wizards-Play-Network-2024.csv) |
| [Year of the Dragon 2024](https://magic.tradingcarddex.com/sets/year-of-the-dragon-2024-card-list) | 7 | [`Promo/MTG-Year-of-the-Dragon-2024.csv`](Promo/MTG-Year-of-the-Dragon-2024.csv) |
| [Murders at Karlov Manor Promos](https://magic.tradingcarddex.com/sets/murders-at-karlov-manor-promos-card-list) | 180 | [`Promo/MTG-Murders-at-Karlov-Manor-Promos.csv`](Promo/MTG-Murders-at-Karlov-Manor-Promos.csv) |
| [MKM Standard Showdown](https://magic.tradingcarddex.com/sets/mkm-standard-showdown-card-list) | 5 | [`Promo/MTG-MKM-Standard-Showdown.csv`](Promo/MTG-MKM-Standard-Showdown.csv) |
| [Outlaws of Thunder Junction Promos](https://magic.tradingcarddex.com/sets/outlaws-of-thunder-junction-promos-card-list) | 160 | [`Promo/MTG-Outlaws-of-Thunder-Junction-Promos.csv`](Promo/MTG-Outlaws-of-Thunder-Junction-Promos.csv) |
| [Modern Horizons 3 Promos](https://magic.tradingcarddex.com/sets/modern-horizons-3-promos-card-list) | 85 | [`Promo/MTG-Modern-Horizons-3-Promos.csv`](Promo/MTG-Modern-Horizons-3-Promos.csv) |
| [Bloomburrow Promos](https://magic.tradingcarddex.com/sets/bloomburrow-promos-card-list) | 160 | [`Promo/MTG-Bloomburrow-Promos.csv`](Promo/MTG-Bloomburrow-Promos.csv) |
| [Cowboy Bebop](https://magic.tradingcarddex.com/sets/cowboy-bebop-card-list) | 5 | [`Promo/MTG-Cowboy-Bebop.csv`](Promo/MTG-Cowboy-Bebop.csv) |
| [Love Your LGS 2024](https://magic.tradingcarddex.com/sets/love-your-lgs-2024-card-list) | 1 | [`Promo/MTG-Love-Your-LGS-2024.csv`](Promo/MTG-Love-Your-LGS-2024.csv) |
| [Duskmourn: House of Horror Promos](https://magic.tradingcarddex.com/sets/duskmourn-house-of-horror-promos-card-list) | 160 | [`Promo/MTG-Duskmourn-House-of-Horror-Promos.csv`](Promo/MTG-Duskmourn-House-of-Horror-Promos.csv) |
| [Tales of Middle-earth Deluxe Commander Kit](https://magic.tradingcarddex.com/sets/tales-of-middleearth-deluxe-commander-kit-card-list) | 4 | [`Promo/MTG-Tales-of-Middle-earth-Deluxe-Commander-Kit.csv`](Promo/MTG-Tales-of-Middle-earth-Deluxe-Commander-Kit.csv) |
| [Foundations Promos](https://magic.tradingcarddex.com/sets/foundations-promos-card-list) | 87 | [`Promo/MTG-Foundations-Promos.csv`](Promo/MTG-Foundations-Promos.csv) |
| [Wizards Play Network 2025](https://magic.tradingcarddex.com/sets/wizards-play-network-2025-card-list) | 10 | [`Promo/MTG-Wizards-Play-Network-2025.csv`](Promo/MTG-Wizards-Play-Network-2025.csv) |
| [Spotlight Series](https://magic.tradingcarddex.com/sets/spotlight-series-card-list) | 4 | [`Promo/MTG-Spotlight-Series.csv`](Promo/MTG-Spotlight-Series.csv) |
| [MagicFest 2025](https://magic.tradingcarddex.com/sets/magicfest-2025-card-list) | 17 | [`Promo/MTG-MagicFest-2025.csv`](Promo/MTG-MagicFest-2025.csv) |
| [Aetherdrift Promos](https://magic.tradingcarddex.com/sets/aetherdrift-promos-card-list) | 160 | [`Promo/MTG-Aetherdrift-Promos.csv`](Promo/MTG-Aetherdrift-Promos.csv) |
| [Year of the Snake 2025](https://magic.tradingcarddex.com/sets/year-of-the-snake-2025-card-list) | 6 | [`Promo/MTG-Year-of-the-Snake-2025.csv`](Promo/MTG-Year-of-the-Snake-2025.csv) |
| [Love Your LGS 2025](https://magic.tradingcarddex.com/sets/love-your-lgs-2025-card-list) | 2 | [`Promo/MTG-Love-Your-LGS-2025.csv`](Promo/MTG-Love-Your-LGS-2025.csv) |
| [Tarkir: Dragonstorm Promos](https://magic.tradingcarddex.com/sets/tarkir-dragonstorm-promos-card-list) | 160 | [`Promo/MTG-Tarkir-Dragonstorm-Promos.csv`](Promo/MTG-Tarkir-Dragonstorm-Promos.csv) |
| [FIN Standard Showdown](https://magic.tradingcarddex.com/sets/fin-standard-showdown-card-list) | 2 | [`Promo/MTG-FIN-Standard-Showdown.csv`](Promo/MTG-FIN-Standard-Showdown.csv) |
| [Final Fantasy Promos](https://magic.tradingcarddex.com/sets/final-fantasy-promos-card-list) | 94 | [`Promo/MTG-Final-Fantasy-Promos.csv`](Promo/MTG-Final-Fantasy-Promos.csv) |
| [Edge of Eternities Promos](https://magic.tradingcarddex.com/sets/edge-of-eternities-promos-card-list) | 160 | [`Promo/MTG-Edge-of-Eternities-Promos.csv`](Promo/MTG-Edge-of-Eternities-Promos.csv) |
| [The Big Score Promos](https://magic.tradingcarddex.com/sets/the-big-score-promos-card-list) | 5 | [`Promo/MTG-The-Big-Score-Promos.csv`](Promo/MTG-The-Big-Score-Promos.csv) |
| [Marvel's Spider-Man Promos](https://magic.tradingcarddex.com/sets/marvels-spiderman-promos-card-list) | 7 | [`Promo/MTG-Marvels-Spider-Man-Promos.csv`](Promo/MTG-Marvels-Spider-Man-Promos.csv) |

### Masters (29 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Chronicles](https://magic.tradingcarddex.com/sets/chronicles-card-list) | 125 | [`Masters/MTG-Chronicles.csv`](Masters/MTG-Chronicles.csv) |
| [Masters Edition](https://magic.tradingcarddex.com/sets/masters-edition-card-list) | 195 | [`Masters/MTG-Masters-Edition.csv`](Masters/MTG-Masters-Edition.csv) |
| [Masters Edition II](https://magic.tradingcarddex.com/sets/masters-edition-ii-card-list) | 245 | [`Masters/MTG-Masters-Edition-II.csv`](Masters/MTG-Masters-Edition-II.csv) |
| [Masters Edition III](https://magic.tradingcarddex.com/sets/masters-edition-iii-card-list) | 230 | [`Masters/MTG-Masters-Edition-III.csv`](Masters/MTG-Masters-Edition-III.csv) |
| [Masters Edition IV](https://magic.tradingcarddex.com/sets/masters-edition-iv-card-list) | 269 | [`Masters/MTG-Masters-Edition-IV.csv`](Masters/MTG-Masters-Edition-IV.csv) |
| [Modern Masters](https://magic.tradingcarddex.com/sets/modern-masters-card-list) | 229 | [`Masters/MTG-Modern-Masters.csv`](Masters/MTG-Modern-Masters.csv) |
| [Vintage Masters](https://magic.tradingcarddex.com/sets/vintage-masters-card-list) | 325 | [`Masters/MTG-Vintage-Masters.csv`](Masters/MTG-Vintage-Masters.csv) |
| [Tempest Remastered](https://magic.tradingcarddex.com/sets/tempest-remastered-card-list) | 269 | [`Masters/MTG-Tempest-Remastered.csv`](Masters/MTG-Tempest-Remastered.csv) |
| [Modern Masters 2015](https://magic.tradingcarddex.com/sets/modern-masters-2015-card-list) | 249 | [`Masters/MTG-Modern-Masters-2015.csv`](Masters/MTG-Modern-Masters-2015.csv) |
| [Eternal Masters](https://magic.tradingcarddex.com/sets/eternal-masters-card-list) | 249 | [`Masters/MTG-Eternal-Masters.csv`](Masters/MTG-Eternal-Masters.csv) |
| [Modern Masters 2017](https://magic.tradingcarddex.com/sets/modern-masters-2017-card-list) | 249 | [`Masters/MTG-Modern-Masters-2017.csv`](Masters/MTG-Modern-Masters-2017.csv) |
| [Iconic Masters](https://magic.tradingcarddex.com/sets/iconic-masters-card-list) | 249 | [`Masters/MTG-Iconic-Masters.csv`](Masters/MTG-Iconic-Masters.csv) |
| [Masters 25](https://magic.tradingcarddex.com/sets/masters-25-card-list) | 249 | [`Masters/MTG-Masters-25.csv`](Masters/MTG-Masters-25.csv) |
| [Ultimate Masters](https://magic.tradingcarddex.com/sets/ultimate-masters-card-list) | 254 | [`Masters/MTG-Ultimate-Masters.csv`](Masters/MTG-Ultimate-Masters.csv) |
| [Double Masters](https://magic.tradingcarddex.com/sets/double-masters-card-list) | 384 | [`Masters/MTG-Double-Masters.csv`](Masters/MTG-Double-Masters.csv) |
| [Amonkhet Remastered](https://magic.tradingcarddex.com/sets/amonkhet-remastered-card-list) | 339 | [`Masters/MTG-Amonkhet-Remastered.csv`](Masters/MTG-Amonkhet-Remastered.csv) |
| [The List](https://magic.tradingcarddex.com/sets/the-list-card-list) | 5044 | [`Masters/MTG-The-List.csv`](Masters/MTG-The-List.csv) |
| [Kaladesh Remastered](https://magic.tradingcarddex.com/sets/kaladesh-remastered-card-list) | 302 | [`Masters/MTG-Kaladesh-Remastered.csv`](Masters/MTG-Kaladesh-Remastered.csv) |
| [Time Spiral Remastered](https://magic.tradingcarddex.com/sets/time-spiral-remastered-card-list) | 411 | [`Masters/MTG-Time-Spiral-Remastered.csv`](Masters/MTG-Time-Spiral-Remastered.csv) |
| [Universes Within](https://magic.tradingcarddex.com/sets/universes-within-card-list) | 30 | [`Masters/MTG-Universes-Within.csv`](Masters/MTG-Universes-Within.csv) |
| [Double Masters 2022](https://magic.tradingcarddex.com/sets/double-masters-2022-card-list) | 579 | [`Masters/MTG-Double-Masters-2022.csv`](Masters/MTG-Double-Masters-2022.csv) |
| [Dominaria Remastered](https://magic.tradingcarddex.com/sets/dominaria-remastered-card-list) | 457 | [`Masters/MTG-Dominaria-Remastered.csv`](Masters/MTG-Dominaria-Remastered.csv) |
| [Shadows of the Past](https://magic.tradingcarddex.com/sets/shadows-of-the-past-card-list) | 76 | [`Masters/MTG-Shadows-of-the-Past.csv`](Masters/MTG-Shadows-of-the-Past.csv) |
| [Shadows over Innistrad Remastered](https://magic.tradingcarddex.com/sets/shadows-over-innistrad-remastered-card-list) | 294 | [`Masters/MTG-Shadows-over-Innistrad-Remastered.csv`](Masters/MTG-Shadows-over-Innistrad-Remastered.csv) |
| [Commander Masters](https://magic.tradingcarddex.com/sets/commander-masters-card-list) | 1067 | [`Masters/MTG-Commander-Masters.csv`](Masters/MTG-Commander-Masters.csv) |
| [Ravnica Remastered](https://magic.tradingcarddex.com/sets/ravnica-remastered-card-list) | 531 | [`Masters/MTG-Ravnica-Remastered.csv`](Masters/MTG-Ravnica-Remastered.csv) |
| [Mystery Booster 2](https://magic.tradingcarddex.com/sets/mystery-booster-2-card-list) | 385 | [`Masters/MTG-Mystery-Booster-2.csv`](Masters/MTG-Mystery-Booster-2.csv) |
| [Pioneer Masters](https://magic.tradingcarddex.com/sets/pioneer-masters-card-list) | 398 | [`Masters/MTG-Pioneer-Masters.csv`](Masters/MTG-Pioneer-Masters.csv) |
| [Innistrad Remastered](https://magic.tradingcarddex.com/sets/innistrad-remastered-card-list) | 495 | [`Masters/MTG-Innistrad-Remastered.csv`](Masters/MTG-Innistrad-Remastered.csv) |

### Box (39 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Rivals Quick Start Set](https://magic.tradingcarddex.com/sets/rivals-quick-start-set-card-list) | 65 | [`Box/MTG-Rivals-Quick-Start-Set.csv`](Box/MTG-Rivals-Quick-Start-Set.csv) |
| [Multiverse Gift Box](https://magic.tradingcarddex.com/sets/multiverse-gift-box-card-list) | 10 | [`Box/MTG-Multiverse-Gift-Box.csv`](Box/MTG-Multiverse-Gift-Box.csv) |
| [Astral Cards](https://magic.tradingcarddex.com/sets/astral-cards-card-list) | 12 | [`Box/MTG-Astral-Cards.csv`](Box/MTG-Astral-Cards.csv) |
| [Anthologies](https://magic.tradingcarddex.com/sets/anthologies-card-list) | 85 | [`Box/MTG-Anthologies.csv`](Box/MTG-Anthologies.csv) |
| [Battle Royale Box Set](https://magic.tradingcarddex.com/sets/battle-royale-box-set-card-list) | 136 | [`Box/MTG-Battle-Royale-Box-Set.csv`](Box/MTG-Battle-Royale-Box-Set.csv) |
| [Beatdown Box Set](https://magic.tradingcarddex.com/sets/beatdown-box-set-card-list) | 90 | [`Box/MTG-Beatdown-Box-Set.csv`](Box/MTG-Beatdown-Box-Set.csv) |
| [Deckmasters](https://magic.tradingcarddex.com/sets/deckmasters-card-list) | 58 | [`Box/MTG-Deckmasters.csv`](Box/MTG-Deckmasters.csv) |
| [Hachette UK](https://magic.tradingcarddex.com/sets/hachette-uk-card-list) | 60 | [`Box/MTG-Hachette-UK.csv`](Box/MTG-Hachette-UK.csv) |
| [Coldsnap Theme Decks](https://magic.tradingcarddex.com/sets/coldsnap-theme-decks-card-list) | 62 | [`Box/MTG-Coldsnap-Theme-Decks.csv`](Box/MTG-Coldsnap-Theme-Decks.csv) |
| [Duels of the Planeswalkers](https://magic.tradingcarddex.com/sets/duels-of-the-planeswalkers-card-list) | 113 | [`Box/MTG-Duels-of-the-Planeswalkers.csv`](Box/MTG-Duels-of-the-Planeswalkers.csv) |
| [Magic Online Theme Decks](https://magic.tradingcarddex.com/sets/magic-online-theme-decks-card-list) | 197 | [`Box/MTG-Magic-Online-Theme-Decks.csv`](Box/MTG-Magic-Online-Theme-Decks.csv) |
| [Modern Event Deck 2014](https://magic.tradingcarddex.com/sets/modern-event-deck-2014-card-list) | 26 | [`Box/MTG-Modern-Event-Deck-2014.csv`](Box/MTG-Modern-Event-Deck-2014.csv) |
| [2017 Gift Pack](https://magic.tradingcarddex.com/sets/2017-gift-pack-card-list) | 5 | [`Box/MTG-2017-Gift-Pack.csv`](Box/MTG-2017-Gift-Pack.csv) |
| [Explorers of Ixalan](https://magic.tradingcarddex.com/sets/explorers-of-ixalan-card-list) | 48 | [`Box/MTG-Explorers-of-Ixalan.csv`](Box/MTG-Explorers-of-Ixalan.csv) |
| [GRN Guild Kit](https://magic.tradingcarddex.com/sets/grn-guild-kit-card-list) | 127 | [`Box/MTG-GRN-Guild-Kit.csv`](Box/MTG-GRN-Guild-Kit.csv) |
| [Game Night](https://magic.tradingcarddex.com/sets/game-night-card-list) | 68 | [`Box/MTG-Game-Night.csv`](Box/MTG-Game-Night.csv) |
| [M19 Gift Pack](https://magic.tradingcarddex.com/sets/m19-gift-pack-card-list) | 5 | [`Box/MTG-M19-Gift-Pack.csv`](Box/MTG-M19-Gift-Pack.csv) |
| [RNA Guild Kit](https://magic.tradingcarddex.com/sets/rna-guild-kit-card-list) | 133 | [`Box/MTG-RNA-Guild-Kit.csv`](Box/MTG-RNA-Guild-Kit.csv) |
| [Game Night 2019](https://magic.tradingcarddex.com/sets/game-night-2019-card-list) | 64 | [`Box/MTG-Game-Night-2019.csv`](Box/MTG-Game-Night-2019.csv) |
| [Historic Anthology 1](https://magic.tradingcarddex.com/sets/historic-anthology-1-card-list) | 20 | [`Box/MTG-Historic-Anthology-1.csv`](Box/MTG-Historic-Anthology-1.csv) |
| [Secret Lair Drop](https://magic.tradingcarddex.com/sets/secret-lair-drop-card-list) | 2060 | [`Box/MTG-Secret-Lair-Drop.csv`](Box/MTG-Secret-Lair-Drop.csv) |
| [Historic Anthology 2](https://magic.tradingcarddex.com/sets/historic-anthology-2-card-list) | 25 | [`Box/MTG-Historic-Anthology-2.csv`](Box/MTG-Historic-Anthology-2.csv) |
| [Historic Anthology 3](https://magic.tradingcarddex.com/sets/historic-anthology-3-card-list) | 27 | [`Box/MTG-Historic-Anthology-3.csv`](Box/MTG-Historic-Anthology-3.csv) |
| [Secret Lair: Ultimate Edition](https://magic.tradingcarddex.com/sets/secret-lair-ultimate-edition-card-list) | 16 | [`Box/MTG-Secret-Lair-Ultimate-Edition.csv`](Box/MTG-Secret-Lair-Ultimate-Edition.csv) |
| [Historic Anthology 4](https://magic.tradingcarddex.com/sets/historic-anthology-4-card-list) | 25 | [`Box/MTG-Historic-Anthology-4.csv`](Box/MTG-Historic-Anthology-4.csv) |
| [Historic Anthology 5](https://magic.tradingcarddex.com/sets/historic-anthology-5-card-list) | 25 | [`Box/MTG-Historic-Anthology-5.csv`](Box/MTG-Historic-Anthology-5.csv) |
| [Pioneer Challenger Decks 2021](https://magic.tradingcarddex.com/sets/pioneer-challenger-decks-2021-card-list) | 10 | [`Box/MTG-Pioneer-Challenger-Decks-2021.csv`](Box/MTG-Pioneer-Challenger-Decks-2021.csv) |
| [Challenger Decks 2022](https://magic.tradingcarddex.com/sets/challenger-decks-2022-card-list) | 1 | [`Box/MTG-Challenger-Decks-2022.csv`](Box/MTG-Challenger-Decks-2022.csv) |
| [Explorer Anthology 1](https://magic.tradingcarddex.com/sets/explorer-anthology-1-card-list) | 20 | [`Box/MTG-Explorer-Anthology-1.csv`](Box/MTG-Explorer-Anthology-1.csv) |
| [Historic Anthology 6](https://magic.tradingcarddex.com/sets/historic-anthology-6-card-list) | 20 | [`Box/MTG-Historic-Anthology-6.csv`](Box/MTG-Historic-Anthology-6.csv) |
| [Game Night: Free-for-All](https://magic.tradingcarddex.com/sets/game-night-freeforall-card-list) | 135 | [`Box/MTG-Game-Night-Free-for-All.csv`](Box/MTG-Game-Night-Free-for-All.csv) |
| [Secret Lair 30th Anniversary Countdown Kit](https://magic.tradingcarddex.com/sets/secret-lair-30th-anniversary-countdown-kit-card-list) | 31 | [`Box/MTG-Secret-Lair-30th-Anniversary-Countdown-Kit.csv`](Box/MTG-Secret-Lair-30th-Anniversary-Countdown-Kit.csv) |
| [Explorer Anthology 2](https://magic.tradingcarddex.com/sets/explorer-anthology-2-card-list) | 25 | [`Box/MTG-Explorer-Anthology-2.csv`](Box/MTG-Explorer-Anthology-2.csv) |
| [Explorer Anthology 3](https://magic.tradingcarddex.com/sets/explorer-anthology-3-card-list) | 25 | [`Box/MTG-Explorer-Anthology-3.csv`](Box/MTG-Explorer-Anthology-3.csv) |
| [Historic Anthology 7](https://magic.tradingcarddex.com/sets/historic-anthology-7-card-list) | 25 | [`Box/MTG-Historic-Anthology-7.csv`](Box/MTG-Historic-Anthology-7.csv) |
| [Pioneer Anthology 1](https://magic.tradingcarddex.com/sets/pioneer-anthology-1-card-list) | 11 | [`Box/MTG-Pioneer-Anthology-1.csv`](Box/MTG-Pioneer-Anthology-1.csv) |
| [Arena Anthology 1](https://magic.tradingcarddex.com/sets/arena-anthology-1-card-list) | 26 | [`Box/MTG-Arena-Anthology-1.csv`](Box/MTG-Arena-Anthology-1.csv) |
| [Arena Anthology 2](https://magic.tradingcarddex.com/sets/arena-anthology-2-card-list) | 25 | [`Box/MTG-Arena-Anthology-2.csv`](Box/MTG-Arena-Anthology-2.csv) |
| [The Zeta Set](https://magic.tradingcarddex.com/sets/the-zeta-set-card-list) | 363 | [`Box/MTG-The-Zeta-Set.csv`](Box/MTG-The-Zeta-Set.csv) |

### Starter (15 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Introductory Two-Player Set](https://magic.tradingcarddex.com/sets/introductory-twoplayer-set-card-list) | 67 | [`Starter/MTG-Introductory-Two-Player-Set.csv`](Starter/MTG-Introductory-Two-Player-Set.csv) |
| [Portal](https://magic.tradingcarddex.com/sets/portal-card-list) | 228 | [`Starter/MTG-Portal.csv`](Starter/MTG-Portal.csv) |
| [Portal Second Age](https://magic.tradingcarddex.com/sets/portal-second-age-card-list) | 165 | [`Starter/MTG-Portal-Second-Age.csv`](Starter/MTG-Portal-Second-Age.csv) |
| [Portal Three Kingdoms](https://magic.tradingcarddex.com/sets/portal-three-kingdoms-card-list) | 180 | [`Starter/MTG-Portal-Three-Kingdoms.csv`](Starter/MTG-Portal-Three-Kingdoms.csv) |
| [Starter 1999](https://magic.tradingcarddex.com/sets/starter-1999-card-list) | 173 | [`Starter/MTG-Starter-1999.csv`](Starter/MTG-Starter-1999.csv) |
| [Starter 2000](https://magic.tradingcarddex.com/sets/starter-2000-card-list) | 20 | [`Starter/MTG-Starter-2000.csv`](Starter/MTG-Starter-2000.csv) |
| [Magic 2015 Clash Pack](https://magic.tradingcarddex.com/sets/magic-2015-clash-pack-card-list) | 6 | [`Starter/MTG-Magic-2015-Clash-Pack.csv`](Starter/MTG-Magic-2015-Clash-Pack.csv) |
| [Fate Reforged Clash Pack](https://magic.tradingcarddex.com/sets/fate-reforged-clash-pack-card-list) | 6 | [`Starter/MTG-Fate-Reforged-Clash-Pack.csv`](Starter/MTG-Fate-Reforged-Clash-Pack.csv) |
| [Magic Origins Clash Pack](https://magic.tradingcarddex.com/sets/magic-origins-clash-pack-card-list) | 6 | [`Starter/MTG-Magic-Origins-Clash-Pack.csv`](Starter/MTG-Magic-Origins-Clash-Pack.csv) |
| [Welcome Deck 2016](https://magic.tradingcarddex.com/sets/welcome-deck-2016-card-list) | 16 | [`Starter/MTG-Welcome-Deck-2016.csv`](Starter/MTG-Welcome-Deck-2016.csv) |
| [Welcome Deck 2017](https://magic.tradingcarddex.com/sets/welcome-deck-2017-card-list) | 30 | [`Starter/MTG-Welcome-Deck-2017.csv`](Starter/MTG-Welcome-Deck-2017.csv) |
| [Arena New Player Experience](https://magic.tradingcarddex.com/sets/arena-new-player-experience-card-list) | 46 | [`Starter/MTG-Arena-New-Player-Experience.csv`](Starter/MTG-Arena-New-Player-Experience.csv) |
| [Arena New Player Experience Cards](https://magic.tradingcarddex.com/sets/arena-new-player-experience-cards-card-list) | 14 | [`Starter/MTG-Arena-New-Player-Experience-Cards.csv`](Starter/MTG-Arena-New-Player-Experience-Cards.csv) |
| [Jumpstart Arena Exclusives](https://magic.tradingcarddex.com/sets/jumpstart-arena-exclusives-card-list) | 18 | [`Starter/MTG-Jumpstart-Arena-Exclusives.csv`](Starter/MTG-Jumpstart-Arena-Exclusives.csv) |
| [Arena Beginner Set](https://magic.tradingcarddex.com/sets/arena-beginner-set-card-list) | 120 | [`Starter/MTG-Arena-Beginner-Set.csv`](Starter/MTG-Arena-Beginner-Set.csv) |

### Vanguard (2 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Vanguard Series](https://magic.tradingcarddex.com/sets/vanguard-series-card-list) | 32 | [`Vanguard/MTG-Vanguard-Series.csv`](Vanguard/MTG-Vanguard-Series.csv) |
| [Magic Online Avatars](https://magic.tradingcarddex.com/sets/magic-online-avatars-card-list) | 85 | [`Vanguard/MTG-Magic-Online-Avatars.csv`](Vanguard/MTG-Magic-Online-Avatars.csv) |

### Funny (22 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Unglued](https://magic.tradingcarddex.com/sets/unglued-card-list) | 88 | [`Funny/MTG-Unglued.csv`](Funny/MTG-Unglued.csv) |
| [Unhinged](https://magic.tradingcarddex.com/sets/unhinged-card-list) | 168 | [`Funny/MTG-Unhinged.csv`](Funny/MTG-Unhinged.csv) |
| [Happy Holidays](https://magic.tradingcarddex.com/sets/happy-holidays-card-list) | 22 | [`Funny/MTG-Happy-Holidays.csv`](Funny/MTG-Happy-Holidays.csv) |
| [2016 Heroes of the Realm](https://magic.tradingcarddex.com/sets/2016-heroes-of-the-realm-card-list) | 3 | [`Funny/MTG-2016-Heroes-of-the-Realm.csv`](Funny/MTG-2016-Heroes-of-the-Realm.csv) |
| [HasCon 2017](https://magic.tradingcarddex.com/sets/hascon-2017-card-list) | 4 | [`Funny/MTG-HasCon-2017.csv`](Funny/MTG-HasCon-2017.csv) |
| [Unstable](https://magic.tradingcarddex.com/sets/unstable-card-list) | 268 | [`Funny/MTG-Unstable.csv`](Funny/MTG-Unstable.csv) |
| [2017 Heroes of the Realm](https://magic.tradingcarddex.com/sets/2017-heroes-of-the-realm-card-list) | 3 | [`Funny/MTG-2017-Heroes-of-the-Realm.csv`](Funny/MTG-2017-Heroes-of-the-Realm.csv) |
| [2018 Heroes of the Realm](https://magic.tradingcarddex.com/sets/2018-heroes-of-the-realm-card-list) | 5 | [`Funny/MTG-2018-Heroes-of-the-Realm.csv`](Funny/MTG-2018-Heroes-of-the-Realm.csv) |
| [Ponies: The Galloping](https://magic.tradingcarddex.com/sets/ponies-the-galloping-card-list) | 3 | [`Funny/MTG-Ponies-The-Galloping.csv`](Funny/MTG-Ponies-The-Galloping.csv) |
| [Mystery Booster Playtest Cards 2019](https://magic.tradingcarddex.com/sets/mystery-booster-playtest-cards-2019-card-list) | 121 | [`Funny/MTG-Mystery-Booster-Playtest-Cards-2019.csv`](Funny/MTG-Mystery-Booster-Playtest-Cards-2019.csv) |
| [Unsanctioned](https://magic.tradingcarddex.com/sets/unsanctioned-card-list) | 96 | [`Funny/MTG-Unsanctioned.csv`](Funny/MTG-Unsanctioned.csv) |
| [2019 Heroes of the Realm](https://magic.tradingcarddex.com/sets/2019-heroes-of-the-realm-card-list) | 7 | [`Funny/MTG-2019-Heroes-of-the-Realm.csv`](Funny/MTG-2019-Heroes-of-the-Realm.csv) |
| [2020 Heroes of the Realm](https://magic.tradingcarddex.com/sets/2020-heroes-of-the-realm-card-list) | 3 | [`Funny/MTG-2020-Heroes-of-the-Realm.csv`](Funny/MTG-2020-Heroes-of-the-Realm.csv) |
| [Mystery Booster Playtest Cards 2021](https://magic.tradingcarddex.com/sets/mystery-booster-playtest-cards-2021-card-list) | 121 | [`Funny/MTG-Mystery-Booster-Playtest-Cards-2021.csv`](Funny/MTG-Mystery-Booster-Playtest-Cards-2021.csv) |
| [2021 Heroes of the Realm](https://magic.tradingcarddex.com/sets/2021-heroes-of-the-realm-card-list) | 4 | [`Funny/MTG-2021-Heroes-of-the-Realm.csv`](Funny/MTG-2021-Heroes-of-the-Realm.csv) |
| [The List (Unfinity Foil Edition)](https://magic.tradingcarddex.com/sets/the-list-unfinity-foil-edition-card-list) | 62 | [`Funny/MTG-The-List-Unfinity-Foil-Edition.csv`](Funny/MTG-The-List-Unfinity-Foil-Edition.csv) |
| [Unfinity](https://magic.tradingcarddex.com/sets/unfinity-card-list) | 639 | [`Funny/MTG-Unfinity.csv`](Funny/MTG-Unfinity.csv) |
| [Unfinity Sticker Sheets](https://magic.tradingcarddex.com/sets/unfinity-sticker-sheets-card-list) | 48 | [`Funny/MTG-Unfinity-Sticker-Sheets.csv`](Funny/MTG-Unfinity-Sticker-Sheets.csv) |
| [Unknown Event](https://magic.tradingcarddex.com/sets/unknown-event-card-list) | 492 | [`Funny/MTG-Unknown-Event.csv`](Funny/MTG-Unknown-Event.csv) |
| [2022 Heroes of the Realm](https://magic.tradingcarddex.com/sets/2022-heroes-of-the-realm-card-list) | 5 | [`Funny/MTG-2022-Heroes-of-the-Realm.csv`](Funny/MTG-2022-Heroes-of-the-Realm.csv) |
| [Black Lotus Unknown Planechase](https://magic.tradingcarddex.com/sets/black-lotus-unknown-planechase-card-list) | 52 | [`Funny/MTG-Black-Lotus-Unknown-Planechase.csv`](Funny/MTG-Black-Lotus-Unknown-Planechase.csv) |
| [2023 Heroes of the Realm](https://magic.tradingcarddex.com/sets/2023-heroes-of-the-realm-card-list) | 1 | [`Funny/MTG-2023-Heroes-of-the-Realm.csv`](Funny/MTG-2023-Heroes-of-the-Realm.csv) |

### Token (194 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Unglued Tokens](https://magic.tradingcarddex.com/sets/unglued-tokens-card-list) | 6 | [`Token/MTG-Unglued-Tokens.csv`](Token/MTG-Unglued-Tokens.csv) |
| [Tenth Edition Tokens](https://magic.tradingcarddex.com/sets/tenth-edition-tokens-card-list) | 6 | [`Token/MTG-Tenth-Edition-Tokens.csv`](Token/MTG-Tenth-Edition-Tokens.csv) |
| [Lorwyn Tokens](https://magic.tradingcarddex.com/sets/lorwyn-tokens-card-list) | 11 | [`Token/MTG-Lorwyn-Tokens.csv`](Token/MTG-Lorwyn-Tokens.csv) |
| [Duel Decks: Elves vs. Goblins Tokens](https://magic.tradingcarddex.com/sets/duel-decks-elves-vs-goblins-tokens-card-list) | 3 | [`Token/MTG-Duel-Decks-Elves-vs-Goblins-Tokens.csv`](Token/MTG-Duel-Decks-Elves-vs-Goblins-Tokens.csv) |
| [Morningtide Tokens](https://magic.tradingcarddex.com/sets/morningtide-tokens-card-list) | 3 | [`Token/MTG-Morningtide-Tokens.csv`](Token/MTG-Morningtide-Tokens.csv) |
| [Shadowmoor Tokens](https://magic.tradingcarddex.com/sets/shadowmoor-tokens-card-list) | 12 | [`Token/MTG-Shadowmoor-Tokens.csv`](Token/MTG-Shadowmoor-Tokens.csv) |
| [Eventide Tokens](https://magic.tradingcarddex.com/sets/eventide-tokens-card-list) | 7 | [`Token/MTG-Eventide-Tokens.csv`](Token/MTG-Eventide-Tokens.csv) |
| [Shards of Alara Tokens](https://magic.tradingcarddex.com/sets/shards-of-alara-tokens-card-list) | 10 | [`Token/MTG-Shards-of-Alara-Tokens.csv`](Token/MTG-Shards-of-Alara-Tokens.csv) |
| [Duel Decks: Jace vs. Chandra Tokens](https://magic.tradingcarddex.com/sets/duel-decks-jace-vs-chandra-tokens-card-list) | 1 | [`Token/MTG-Duel-Decks-Jace-vs-Chandra-Tokens.csv`](Token/MTG-Duel-Decks-Jace-vs-Chandra-Tokens.csv) |
| [Conflux Tokens](https://magic.tradingcarddex.com/sets/conflux-tokens-card-list) | 2 | [`Token/MTG-Conflux-Tokens.csv`](Token/MTG-Conflux-Tokens.csv) |
| [Duel Decks: Divine vs. Demonic Tokens](https://magic.tradingcarddex.com/sets/duel-decks-divine-vs-demonic-tokens-card-list) | 3 | [`Token/MTG-Duel-Decks-Divine-vs-Demonic-Tokens.csv`](Token/MTG-Duel-Decks-Divine-vs-Demonic-Tokens.csv) |
| [Alara Reborn Tokens](https://magic.tradingcarddex.com/sets/alara-reborn-tokens-card-list) | 4 | [`Token/MTG-Alara-Reborn-Tokens.csv`](Token/MTG-Alara-Reborn-Tokens.csv) |
| [Magic 2010 Tokens](https://magic.tradingcarddex.com/sets/magic-2010-tokens-card-list) | 8 | [`Token/MTG-Magic-2010-Tokens.csv`](Token/MTG-Magic-2010-Tokens.csv) |
| [Zendikar Tokens](https://magic.tradingcarddex.com/sets/zendikar-tokens-card-list) | 11 | [`Token/MTG-Zendikar-Tokens.csv`](Token/MTG-Zendikar-Tokens.csv) |
| [Duel Decks: Garruk vs. Liliana Tokens](https://magic.tradingcarddex.com/sets/duel-decks-garruk-vs-liliana-tokens-card-list) | 3 | [`Token/MTG-Duel-Decks-Garruk-vs-Liliana-Tokens.csv`](Token/MTG-Duel-Decks-Garruk-vs-Liliana-Tokens.csv) |
| [Worldwake Tokens](https://magic.tradingcarddex.com/sets/worldwake-tokens-card-list) | 6 | [`Token/MTG-Worldwake-Tokens.csv`](Token/MTG-Worldwake-Tokens.csv) |
| [Duel Decks: Phyrexia vs. the Coalition Tokens](https://magic.tradingcarddex.com/sets/duel-decks-phyrexia-vs-the-coalition-tokens-card-list) | 3 | [`Token/MTG-Duel-Decks-Phyrexia-vs-the-Coalition-Tokens.csv`](Token/MTG-Duel-Decks-Phyrexia-vs-the-Coalition-Tokens.csv) |
| [Rise of the Eldrazi Tokens](https://magic.tradingcarddex.com/sets/rise-of-the-eldrazi-tokens-card-list) | 7 | [`Token/MTG-Rise-of-the-Eldrazi-Tokens.csv`](Token/MTG-Rise-of-the-Eldrazi-Tokens.csv) |
| [Magic 2011 Tokens](https://magic.tradingcarddex.com/sets/magic-2011-tokens-card-list) | 6 | [`Token/MTG-Magic-2011-Tokens.csv`](Token/MTG-Magic-2011-Tokens.csv) |
| [Duel Decks: Elspeth vs. Tezzeret Tokens](https://magic.tradingcarddex.com/sets/duel-decks-elspeth-vs-tezzeret-tokens-card-list) | 1 | [`Token/MTG-Duel-Decks-Elspeth-vs-Tezzeret-Tokens.csv`](Token/MTG-Duel-Decks-Elspeth-vs-Tezzeret-Tokens.csv) |
| [Scars of Mirrodin Tokens](https://magic.tradingcarddex.com/sets/scars-of-mirrodin-tokens-card-list) | 10 | [`Token/MTG-Scars-of-Mirrodin-Tokens.csv`](Token/MTG-Scars-of-Mirrodin-Tokens.csv) |
| [Mirrodin Besieged Tokens](https://magic.tradingcarddex.com/sets/mirrodin-besieged-tokens-card-list) | 6 | [`Token/MTG-Mirrodin-Besieged-Tokens.csv`](Token/MTG-Mirrodin-Besieged-Tokens.csv) |
| [Duel Decks: Knights vs. Dragons Tokens](https://magic.tradingcarddex.com/sets/duel-decks-knights-vs-dragons-tokens-card-list) | 1 | [`Token/MTG-Duel-Decks-Knights-vs-Dragons-Tokens.csv`](Token/MTG-Duel-Decks-Knights-vs-Dragons-Tokens.csv) |
| [New Phyrexia Tokens](https://magic.tradingcarddex.com/sets/new-phyrexia-tokens-card-list) | 5 | [`Token/MTG-New-Phyrexia-Tokens.csv`](Token/MTG-New-Phyrexia-Tokens.csv) |
| [Magic 2012 Tokens](https://magic.tradingcarddex.com/sets/magic-2012-tokens-card-list) | 7 | [`Token/MTG-Magic-2012-Tokens.csv`](Token/MTG-Magic-2012-Tokens.csv) |
| [Duel Decks: Ajani vs. Nicol Bolas Tokens](https://magic.tradingcarddex.com/sets/duel-decks-ajani-vs-nicol-bolas-tokens-card-list) | 2 | [`Token/MTG-Duel-Decks-Ajani-vs-Nicol-Bolas-Tokens.csv`](Token/MTG-Duel-Decks-Ajani-vs-Nicol-Bolas-Tokens.csv) |
| [Innistrad Tokens](https://magic.tradingcarddex.com/sets/innistrad-tokens-card-list) | 13 | [`Token/MTG-Innistrad-Tokens.csv`](Token/MTG-Innistrad-Tokens.csv) |
| [League Tokens 2012](https://magic.tradingcarddex.com/sets/league-tokens-2012-card-list) | 2 | [`Token/MTG-League-Tokens-2012.csv`](Token/MTG-League-Tokens-2012.csv) |
| [Dark Ascension Tokens](https://magic.tradingcarddex.com/sets/dark-ascension-tokens-card-list) | 4 | [`Token/MTG-Dark-Ascension-Tokens.csv`](Token/MTG-Dark-Ascension-Tokens.csv) |
| [Duel Decks: Venser vs. Koth Tokens](https://magic.tradingcarddex.com/sets/duel-decks-venser-vs-koth-tokens-card-list) | 2 | [`Token/MTG-Duel-Decks-Venser-vs-Koth-Tokens.csv`](Token/MTG-Duel-Decks-Venser-vs-Koth-Tokens.csv) |
| [Avacyn Restored Tokens](https://magic.tradingcarddex.com/sets/avacyn-restored-tokens-card-list) | 8 | [`Token/MTG-Avacyn-Restored-Tokens.csv`](Token/MTG-Avacyn-Restored-Tokens.csv) |
| [Magic 2013 Tokens](https://magic.tradingcarddex.com/sets/magic-2013-tokens-card-list) | 11 | [`Token/MTG-Magic-2013-Tokens.csv`](Token/MTG-Magic-2013-Tokens.csv) |
| [Duel Decks: Izzet vs. Golgari Tokens](https://magic.tradingcarddex.com/sets/duel-decks-izzet-vs-golgari-tokens-card-list) | 1 | [`Token/MTG-Duel-Decks-Izzet-vs-Golgari-Tokens.csv`](Token/MTG-Duel-Decks-Izzet-vs-Golgari-Tokens.csv) |
| [Return to Ravnica Tokens](https://magic.tradingcarddex.com/sets/return-to-ravnica-tokens-card-list) | 12 | [`Token/MTG-Return-to-Ravnica-Tokens.csv`](Token/MTG-Return-to-Ravnica-Tokens.csv) |
| [League Tokens 2013](https://magic.tradingcarddex.com/sets/league-tokens-2013-card-list) | 4 | [`Token/MTG-League-Tokens-2013.csv`](Token/MTG-League-Tokens-2013.csv) |
| [Gatecrash Tokens](https://magic.tradingcarddex.com/sets/gatecrash-tokens-card-list) | 8 | [`Token/MTG-Gatecrash-Tokens.csv`](Token/MTG-Gatecrash-Tokens.csv) |
| [Duel Decks: Sorin vs. Tibalt Tokens](https://magic.tradingcarddex.com/sets/duel-decks-sorin-vs-tibalt-tokens-card-list) | 1 | [`Token/MTG-Duel-Decks-Sorin-vs-Tibalt-Tokens.csv`](Token/MTG-Duel-Decks-Sorin-vs-Tibalt-Tokens.csv) |
| [Dragon's Maze Tokens](https://magic.tradingcarddex.com/sets/dragons-maze-tokens-card-list) | 1 | [`Token/MTG-Dragons-Maze-Tokens.csv`](Token/MTG-Dragons-Maze-Tokens.csv) |
| [Modern Masters Tokens](https://magic.tradingcarddex.com/sets/modern-masters-tokens-card-list) | 16 | [`Token/MTG-Modern-Masters-Tokens.csv`](Token/MTG-Modern-Masters-Tokens.csv) |
| [Magic 2014 Tokens](https://magic.tradingcarddex.com/sets/magic-2014-tokens-card-list) | 13 | [`Token/MTG-Magic-2014-Tokens.csv`](Token/MTG-Magic-2014-Tokens.csv) |
| [Duel Decks: Heroes vs. Monsters Tokens](https://magic.tradingcarddex.com/sets/duel-decks-heroes-vs-monsters-tokens-card-list) | 2 | [`Token/MTG-Duel-Decks-Heroes-vs-Monsters-Tokens.csv`](Token/MTG-Duel-Decks-Heroes-vs-Monsters-Tokens.csv) |
| [Theros Tokens](https://magic.tradingcarddex.com/sets/theros-tokens-card-list) | 11 | [`Token/MTG-Theros-Tokens.csv`](Token/MTG-Theros-Tokens.csv) |
| [League Tokens 2014](https://magic.tradingcarddex.com/sets/league-tokens-2014-card-list) | 4 | [`Token/MTG-League-Tokens-2014.csv`](Token/MTG-League-Tokens-2014.csv) |
| [Born of the Gods Tokens](https://magic.tradingcarddex.com/sets/born-of-the-gods-tokens-card-list) | 11 | [`Token/MTG-Born-of-the-Gods-Tokens.csv`](Token/MTG-Born-of-the-Gods-Tokens.csv) |
| [Duel Decks: Jace vs. Vraska Tokens](https://magic.tradingcarddex.com/sets/duel-decks-jace-vs-vraska-tokens-card-list) | 1 | [`Token/MTG-Duel-Decks-Jace-vs-Vraska-Tokens.csv`](Token/MTG-Duel-Decks-Jace-vs-Vraska-Tokens.csv) |
| [Journey into Nyx Tokens](https://magic.tradingcarddex.com/sets/journey-into-nyx-tokens-card-list) | 6 | [`Token/MTG-Journey-into-Nyx-Tokens.csv`](Token/MTG-Journey-into-Nyx-Tokens.csv) |
| [Modern Event Deck 2014 Tokens](https://magic.tradingcarddex.com/sets/modern-event-deck-2014-tokens-card-list) | 4 | [`Token/MTG-Modern-Event-Deck-2014-Tokens.csv`](Token/MTG-Modern-Event-Deck-2014-Tokens.csv) |
| [Conspiracy Tokens](https://magic.tradingcarddex.com/sets/conspiracy-tokens-card-list) | 9 | [`Token/MTG-Conspiracy-Tokens.csv`](Token/MTG-Conspiracy-Tokens.csv) |
| [Magic 2015 Tokens](https://magic.tradingcarddex.com/sets/magic-2015-tokens-card-list) | 14 | [`Token/MTG-Magic-2015-Tokens.csv`](Token/MTG-Magic-2015-Tokens.csv) |
| [Khans of Tarkir Tokens](https://magic.tradingcarddex.com/sets/khans-of-tarkir-tokens-card-list) | 13 | [`Token/MTG-Khans-of-Tarkir-Tokens.csv`](Token/MTG-Khans-of-Tarkir-Tokens.csv) |
| [Commander 2014 Tokens](https://magic.tradingcarddex.com/sets/commander-2014-tokens-card-list) | 36 | [`Token/MTG-Commander-2014-Tokens.csv`](Token/MTG-Commander-2014-Tokens.csv) |
| [Duel Decks Anthology: Divine vs. Demonic Tokens](https://magic.tradingcarddex.com/sets/duel-decks-anthology-divine-vs-demonic-tokens-card-list) | 3 | [`Token/MTG-Duel-Decks-Anthology-Divine-vs-Demonic-Tokens.csv`](Token/MTG-Duel-Decks-Anthology-Divine-vs-Demonic-Tokens.csv) |
| [Duel Decks Anthology: Elves vs. Goblins Tokens](https://magic.tradingcarddex.com/sets/duel-decks-anthology-elves-vs-goblins-tokens-card-list) | 3 | [`Token/MTG-Duel-Decks-Anthology-Elves-vs-Goblins-Tokens.csv`](Token/MTG-Duel-Decks-Anthology-Elves-vs-Goblins-Tokens.csv) |
| [Duel Decks Anthology: Garruk vs. Liliana Tokens](https://magic.tradingcarddex.com/sets/duel-decks-anthology-garruk-vs-liliana-tokens-card-list) | 4 | [`Token/MTG-Duel-Decks-Anthology-Garruk-vs-Liliana-Tokens.csv`](Token/MTG-Duel-Decks-Anthology-Garruk-vs-Liliana-Tokens.csv) |
| [Duel Decks Anthology: Jace vs. Chandra Tokens](https://magic.tradingcarddex.com/sets/duel-decks-anthology-jace-vs-chandra-tokens-card-list) | 1 | [`Token/MTG-Duel-Decks-Anthology-Jace-vs-Chandra-Tokens.csv`](Token/MTG-Duel-Decks-Anthology-Jace-vs-Chandra-Tokens.csv) |
| [League Tokens 2015](https://magic.tradingcarddex.com/sets/league-tokens-2015-card-list) | 1 | [`Token/MTG-League-Tokens-2015.csv`](Token/MTG-League-Tokens-2015.csv) |
| [Fate Reforged Tokens](https://magic.tradingcarddex.com/sets/fate-reforged-tokens-card-list) | 4 | [`Token/MTG-Fate-Reforged-Tokens.csv`](Token/MTG-Fate-Reforged-Tokens.csv) |
| [Dragons of Tarkir Tokens](https://magic.tradingcarddex.com/sets/dragons-of-tarkir-tokens-card-list) | 8 | [`Token/MTG-Dragons-of-Tarkir-Tokens.csv`](Token/MTG-Dragons-of-Tarkir-Tokens.csv) |
| [Modern Masters 2015 Tokens](https://magic.tradingcarddex.com/sets/modern-masters-2015-tokens-card-list) | 16 | [`Token/MTG-Modern-Masters-2015-Tokens.csv`](Token/MTG-Modern-Masters-2015-Tokens.csv) |
| [Magic Origins Tokens](https://magic.tradingcarddex.com/sets/magic-origins-tokens-card-list) | 15 | [`Token/MTG-Magic-Origins-Tokens.csv`](Token/MTG-Magic-Origins-Tokens.csv) |
| [Battle for Zendikar Tokens](https://magic.tradingcarddex.com/sets/battle-for-zendikar-tokens-card-list) | 14 | [`Token/MTG-Battle-for-Zendikar-Tokens.csv`](Token/MTG-Battle-for-Zendikar-Tokens.csv) |
| [Commander 2015 Tokens](https://magic.tradingcarddex.com/sets/commander-2015-tokens-card-list) | 25 | [`Token/MTG-Commander-2015-Tokens.csv`](Token/MTG-Commander-2015-Tokens.csv) |
| [League Tokens 2016](https://magic.tradingcarddex.com/sets/league-tokens-2016-card-list) | 1 | [`Token/MTG-League-Tokens-2016.csv`](Token/MTG-League-Tokens-2016.csv) |
| [Oath of the Gatewatch Tokens](https://magic.tradingcarddex.com/sets/oath-of-the-gatewatch-tokens-card-list) | 11 | [`Token/MTG-Oath-of-the-Gatewatch-Tokens.csv`](Token/MTG-Oath-of-the-Gatewatch-Tokens.csv) |
| [Shadows over Innistrad Tokens](https://magic.tradingcarddex.com/sets/shadows-over-innistrad-tokens-card-list) | 20 | [`Token/MTG-Shadows-over-Innistrad-Tokens.csv`](Token/MTG-Shadows-over-Innistrad-Tokens.csv) |
| [Eternal Masters Tokens](https://magic.tradingcarddex.com/sets/eternal-masters-tokens-card-list) | 16 | [`Token/MTG-Eternal-Masters-Tokens.csv`](Token/MTG-Eternal-Masters-Tokens.csv) |
| [Eldritch Moon Tokens](https://magic.tradingcarddex.com/sets/eldritch-moon-tokens-card-list) | 11 | [`Token/MTG-Eldritch-Moon-Tokens.csv`](Token/MTG-Eldritch-Moon-Tokens.csv) |
| [Conspiracy: Take the Crown Tokens](https://magic.tradingcarddex.com/sets/conspiracy-take-the-crown-tokens-card-list) | 12 | [`Token/MTG-Conspiracy-Take-the-Crown-Tokens.csv`](Token/MTG-Conspiracy-Take-the-Crown-Tokens.csv) |
| [Kaladesh Tokens](https://magic.tradingcarddex.com/sets/kaladesh-tokens-card-list) | 13 | [`Token/MTG-Kaladesh-Tokens.csv`](Token/MTG-Kaladesh-Tokens.csv) |
| [Commander 2016 Tokens](https://magic.tradingcarddex.com/sets/commander-2016-tokens-card-list) | 21 | [`Token/MTG-Commander-2016-Tokens.csv`](Token/MTG-Commander-2016-Tokens.csv) |
| [Planechase Anthology Tokens](https://magic.tradingcarddex.com/sets/planechase-anthology-tokens-card-list) | 19 | [`Token/MTG-Planechase-Anthology-Tokens.csv`](Token/MTG-Planechase-Anthology-Tokens.csv) |
| [League Tokens 2017](https://magic.tradingcarddex.com/sets/league-tokens-2017-card-list) | 1 | [`Token/MTG-League-Tokens-2017.csv`](Token/MTG-League-Tokens-2017.csv) |
| [Aether Revolt Tokens](https://magic.tradingcarddex.com/sets/aether-revolt-tokens-card-list) | 4 | [`Token/MTG-Aether-Revolt-Tokens.csv`](Token/MTG-Aether-Revolt-Tokens.csv) |
| [Modern Masters 2017 Tokens](https://magic.tradingcarddex.com/sets/modern-masters-2017-tokens-card-list) | 21 | [`Token/MTG-Modern-Masters-2017-Tokens.csv`](Token/MTG-Modern-Masters-2017-Tokens.csv) |
| [Duel Decks: Mind vs. Might Tokens](https://magic.tradingcarddex.com/sets/duel-decks-mind-vs-might-tokens-card-list) | 7 | [`Token/MTG-Duel-Decks-Mind-vs-Might-Tokens.csv`](Token/MTG-Duel-Decks-Mind-vs-Might-Tokens.csv) |
| [Amonkhet Tokens](https://magic.tradingcarddex.com/sets/amonkhet-tokens-card-list) | 26 | [`Token/MTG-Amonkhet-Tokens.csv`](Token/MTG-Amonkhet-Tokens.csv) |
| [Commander Anthology Tokens](https://magic.tradingcarddex.com/sets/commander-anthology-tokens-card-list) | 20 | [`Token/MTG-Commander-Anthology-Tokens.csv`](Token/MTG-Commander-Anthology-Tokens.csv) |
| [Hour of Devastation Tokens](https://magic.tradingcarddex.com/sets/hour-of-devastation-tokens-card-list) | 13 | [`Token/MTG-Hour-of-Devastation-Tokens.csv`](Token/MTG-Hour-of-Devastation-Tokens.csv) |
| [Commander 2017 Tokens](https://magic.tradingcarddex.com/sets/commander-2017-tokens-card-list) | 11 | [`Token/MTG-Commander-2017-Tokens.csv`](Token/MTG-Commander-2017-Tokens.csv) |
| [Archenemy: Nicol Bolas Tokens](https://magic.tradingcarddex.com/sets/archenemy-nicol-bolas-tokens-card-list) | 5 | [`Token/MTG-Archenemy-Nicol-Bolas-Tokens.csv`](Token/MTG-Archenemy-Nicol-Bolas-Tokens.csv) |
| [Ixalan Tokens](https://magic.tradingcarddex.com/sets/ixalan-tokens-card-list) | 11 | [`Token/MTG-Ixalan-Tokens.csv`](Token/MTG-Ixalan-Tokens.csv) |
| [Duel Decks: Merfolk vs. Goblins Tokens](https://magic.tradingcarddex.com/sets/duel-decks-merfolk-vs-goblins-tokens-card-list) | 3 | [`Token/MTG-Duel-Decks-Merfolk-vs-Goblins-Tokens.csv`](Token/MTG-Duel-Decks-Merfolk-vs-Goblins-Tokens.csv) |
| [Iconic Masters Tokens](https://magic.tradingcarddex.com/sets/iconic-masters-tokens-card-list) | 7 | [`Token/MTG-Iconic-Masters-Tokens.csv`](Token/MTG-Iconic-Masters-Tokens.csv) |
| [Unstable Tokens](https://magic.tradingcarddex.com/sets/unstable-tokens-card-list) | 20 | [`Token/MTG-Unstable-Tokens.csv`](Token/MTG-Unstable-Tokens.csv) |
| [Rivals of Ixalan Tokens](https://magic.tradingcarddex.com/sets/rivals-of-ixalan-tokens-card-list) | 7 | [`Token/MTG-Rivals-of-Ixalan-Tokens.csv`](Token/MTG-Rivals-of-Ixalan-Tokens.csv) |
| [Masters 25 Tokens](https://magic.tradingcarddex.com/sets/masters-25-tokens-card-list) | 16 | [`Token/MTG-Masters-25-Tokens.csv`](Token/MTG-Masters-25-Tokens.csv) |
| [Duel Decks: Elves vs. Inventors Tokens](https://magic.tradingcarddex.com/sets/duel-decks-elves-vs-inventors-tokens-card-list) | 4 | [`Token/MTG-Duel-Decks-Elves-vs-Inventors-Tokens.csv`](Token/MTG-Duel-Decks-Elves-vs-Inventors-Tokens.csv) |
| [Dominaria Tokens](https://magic.tradingcarddex.com/sets/dominaria-tokens-card-list) | 16 | [`Token/MTG-Dominaria-Tokens.csv`](Token/MTG-Dominaria-Tokens.csv) |
| [Battlebond Tokens](https://magic.tradingcarddex.com/sets/battlebond-tokens-card-list) | 8 | [`Token/MTG-Battlebond-Tokens.csv`](Token/MTG-Battlebond-Tokens.csv) |
| [Commander Anthology Volume II Tokens](https://magic.tradingcarddex.com/sets/commander-anthology-volume-ii-tokens-card-list) | 19 | [`Token/MTG-Commander-Anthology-Volume-II-Tokens.csv`](Token/MTG-Commander-Anthology-Volume-II-Tokens.csv) |
| [Core Set 2019 Tokens](https://magic.tradingcarddex.com/sets/core-set-2019-tokens-card-list) | 18 | [`Token/MTG-Core-Set-2019-Tokens.csv`](Token/MTG-Core-Set-2019-Tokens.csv) |
| [Commander 2018 Tokens](https://magic.tradingcarddex.com/sets/commander-2018-tokens-card-list) | 26 | [`Token/MTG-Commander-2018-Tokens.csv`](Token/MTG-Commander-2018-Tokens.csv) |
| [Guilds of Ravnica Tokens](https://magic.tradingcarddex.com/sets/guilds-of-ravnica-tokens-card-list) | 8 | [`Token/MTG-Guilds-of-Ravnica-Tokens.csv`](Token/MTG-Guilds-of-Ravnica-Tokens.csv) |
| [Mythic Edition Tokens](https://magic.tradingcarddex.com/sets/mythic-edition-tokens-card-list) | 16 | [`Token/MTG-Mythic-Edition-Tokens.csv`](Token/MTG-Mythic-Edition-Tokens.csv) |
| [GRN Guild Kit Tokens](https://magic.tradingcarddex.com/sets/grn-guild-kit-tokens-card-list) | 10 | [`Token/MTG-GRN-Guild-Kit-Tokens.csv`](Token/MTG-GRN-Guild-Kit-Tokens.csv) |
| [Ultimate Masters Tokens](https://magic.tradingcarddex.com/sets/ultimate-masters-tokens-card-list) | 16 | [`Token/MTG-Ultimate-Masters-Tokens.csv`](Token/MTG-Ultimate-Masters-Tokens.csv) |
| [Ravnica Allegiance Tokens](https://magic.tradingcarddex.com/sets/ravnica-allegiance-tokens-card-list) | 13 | [`Token/MTG-Ravnica-Allegiance-Tokens.csv`](Token/MTG-Ravnica-Allegiance-Tokens.csv) |
| [RNA Guild Kit Tokens](https://magic.tradingcarddex.com/sets/rna-guild-kit-tokens-card-list) | 9 | [`Token/MTG-RNA-Guild-Kit-Tokens.csv`](Token/MTG-RNA-Guild-Kit-Tokens.csv) |
| [War of the Spark Tokens](https://magic.tradingcarddex.com/sets/war-of-the-spark-tokens-card-list) | 19 | [`Token/MTG-War-of-the-Spark-Tokens.csv`](Token/MTG-War-of-the-Spark-Tokens.csv) |
| [Modern Horizons Tokens](https://magic.tradingcarddex.com/sets/modern-horizons-tokens-card-list) | 21 | [`Token/MTG-Modern-Horizons-Tokens.csv`](Token/MTG-Modern-Horizons-Tokens.csv) |
| [Core Set 2020 Tokens](https://magic.tradingcarddex.com/sets/core-set-2020-tokens-card-list) | 12 | [`Token/MTG-Core-Set-2020-Tokens.csv`](Token/MTG-Core-Set-2020-Tokens.csv) |
| [Commander 2019 Tokens](https://magic.tradingcarddex.com/sets/commander-2019-tokens-card-list) | 29 | [`Token/MTG-Commander-2019-Tokens.csv`](Token/MTG-Commander-2019-Tokens.csv) |
| [Throne of Eldraine Tokens](https://magic.tradingcarddex.com/sets/throne-of-eldraine-tokens-card-list) | 20 | [`Token/MTG-Throne-of-Eldraine-Tokens.csv`](Token/MTG-Throne-of-Eldraine-Tokens.csv) |
| [Game Night 2019 Tokens](https://magic.tradingcarddex.com/sets/game-night-2019-tokens-card-list) | 3 | [`Token/MTG-Game-Night-2019-Tokens.csv`](Token/MTG-Game-Night-2019-Tokens.csv) |
| [Theros Beyond Death Tokens](https://magic.tradingcarddex.com/sets/theros-beyond-death-tokens-card-list) | 14 | [`Token/MTG-Theros-Beyond-Death-Tokens.csv`](Token/MTG-Theros-Beyond-Death-Tokens.csv) |
| [Unsanctioned Tokens](https://magic.tradingcarddex.com/sets/unsanctioned-tokens-card-list) | 6 | [`Token/MTG-Unsanctioned-Tokens.csv`](Token/MTG-Unsanctioned-Tokens.csv) |
| [Commander 2020 Tokens](https://magic.tradingcarddex.com/sets/commander-2020-tokens-card-list) | 20 | [`Token/MTG-Commander-2020-Tokens.csv`](Token/MTG-Commander-2020-Tokens.csv) |
| [Ikoria: Lair of Behemoths Tokens](https://magic.tradingcarddex.com/sets/ikoria-lair-of-behemoths-tokens-card-list) | 14 | [`Token/MTG-Ikoria-Lair-of-Behemoths-Tokens.csv`](Token/MTG-Ikoria-Lair-of-Behemoths-Tokens.csv) |
| [Core Set 2021 Tokens](https://magic.tradingcarddex.com/sets/core-set-2021-tokens-card-list) | 20 | [`Token/MTG-Core-Set-2021-Tokens.csv`](Token/MTG-Core-Set-2021-Tokens.csv) |
| [Double Masters Tokens](https://magic.tradingcarddex.com/sets/double-masters-tokens-card-list) | 31 | [`Token/MTG-Double-Masters-Tokens.csv`](Token/MTG-Double-Masters-Tokens.csv) |
| [Zendikar Rising Commander Tokens](https://magic.tradingcarddex.com/sets/zendikar-rising-commander-tokens-card-list) | 11 | [`Token/MTG-Zendikar-Rising-Commander-Tokens.csv`](Token/MTG-Zendikar-Rising-Commander-Tokens.csv) |
| [Zendikar Rising Substitute Cards](https://magic.tradingcarddex.com/sets/zendikar-rising-substitute-cards-card-list) | 9 | [`Token/MTG-Zendikar-Rising-Substitute-Cards.csv`](Token/MTG-Zendikar-Rising-Substitute-Cards.csv) |
| [Zendikar Rising Tokens](https://magic.tradingcarddex.com/sets/zendikar-rising-tokens-card-list) | 12 | [`Token/MTG-Zendikar-Rising-Tokens.csv`](Token/MTG-Zendikar-Rising-Tokens.csv) |
| [Commander Legends Tokens](https://magic.tradingcarddex.com/sets/commander-legends-tokens-card-list) | 23 | [`Token/MTG-Commander-Legends-Tokens.csv`](Token/MTG-Commander-Legends-Tokens.csv) |
| [Kaldheim Commander Tokens](https://magic.tradingcarddex.com/sets/kaldheim-commander-tokens-card-list) | 8 | [`Token/MTG-Kaldheim-Commander-Tokens.csv`](Token/MTG-Kaldheim-Commander-Tokens.csv) |
| [Kaldheim Substitute Cards](https://magic.tradingcarddex.com/sets/kaldheim-substitute-cards-card-list) | 9 | [`Token/MTG-Kaldheim-Substitute-Cards.csv`](Token/MTG-Kaldheim-Substitute-Cards.csv) |
| [Kaldheim Tokens](https://magic.tradingcarddex.com/sets/kaldheim-tokens-card-list) | 23 | [`Token/MTG-Kaldheim-Tokens.csv`](Token/MTG-Kaldheim-Tokens.csv) |
| [Time Spiral Remastered Tokens](https://magic.tradingcarddex.com/sets/time-spiral-remastered-tokens-card-list) | 15 | [`Token/MTG-Time-Spiral-Remastered-Tokens.csv`](Token/MTG-Time-Spiral-Remastered-Tokens.csv) |
| [Commander 2021 Tokens](https://magic.tradingcarddex.com/sets/commander-2021-tokens-card-list) | 30 | [`Token/MTG-Commander-2021-Tokens.csv`](Token/MTG-Commander-2021-Tokens.csv) |
| [Strixhaven: School of Mages Substitute Cards](https://magic.tradingcarddex.com/sets/strixhaven-school-of-mages-substitute-cards-card-list) | 9 | [`Token/MTG-Strixhaven-School-of-Mages-Substitute-Cards.csv`](Token/MTG-Strixhaven-School-of-Mages-Substitute-Cards.csv) |
| [Strixhaven: School of Mages Tokens](https://magic.tradingcarddex.com/sets/strixhaven-school-of-mages-tokens-card-list) | 9 | [`Token/MTG-Strixhaven-School-of-Mages-Tokens.csv`](Token/MTG-Strixhaven-School-of-Mages-Tokens.csv) |
| [Modern Horizons 2 Tokens](https://magic.tradingcarddex.com/sets/modern-horizons-2-tokens-card-list) | 21 | [`Token/MTG-Modern-Horizons-2-Tokens.csv`](Token/MTG-Modern-Horizons-2-Tokens.csv) |
| [Adventures in the Forgotten Realms Tokens](https://magic.tradingcarddex.com/sets/adventures-in-the-forgotten-realms-tokens-card-list) | 22 | [`Token/MTG-Adventures-in-the-Forgotten-Realms-Tokens.csv`](Token/MTG-Adventures-in-the-Forgotten-Realms-Tokens.csv) |
| [Forgotten Realms Commander Tokens](https://magic.tradingcarddex.com/sets/forgotten-realms-commander-tokens-card-list) | 13 | [`Token/MTG-Forgotten-Realms-Commander-Tokens.csv`](Token/MTG-Forgotten-Realms-Commander-Tokens.csv) |
| [Innistrad: Midnight Hunt Substitute Cards](https://magic.tradingcarddex.com/sets/innistrad-midnight-hunt-substitute-cards-card-list) | 9 | [`Token/MTG-Innistrad-Midnight-Hunt-Substitute-Cards.csv`](Token/MTG-Innistrad-Midnight-Hunt-Substitute-Cards.csv) |
| [Innistrad: Midnight Hunt Tokens](https://magic.tradingcarddex.com/sets/innistrad-midnight-hunt-tokens-card-list) | 19 | [`Token/MTG-Innistrad-Midnight-Hunt-Tokens.csv`](Token/MTG-Innistrad-Midnight-Hunt-Tokens.csv) |
| [Midnight Hunt Commander Tokens](https://magic.tradingcarddex.com/sets/midnight-hunt-commander-tokens-card-list) | 11 | [`Token/MTG-Midnight-Hunt-Commander-Tokens.csv`](Token/MTG-Midnight-Hunt-Commander-Tokens.csv) |
| [Crimson Vow Commander Tokens](https://magic.tradingcarddex.com/sets/crimson-vow-commander-tokens-card-list) | 6 | [`Token/MTG-Crimson-Vow-Commander-Tokens.csv`](Token/MTG-Crimson-Vow-Commander-Tokens.csv) |
| [Innistrad: Crimson Vow Substitute Cards](https://magic.tradingcarddex.com/sets/innistrad-crimson-vow-substitute-cards-card-list) | 9 | [`Token/MTG-Innistrad-Crimson-Vow-Substitute-Cards.csv`](Token/MTG-Innistrad-Crimson-Vow-Substitute-Cards.csv) |
| [Innistrad: Crimson Vow Tokens](https://magic.tradingcarddex.com/sets/innistrad-crimson-vow-tokens-card-list) | 21 | [`Token/MTG-Innistrad-Crimson-Vow-Tokens.csv`](Token/MTG-Innistrad-Crimson-Vow-Tokens.csv) |
| [Kamigawa: Neon Dynasty Substitute Cards](https://magic.tradingcarddex.com/sets/kamigawa-neon-dynasty-substitute-cards-card-list) | 9 | [`Token/MTG-Kamigawa-Neon-Dynasty-Substitute-Cards.csv`](Token/MTG-Kamigawa-Neon-Dynasty-Substitute-Cards.csv) |
| [Kamigawa: Neon Dynasty Tokens](https://magic.tradingcarddex.com/sets/kamigawa-neon-dynasty-tokens-card-list) | 19 | [`Token/MTG-Kamigawa-Neon-Dynasty-Tokens.csv`](Token/MTG-Kamigawa-Neon-Dynasty-Tokens.csv) |
| [Neon Dynasty Commander Tokens](https://magic.tradingcarddex.com/sets/neon-dynasty-commander-tokens-card-list) | 12 | [`Token/MTG-Neon-Dynasty-Commander-Tokens.csv`](Token/MTG-Neon-Dynasty-Commander-Tokens.csv) |
| [New Capenna Commander Tokens](https://magic.tradingcarddex.com/sets/new-capenna-commander-tokens-card-list) | 36 | [`Token/MTG-New-Capenna-Commander-Tokens.csv`](Token/MTG-New-Capenna-Commander-Tokens.csv) |
| [Streets of New Capenna Tokens](https://magic.tradingcarddex.com/sets/streets-of-new-capenna-tokens-card-list) | 17 | [`Token/MTG-Streets-of-New-Capenna-Tokens.csv`](Token/MTG-Streets-of-New-Capenna-Tokens.csv) |
| [Battle for Baldur's Gate Tokens](https://magic.tradingcarddex.com/sets/battle-for-baldurs-gate-tokens-card-list) | 51 | [`Token/MTG-Battle-for-Baldurs-Gate-Tokens.csv`](Token/MTG-Battle-for-Baldurs-Gate-Tokens.csv) |
| [Double Masters 2022 Tokens](https://magic.tradingcarddex.com/sets/double-masters-2022-tokens-card-list) | 24 | [`Token/MTG-Double-Masters-2022-Tokens.csv`](Token/MTG-Double-Masters-2022-Tokens.csv) |
| [Dominaria United Commander Tokens](https://magic.tradingcarddex.com/sets/dominaria-united-commander-tokens-card-list) | 12 | [`Token/MTG-Dominaria-United-Commander-Tokens.csv`](Token/MTG-Dominaria-United-Commander-Tokens.csv) |
| [Dominaria United Southeast Asia Tokens](https://magic.tradingcarddex.com/sets/dominaria-united-southeast-asia-tokens-card-list) | 3 | [`Token/MTG-Dominaria-United-Southeast-Asia-Tokens.csv`](Token/MTG-Dominaria-United-Southeast-Asia-Tokens.csv) |
| [Dominaria United Tokens](https://magic.tradingcarddex.com/sets/dominaria-united-tokens-card-list) | 26 | [`Token/MTG-Dominaria-United-Tokens.csv`](Token/MTG-Dominaria-United-Tokens.csv) |
| [Unfinity Tokens](https://magic.tradingcarddex.com/sets/unfinity-tokens-card-list) | 14 | [`Token/MTG-Unfinity-Tokens.csv`](Token/MTG-Unfinity-Tokens.csv) |
| [Warhammer 40,000 Tokens](https://magic.tradingcarddex.com/sets/warhammer-40000-tokens-card-list) | 31 | [`Token/MTG-Warhammer-40-000-Tokens.csv`](Token/MTG-Warhammer-40-000-Tokens.csv) |
| [Game Night: Free-for-All Tokens](https://magic.tradingcarddex.com/sets/game-night-freeforall-tokens-card-list) | 10 | [`Token/MTG-Game-Night-Free-for-All-Tokens.csv`](Token/MTG-Game-Night-Free-for-All-Tokens.csv) |
| [The Brothers' War Commander Tokens](https://magic.tradingcarddex.com/sets/the-brothers-war-commander-tokens-card-list) | 14 | [`Token/MTG-The-Brothers-War-Commander-Tokens.csv`](Token/MTG-The-Brothers-War-Commander-Tokens.csv) |
| [The Brothers' War Southeast Asia Tokens](https://magic.tradingcarddex.com/sets/the-brothers-war-southeast-asia-tokens-card-list) | 3 | [`Token/MTG-The-Brothers-War-Southeast-Asia-Tokens.csv`](Token/MTG-The-Brothers-War-Southeast-Asia-Tokens.csv) |
| [The Brothers' War Substitute Cards](https://magic.tradingcarddex.com/sets/the-brothers-war-substitute-cards-card-list) | 1 | [`Token/MTG-The-Brothers-War-Substitute-Cards.csv`](Token/MTG-The-Brothers-War-Substitute-Cards.csv) |
| [The Brothers' War Tokens](https://magic.tradingcarddex.com/sets/the-brothers-war-tokens-card-list) | 12 | [`Token/MTG-The-Brothers-War-Tokens.csv`](Token/MTG-The-Brothers-War-Tokens.csv) |
| [Transformers Tokens](https://magic.tradingcarddex.com/sets/transformers-tokens-card-list) | 2 | [`Token/MTG-Transformers-Tokens.csv`](Token/MTG-Transformers-Tokens.csv) |
| [30th Anniversary Tokens](https://magic.tradingcarddex.com/sets/30th-anniversary-tokens-card-list) | 16 | [`Token/MTG-30th-Anniversary-Tokens.csv`](Token/MTG-30th-Anniversary-Tokens.csv) |
| [Starter Commander Deck Tokens](https://magic.tradingcarddex.com/sets/starter-commander-deck-tokens-card-list) | 27 | [`Token/MTG-Starter-Commander-Deck-Tokens.csv`](Token/MTG-Starter-Commander-Deck-Tokens.csv) |
| [Dominaria Remastered Tokens](https://magic.tradingcarddex.com/sets/dominaria-remastered-tokens-card-list) | 14 | [`Token/MTG-Dominaria-Remastered-Tokens.csv`](Token/MTG-Dominaria-Remastered-Tokens.csv) |
| [Phyrexia: All Will Be One Commander Tokens](https://magic.tradingcarddex.com/sets/phyrexia-all-will-be-one-commander-tokens-card-list) | 23 | [`Token/MTG-Phyrexia-All-Will-Be-One-Commander-Tokens.csv`](Token/MTG-Phyrexia-All-Will-Be-One-Commander-Tokens.csv) |
| [Phyrexia: All Will Be One Tokens](https://magic.tradingcarddex.com/sets/phyrexia-all-will-be-one-tokens-card-list) | 14 | [`Token/MTG-Phyrexia-All-Will-Be-One-Tokens.csv`](Token/MTG-Phyrexia-All-Will-Be-One-Tokens.csv) |
| [March of the Machine Commander Tokens](https://magic.tradingcarddex.com/sets/march-of-the-machine-commander-tokens-card-list) | 46 | [`Token/MTG-March-of-the-Machine-Commander-Tokens.csv`](Token/MTG-March-of-the-Machine-Commander-Tokens.csv) |
| [March of the Machine Substitute Cards](https://magic.tradingcarddex.com/sets/march-of-the-machine-substitute-cards-card-list) | 1 | [`Token/MTG-March-of-the-Machine-Substitute-Cards.csv`](Token/MTG-March-of-the-Machine-Substitute-Cards.csv) |
| [March of the Machine Tokens](https://magic.tradingcarddex.com/sets/march-of-the-machine-tokens-card-list) | 23 | [`Token/MTG-March-of-the-Machine-Tokens.csv`](Token/MTG-March-of-the-Machine-Tokens.csv) |
| [Multiverse Legends Tokens](https://magic.tradingcarddex.com/sets/multiverse-legends-tokens-card-list) | 2 | [`Token/MTG-Multiverse-Legends-Tokens.csv`](Token/MTG-Multiverse-Legends-Tokens.csv) |
| [Tales of Middle-earth Commander Tokens](https://magic.tradingcarddex.com/sets/tales-of-middleearth-commander-tokens-card-list) | 15 | [`Token/MTG-Tales-of-Middle-earth-Commander-Tokens.csv`](Token/MTG-Tales-of-Middle-earth-Commander-Tokens.csv) |
| [Tales of Middle-earth Tokens](https://magic.tradingcarddex.com/sets/tales-of-middleearth-tokens-card-list) | 25 | [`Token/MTG-Tales-of-Middle-earth-Tokens.csv`](Token/MTG-Tales-of-Middle-earth-Tokens.csv) |
| [Commander Masters Tokens](https://magic.tradingcarddex.com/sets/commander-masters-tokens-card-list) | 81 | [`Token/MTG-Commander-Masters-Tokens.csv`](Token/MTG-Commander-Masters-Tokens.csv) |
| [Wilds of Eldraine Commander Tokens](https://magic.tradingcarddex.com/sets/wilds-of-eldraine-commander-tokens-card-list) | 10 | [`Token/MTG-Wilds-of-Eldraine-Commander-Tokens.csv`](Token/MTG-Wilds-of-Eldraine-Commander-Tokens.csv) |
| [Wilds of Eldraine Tokens](https://magic.tradingcarddex.com/sets/wilds-of-eldraine-tokens-card-list) | 18 | [`Token/MTG-Wilds-of-Eldraine-Tokens.csv`](Token/MTG-Wilds-of-Eldraine-Tokens.csv) |
| [Doctor Who Tokens](https://magic.tradingcarddex.com/sets/doctor-who-tokens-card-list) | 64 | [`Token/MTG-Doctor-Who-Tokens.csv`](Token/MTG-Doctor-Who-Tokens.csv) |
| [Jurassic World Collection Tokens](https://magic.tradingcarddex.com/sets/jurassic-world-collection-tokens-card-list) | 2 | [`Token/MTG-Jurassic-World-Collection-Tokens.csv`](Token/MTG-Jurassic-World-Collection-Tokens.csv) |
| [The Lost Caverns of Ixalan Commander Tokens](https://magic.tradingcarddex.com/sets/the-lost-caverns-of-ixalan-commander-tokens-card-list) | 18 | [`Token/MTG-The-Lost-Caverns-of-Ixalan-Commander-Tokens.csv`](Token/MTG-The-Lost-Caverns-of-Ixalan-Commander-Tokens.csv) |
| [The Lost Caverns of Ixalan Substitute Cards](https://magic.tradingcarddex.com/sets/the-lost-caverns-of-ixalan-substitute-cards-card-list) | 1 | [`Token/MTG-The-Lost-Caverns-of-Ixalan-Substitute-Cards.csv`](Token/MTG-The-Lost-Caverns-of-Ixalan-Substitute-Cards.csv) |
| [The Lost Caverns of Ixalan Tokens](https://magic.tradingcarddex.com/sets/the-lost-caverns-of-ixalan-tokens-card-list) | 19 | [`Token/MTG-The-Lost-Caverns-of-Ixalan-Tokens.csv`](Token/MTG-The-Lost-Caverns-of-Ixalan-Tokens.csv) |
| [Ravnica Remastered Tokens](https://magic.tradingcarddex.com/sets/ravnica-remastered-tokens-card-list) | 20 | [`Token/MTG-Ravnica-Remastered-Tokens.csv`](Token/MTG-Ravnica-Remastered-Tokens.csv) |
| [Murders at Karlov Manor Commander Tokens](https://magic.tradingcarddex.com/sets/murders-at-karlov-manor-commander-tokens-card-list) | 31 | [`Token/MTG-Murders-at-Karlov-Manor-Commander-Tokens.csv`](Token/MTG-Murders-at-Karlov-Manor-Commander-Tokens.csv) |
| [Murders at Karlov Manor Tokens](https://magic.tradingcarddex.com/sets/murders-at-karlov-manor-tokens-card-list) | 21 | [`Token/MTG-Murders-at-Karlov-Manor-Tokens.csv`](Token/MTG-Murders-at-Karlov-Manor-Tokens.csv) |
| [Fallout Tokens](https://magic.tradingcarddex.com/sets/fallout-tokens-card-list) | 22 | [`Token/MTG-Fallout-Tokens.csv`](Token/MTG-Fallout-Tokens.csv) |
| [Breaking News Tokens](https://magic.tradingcarddex.com/sets/breaking-news-tokens-card-list) | 5 | [`Token/MTG-Breaking-News-Tokens.csv`](Token/MTG-Breaking-News-Tokens.csv) |
| [Outlaws of Thunder Junction Commander Tokens](https://magic.tradingcarddex.com/sets/outlaws-of-thunder-junction-commander-tokens-card-list) | 41 | [`Token/MTG-Outlaws-of-Thunder-Junction-Commander-Tokens.csv`](Token/MTG-Outlaws-of-Thunder-Junction-Commander-Tokens.csv) |
| [Outlaws of Thunder Junction Tokens](https://magic.tradingcarddex.com/sets/outlaws-of-thunder-junction-tokens-card-list) | 19 | [`Token/MTG-Outlaws-of-Thunder-Junction-Tokens.csv`](Token/MTG-Outlaws-of-Thunder-Junction-Tokens.csv) |
| [The Big Score Tokens](https://magic.tradingcarddex.com/sets/the-big-score-tokens-card-list) | 7 | [`Token/MTG-The-Big-Score-Tokens.csv`](Token/MTG-The-Big-Score-Tokens.csv) |
| [Modern Horizons 3 Commander Tokens](https://magic.tradingcarddex.com/sets/modern-horizons-3-commander-tokens-card-list) | 28 | [`Token/MTG-Modern-Horizons-3-Commander-Tokens.csv`](Token/MTG-Modern-Horizons-3-Commander-Tokens.csv) |
| [Modern Horizons 3 Substitute Cards](https://magic.tradingcarddex.com/sets/modern-horizons-3-substitute-cards-card-list) | 1 | [`Token/MTG-Modern-Horizons-3-Substitute-Cards.csv`](Token/MTG-Modern-Horizons-3-Substitute-Cards.csv) |
| [Modern Horizons 3 Tokens](https://magic.tradingcarddex.com/sets/modern-horizons-3-tokens-card-list) | 43 | [`Token/MTG-Modern-Horizons-3-Tokens.csv`](Token/MTG-Modern-Horizons-3-Tokens.csv) |
| [Assassin's Creed Tokens](https://magic.tradingcarddex.com/sets/assassins-creed-tokens-card-list) | 8 | [`Token/MTG-Assassins-Creed-Tokens.csv`](Token/MTG-Assassins-Creed-Tokens.csv) |
| [Bloomburrow Commander Tokens](https://magic.tradingcarddex.com/sets/bloomburrow-commander-tokens-card-list) | 41 | [`Token/MTG-Bloomburrow-Commander-Tokens.csv`](Token/MTG-Bloomburrow-Commander-Tokens.csv) |
| [Bloomburrow Tokens](https://magic.tradingcarddex.com/sets/bloomburrow-tokens-card-list) | 30 | [`Token/MTG-Bloomburrow-Tokens.csv`](Token/MTG-Bloomburrow-Tokens.csv) |
| [Duskmourn Commander Tokens](https://magic.tradingcarddex.com/sets/duskmourn-commander-tokens-card-list) | 23 | [`Token/MTG-Duskmourn-Commander-Tokens.csv`](Token/MTG-Duskmourn-Commander-Tokens.csv) |
| [Duskmourn: House of Horror Tokens](https://magic.tradingcarddex.com/sets/duskmourn-house-of-horror-tokens-card-list) | 19 | [`Token/MTG-Duskmourn-House-of-Horror-Tokens.csv`](Token/MTG-Duskmourn-House-of-Horror-Tokens.csv) |
| [Foundations Tokens](https://magic.tradingcarddex.com/sets/foundations-tokens-card-list) | 33 | [`Token/MTG-Foundations-Tokens.csv`](Token/MTG-Foundations-Tokens.csv) |
| [Innistrad Remastered Tokens](https://magic.tradingcarddex.com/sets/innistrad-remastered-tokens-card-list) | 27 | [`Token/MTG-Innistrad-Remastered-Tokens.csv`](Token/MTG-Innistrad-Remastered-Tokens.csv) |
| [Aetherdrift Commander Tokens](https://magic.tradingcarddex.com/sets/aetherdrift-commander-tokens-card-list) | 17 | [`Token/MTG-Aetherdrift-Commander-Tokens.csv`](Token/MTG-Aetherdrift-Commander-Tokens.csv) |
| [Aetherdrift Tokens](https://magic.tradingcarddex.com/sets/aetherdrift-tokens-card-list) | 14 | [`Token/MTG-Aetherdrift-Tokens.csv`](Token/MTG-Aetherdrift-Tokens.csv) |
| [Tarkir: Dragonstorm Commander Tokens](https://magic.tradingcarddex.com/sets/tarkir-dragonstorm-commander-tokens-card-list) | 34 | [`Token/MTG-Tarkir-Dragonstorm-Commander-Tokens.csv`](Token/MTG-Tarkir-Dragonstorm-Commander-Tokens.csv) |
| [Tarkir: Dragonstorm Tokens](https://magic.tradingcarddex.com/sets/tarkir-dragonstorm-tokens-card-list) | 16 | [`Token/MTG-Tarkir-Dragonstorm-Tokens.csv`](Token/MTG-Tarkir-Dragonstorm-Tokens.csv) |
| [Final Fantasy Commander Tokens](https://magic.tradingcarddex.com/sets/final-fantasy-commander-tokens-card-list) | 11 | [`Token/MTG-Final-Fantasy-Commander-Tokens.csv`](Token/MTG-Final-Fantasy-Commander-Tokens.csv) |
| [Final Fantasy Tokens](https://magic.tradingcarddex.com/sets/final-fantasy-tokens-card-list) | 37 | [`Token/MTG-Final-Fantasy-Tokens.csv`](Token/MTG-Final-Fantasy-Tokens.csv) |
| [Edge of Eternities Commander Tokens](https://magic.tradingcarddex.com/sets/edge-of-eternities-commander-tokens-card-list) | 16 | [`Token/MTG-Edge-of-Eternities-Commander-Tokens.csv`](Token/MTG-Edge-of-Eternities-Commander-Tokens.csv) |
| [Edge of Eternities Tokens](https://magic.tradingcarddex.com/sets/edge-of-eternities-tokens-card-list) | 12 | [`Token/MTG-Edge-of-Eternities-Tokens.csv`](Token/MTG-Edge-of-Eternities-Tokens.csv) |
| [Marvel's Spider-Man Tokens](https://magic.tradingcarddex.com/sets/marvels-spiderman-tokens-card-list) | 7 | [`Token/MTG-Marvels-Spider-Man-Tokens.csv`](Token/MTG-Marvels-Spider-Man-Tokens.csv) |

### Duel Deck (27 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Duel Decks: Elves vs. Goblins](https://magic.tradingcarddex.com/sets/duel-decks-elves-vs-goblins-card-list) | 62 | [`Duel Deck/MTG-Duel-Decks-Elves-vs-Goblins.csv`](Duel%20Deck/MTG-Duel-Decks-Elves-vs-Goblins.csv) |
| [Duel Decks: Jace vs. Chandra](https://magic.tradingcarddex.com/sets/duel-decks-jace-vs-chandra-card-list) | 62 | [`Duel Deck/MTG-Duel-Decks-Jace-vs-Chandra.csv`](Duel%20Deck/MTG-Duel-Decks-Jace-vs-Chandra.csv) |
| [Duel Decks: Divine vs. Demonic](https://magic.tradingcarddex.com/sets/duel-decks-divine-vs-demonic-card-list) | 62 | [`Duel Deck/MTG-Duel-Decks-Divine-vs-Demonic.csv`](Duel%20Deck/MTG-Duel-Decks-Divine-vs-Demonic.csv) |
| [Duel Decks: Garruk vs. Liliana](https://magic.tradingcarddex.com/sets/duel-decks-garruk-vs-liliana-card-list) | 63 | [`Duel Deck/MTG-Duel-Decks-Garruk-vs-Liliana.csv`](Duel%20Deck/MTG-Duel-Decks-Garruk-vs-Liliana.csv) |
| [Duel Decks: Phyrexia vs. the Coalition](https://magic.tradingcarddex.com/sets/duel-decks-phyrexia-vs-the-coalition-card-list) | 71 | [`Duel Deck/MTG-Duel-Decks-Phyrexia-vs-the-Coalition.csv`](Duel%20Deck/MTG-Duel-Decks-Phyrexia-vs-the-Coalition.csv) |
| [Duel Decks: Elspeth vs. Tezzeret](https://magic.tradingcarddex.com/sets/duel-decks-elspeth-vs-tezzeret-card-list) | 79 | [`Duel Deck/MTG-Duel-Decks-Elspeth-vs-Tezzeret.csv`](Duel%20Deck/MTG-Duel-Decks-Elspeth-vs-Tezzeret.csv) |
| [Duel Decks: Knights vs. Dragons](https://magic.tradingcarddex.com/sets/duel-decks-knights-vs-dragons-card-list) | 81 | [`Duel Deck/MTG-Duel-Decks-Knights-vs-Dragons.csv`](Duel%20Deck/MTG-Duel-Decks-Knights-vs-Dragons.csv) |
| [Duel Decks: Mirrodin Pure vs. New Phyrexia](https://magic.tradingcarddex.com/sets/duel-decks-mirrodin-pure-vs-new-phyrexia-card-list) | 88 | [`Duel Deck/MTG-Duel-Decks-Mirrodin-Pure-vs-New-Phyrexia.csv`](Duel%20Deck/MTG-Duel-Decks-Mirrodin-Pure-vs-New-Phyrexia.csv) |
| [Duel Decks: Ajani vs. Nicol Bolas](https://magic.tradingcarddex.com/sets/duel-decks-ajani-vs-nicol-bolas-card-list) | 80 | [`Duel Deck/MTG-Duel-Decks-Ajani-vs-Nicol-Bolas.csv`](Duel%20Deck/MTG-Duel-Decks-Ajani-vs-Nicol-Bolas.csv) |
| [Duel Decks: Venser vs. Koth](https://magic.tradingcarddex.com/sets/duel-decks-venser-vs-koth-card-list) | 77 | [`Duel Deck/MTG-Duel-Decks-Venser-vs-Koth.csv`](Duel%20Deck/MTG-Duel-Decks-Venser-vs-Koth.csv) |
| [Duel Decks: Izzet vs. Golgari](https://magic.tradingcarddex.com/sets/duel-decks-izzet-vs-golgari-card-list) | 90 | [`Duel Deck/MTG-Duel-Decks-Izzet-vs-Golgari.csv`](Duel%20Deck/MTG-Duel-Decks-Izzet-vs-Golgari.csv) |
| [Duel Decks: Sorin vs. Tibalt](https://magic.tradingcarddex.com/sets/duel-decks-sorin-vs-tibalt-card-list) | 80 | [`Duel Deck/MTG-Duel-Decks-Sorin-vs-Tibalt.csv`](Duel%20Deck/MTG-Duel-Decks-Sorin-vs-Tibalt.csv) |
| [Duel Decks: Heroes vs. Monsters](https://magic.tradingcarddex.com/sets/duel-decks-heroes-vs-monsters-card-list) | 81 | [`Duel Deck/MTG-Duel-Decks-Heroes-vs-Monsters.csv`](Duel%20Deck/MTG-Duel-Decks-Heroes-vs-Monsters.csv) |
| [Duel Decks: Jace vs. Vraska](https://magic.tradingcarddex.com/sets/duel-decks-jace-vs-vraska-card-list) | 88 | [`Duel Deck/MTG-Duel-Decks-Jace-vs-Vraska.csv`](Duel%20Deck/MTG-Duel-Decks-Jace-vs-Vraska.csv) |
| [Duel Decks: Speed vs. Cunning](https://magic.tradingcarddex.com/sets/duel-decks-speed-vs-cunning-card-list) | 82 | [`Duel Deck/MTG-Duel-Decks-Speed-vs-Cunning.csv`](Duel%20Deck/MTG-Duel-Decks-Speed-vs-Cunning.csv) |
| [Duel Decks Anthology: Divine vs. Demonic](https://magic.tradingcarddex.com/sets/duel-decks-anthology-divine-vs-demonic-card-list) | 62 | [`Duel Deck/MTG-Duel-Decks-Anthology-Divine-vs-Demonic.csv`](Duel%20Deck/MTG-Duel-Decks-Anthology-Divine-vs-Demonic.csv) |
| [Duel Decks Anthology: Elves vs. Goblins](https://magic.tradingcarddex.com/sets/duel-decks-anthology-elves-vs-goblins-card-list) | 62 | [`Duel Deck/MTG-Duel-Decks-Anthology-Elves-vs-Goblins.csv`](Duel%20Deck/MTG-Duel-Decks-Anthology-Elves-vs-Goblins.csv) |
| [Duel Decks Anthology: Garruk vs. Liliana](https://magic.tradingcarddex.com/sets/duel-decks-anthology-garruk-vs-liliana-card-list) | 63 | [`Duel Deck/MTG-Duel-Decks-Anthology-Garruk-vs-Liliana.csv`](Duel%20Deck/MTG-Duel-Decks-Anthology-Garruk-vs-Liliana.csv) |
| [Duel Decks Anthology: Jace vs. Chandra](https://magic.tradingcarddex.com/sets/duel-decks-anthology-jace-vs-chandra-card-list) | 62 | [`Duel Deck/MTG-Duel-Decks-Anthology-Jace-vs-Chandra.csv`](Duel%20Deck/MTG-Duel-Decks-Anthology-Jace-vs-Chandra.csv) |
| [Duel Decks: Elspeth vs. Kiora](https://magic.tradingcarddex.com/sets/duel-decks-elspeth-vs-kiora-card-list) | 67 | [`Duel Deck/MTG-Duel-Decks-Elspeth-vs-Kiora.csv`](Duel%20Deck/MTG-Duel-Decks-Elspeth-vs-Kiora.csv) |
| [Duel Decks: Zendikar vs. Eldrazi](https://magic.tradingcarddex.com/sets/duel-decks-zendikar-vs-eldrazi-card-list) | 80 | [`Duel Deck/MTG-Duel-Decks-Zendikar-vs-Eldrazi.csv`](Duel%20Deck/MTG-Duel-Decks-Zendikar-vs-Eldrazi.csv) |
| [Duel Decks: Blessed vs. Cursed](https://magic.tradingcarddex.com/sets/duel-decks-blessed-vs-cursed-card-list) | 80 | [`Duel Deck/MTG-Duel-Decks-Blessed-vs-Cursed.csv`](Duel%20Deck/MTG-Duel-Decks-Blessed-vs-Cursed.csv) |
| [Duel Decks: Nissa vs. Ob Nixilis](https://magic.tradingcarddex.com/sets/duel-decks-nissa-vs-ob-nixilis-card-list) | 76 | [`Duel Deck/MTG-Duel-Decks-Nissa-vs-Ob-Nixilis.csv`](Duel%20Deck/MTG-Duel-Decks-Nissa-vs-Ob-Nixilis.csv) |
| [Duel Decks: Mind vs. Might](https://magic.tradingcarddex.com/sets/duel-decks-mind-vs-might-card-list) | 65 | [`Duel Deck/MTG-Duel-Decks-Mind-vs-Might.csv`](Duel%20Deck/MTG-Duel-Decks-Mind-vs-Might.csv) |
| [Duel Decks: Merfolk vs. Goblins](https://magic.tradingcarddex.com/sets/duel-decks-merfolk-vs-goblins-card-list) | 63 | [`Duel Deck/MTG-Duel-Decks-Merfolk-vs-Goblins.csv`](Duel%20Deck/MTG-Duel-Decks-Merfolk-vs-Goblins.csv) |
| [Duel Decks: Elves vs. Inventors](https://magic.tradingcarddex.com/sets/duel-decks-elves-vs-inventors-card-list) | 76 | [`Duel Deck/MTG-Duel-Decks-Elves-vs-Inventors.csv`](Duel%20Deck/MTG-Duel-Decks-Elves-vs-Inventors.csv) |
| [Global Series Jiang Yanggu & Mu Yanling](https://magic.tradingcarddex.com/sets/global-series-jiang-yanggu-mu-yanling-card-list) | 41 | [`Duel Deck/MTG-Global-Series-Jiang-Yanggu-and-Mu-Yanling.csv`](Duel%20Deck/MTG-Global-Series-Jiang-Yanggu-and-Mu-Yanling.csv) |

### From The Vault (10 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [From the Vault: Dragons](https://magic.tradingcarddex.com/sets/from-the-vault-dragons-card-list) | 15 | [`From The Vault/MTG-From-the-Vault-Dragons.csv`](From%20The%20Vault/MTG-From-the-Vault-Dragons.csv) |
| [From the Vault: Exiled](https://magic.tradingcarddex.com/sets/from-the-vault-exiled-card-list) | 15 | [`From The Vault/MTG-From-the-Vault-Exiled.csv`](From%20The%20Vault/MTG-From-the-Vault-Exiled.csv) |
| [From the Vault: Relics](https://magic.tradingcarddex.com/sets/from-the-vault-relics-card-list) | 15 | [`From The Vault/MTG-From-the-Vault-Relics.csv`](From%20The%20Vault/MTG-From-the-Vault-Relics.csv) |
| [From the Vault: Legends](https://magic.tradingcarddex.com/sets/from-the-vault-legends-card-list) | 15 | [`From The Vault/MTG-From-the-Vault-Legends.csv`](From%20The%20Vault/MTG-From-the-Vault-Legends.csv) |
| [From the Vault: Realms](https://magic.tradingcarddex.com/sets/from-the-vault-realms-card-list) | 15 | [`From The Vault/MTG-From-the-Vault-Realms.csv`](From%20The%20Vault/MTG-From-the-Vault-Realms.csv) |
| [From the Vault: Twenty](https://magic.tradingcarddex.com/sets/from-the-vault-twenty-card-list) | 20 | [`From The Vault/MTG-From-the-Vault-Twenty.csv`](From%20The%20Vault/MTG-From-the-Vault-Twenty.csv) |
| [From the Vault: Annihilation](https://magic.tradingcarddex.com/sets/from-the-vault-annihilation-card-list) | 15 | [`From The Vault/MTG-From-the-Vault-Annihilation.csv`](From%20The%20Vault/MTG-From-the-Vault-Annihilation.csv) |
| [From the Vault: Angels](https://magic.tradingcarddex.com/sets/from-the-vault-angels-card-list) | 15 | [`From The Vault/MTG-From-the-Vault-Angels.csv`](From%20The%20Vault/MTG-From-the-Vault-Angels.csv) |
| [From the Vault: Lore](https://magic.tradingcarddex.com/sets/from-the-vault-lore-card-list) | 16 | [`From The Vault/MTG-From-the-Vault-Lore.csv`](From%20The%20Vault/MTG-From-the-Vault-Lore.csv) |
| [From the Vault: Transform](https://magic.tradingcarddex.com/sets/from-the-vault-transform-card-list) | 16 | [`From The Vault/MTG-From-the-Vault-Transform.csv`](From%20The%20Vault/MTG-From-the-Vault-Transform.csv) |

### Planechase (6 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Planechase](https://magic.tradingcarddex.com/sets/planechase-card-list) | 169 | [`Planechase/MTG-Planechase.csv`](Planechase/MTG-Planechase.csv) |
| [Planechase Planes](https://magic.tradingcarddex.com/sets/planechase-planes-card-list) | 40 | [`Planechase/MTG-Planechase-Planes.csv`](Planechase/MTG-Planechase-Planes.csv) |
| [Planechase 2012](https://magic.tradingcarddex.com/sets/planechase-2012-card-list) | 156 | [`Planechase/MTG-Planechase-2012.csv`](Planechase/MTG-Planechase-2012.csv) |
| [Planechase 2012 Planes](https://magic.tradingcarddex.com/sets/planechase-2012-planes-card-list) | 40 | [`Planechase/MTG-Planechase-2012-Planes.csv`](Planechase/MTG-Planechase-2012-Planes.csv) |
| [Planechase Anthology](https://magic.tradingcarddex.com/sets/planechase-anthology-card-list) | 156 | [`Planechase/MTG-Planechase-Anthology.csv`](Planechase/MTG-Planechase-Anthology.csv) |
| [Planechase Anthology Planes](https://magic.tradingcarddex.com/sets/planechase-anthology-planes-card-list) | 86 | [`Planechase/MTG-Planechase-Anthology-Planes.csv`](Planechase/MTG-Planechase-Anthology-Planes.csv) |

### Premium Deck (3 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Premium Deck Series: Slivers](https://magic.tradingcarddex.com/sets/premium-deck-series-slivers-card-list) | 41 | [`Premium Deck/MTG-Premium-Deck-Series-Slivers.csv`](Premium%20Deck/MTG-Premium-Deck-Series-Slivers.csv) |
| [Premium Deck Series: Fire and Lightning](https://magic.tradingcarddex.com/sets/premium-deck-series-fire-and-lightning-card-list) | 34 | [`Premium Deck/MTG-Premium-Deck-Series-Fire-and-Lightning.csv`](Premium%20Deck/MTG-Premium-Deck-Series-Fire-and-Lightning.csv) |
| [Premium Deck Series: Graveborn](https://magic.tradingcarddex.com/sets/premium-deck-series-graveborn-card-list) | 30 | [`Premium Deck/MTG-Premium-Deck-Series-Graveborn.csv`](Premium%20Deck/MTG-Premium-Deck-Series-Graveborn.csv) |

### Archenemy (4 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Archenemy](https://magic.tradingcarddex.com/sets/archenemy-card-list) | 150 | [`Archenemy/MTG-Archenemy.csv`](Archenemy/MTG-Archenemy.csv) |
| [Archenemy Schemes](https://magic.tradingcarddex.com/sets/archenemy-schemes-card-list) | 45 | [`Archenemy/MTG-Archenemy-Schemes.csv`](Archenemy/MTG-Archenemy-Schemes.csv) |
| [Archenemy: Nicol Bolas](https://magic.tradingcarddex.com/sets/archenemy-nicol-bolas-card-list) | 106 | [`Archenemy/MTG-Archenemy-Nicol-Bolas.csv`](Archenemy/MTG-Archenemy-Nicol-Bolas.csv) |
| [Archenemy: Nicol Bolas Schemes](https://magic.tradingcarddex.com/sets/archenemy-nicol-bolas-schemes-card-list) | 20 | [`Archenemy/MTG-Archenemy-Nicol-Bolas-Schemes.csv`](Archenemy/MTG-Archenemy-Nicol-Bolas-Schemes.csv) |

### Commander (47 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Commander 2011](https://magic.tradingcarddex.com/sets/commander-2011-card-list) | 318 | [`Commander/MTG-Commander-2011.csv`](Commander/MTG-Commander-2011.csv) |
| [Commander 2013](https://magic.tradingcarddex.com/sets/commander-2013-card-list) | 356 | [`Commander/MTG-Commander-2013.csv`](Commander/MTG-Commander-2013.csv) |
| [Commander 2014](https://magic.tradingcarddex.com/sets/commander-2014-card-list) | 337 | [`Commander/MTG-Commander-2014.csv`](Commander/MTG-Commander-2014.csv) |
| [Commander 2015](https://magic.tradingcarddex.com/sets/commander-2015-card-list) | 342 | [`Commander/MTG-Commander-2015.csv`](Commander/MTG-Commander-2015.csv) |
| [Commander 2016](https://magic.tradingcarddex.com/sets/commander-2016-card-list) | 351 | [`Commander/MTG-Commander-2016.csv`](Commander/MTG-Commander-2016.csv) |
| [Commander Anthology](https://magic.tradingcarddex.com/sets/commander-anthology-card-list) | 320 | [`Commander/MTG-Commander-Anthology.csv`](Commander/MTG-Commander-Anthology.csv) |
| [Commander 2017](https://magic.tradingcarddex.com/sets/commander-2017-card-list) | 309 | [`Commander/MTG-Commander-2017.csv`](Commander/MTG-Commander-2017.csv) |
| [Commander Anthology Volume II](https://magic.tradingcarddex.com/sets/commander-anthology-volume-ii-card-list) | 312 | [`Commander/MTG-Commander-Anthology-Volume-II.csv`](Commander/MTG-Commander-Anthology-Volume-II.csv) |
| [Commander 2018](https://magic.tradingcarddex.com/sets/commander-2018-card-list) | 307 | [`Commander/MTG-Commander-2018.csv`](Commander/MTG-Commander-2018.csv) |
| [Commander 2019](https://magic.tradingcarddex.com/sets/commander-2019-card-list) | 302 | [`Commander/MTG-Commander-2019.csv`](Commander/MTG-Commander-2019.csv) |
| [Commander 2020](https://magic.tradingcarddex.com/sets/commander-2020-card-list) | 322 | [`Commander/MTG-Commander-2020.csv`](Commander/MTG-Commander-2020.csv) |
| [Zendikar Rising Commander](https://magic.tradingcarddex.com/sets/zendikar-rising-commander-card-list) | 142 | [`Commander/MTG-Zendikar-Rising-Commander.csv`](Commander/MTG-Zendikar-Rising-Commander.csv) |
| [Kaldheim Commander](https://magic.tradingcarddex.com/sets/kaldheim-commander-card-list) | 119 | [`Commander/MTG-Kaldheim-Commander.csv`](Commander/MTG-Kaldheim-Commander.csv) |
| [Commander 2021](https://magic.tradingcarddex.com/sets/commander-2021-card-list) | 409 | [`Commander/MTG-Commander-2021.csv`](Commander/MTG-Commander-2021.csv) |
| [Forgotten Realms Commander](https://magic.tradingcarddex.com/sets/forgotten-realms-commander-card-list) | 331 | [`Commander/MTG-Forgotten-Realms-Commander.csv`](Commander/MTG-Forgotten-Realms-Commander.csv) |
| [Midnight Hunt Commander](https://magic.tradingcarddex.com/sets/midnight-hunt-commander-card-list) | 187 | [`Commander/MTG-Midnight-Hunt-Commander.csv`](Commander/MTG-Midnight-Hunt-Commander.csv) |
| [Crimson Vow Commander](https://magic.tradingcarddex.com/sets/crimson-vow-commander-card-list) | 188 | [`Commander/MTG-Crimson-Vow-Commander.csv`](Commander/MTG-Crimson-Vow-Commander.csv) |
| [Neon Dynasty Commander](https://magic.tradingcarddex.com/sets/neon-dynasty-commander-card-list) | 179 | [`Commander/MTG-Neon-Dynasty-Commander.csv`](Commander/MTG-Neon-Dynasty-Commander.csv) |
| [New Capenna Commander](https://magic.tradingcarddex.com/sets/new-capenna-commander-card-list) | 447 | [`Commander/MTG-New-Capenna-Commander.csv`](Commander/MTG-New-Capenna-Commander.csv) |
| [Dominaria United Commander](https://magic.tradingcarddex.com/sets/dominaria-united-commander-card-list) | 240 | [`Commander/MTG-Dominaria-United-Commander.csv`](Commander/MTG-Dominaria-United-Commander.csv) |
| [Warhammer 40,000 Commander](https://magic.tradingcarddex.com/sets/warhammer-40000-commander-card-list) | 617 | [`Commander/MTG-Warhammer-40-000-Commander.csv`](Commander/MTG-Warhammer-40-000-Commander.csv) |
| [The Brothers' War Commander](https://magic.tradingcarddex.com/sets/the-brothers-war-commander-card-list) | 209 | [`Commander/MTG-The-Brothers-War-Commander.csv`](Commander/MTG-The-Brothers-War-Commander.csv) |
| [Starter Commander Decks](https://magic.tradingcarddex.com/sets/starter-commander-decks-card-list) | 352 | [`Commander/MTG-Starter-Commander-Decks.csv`](Commander/MTG-Starter-Commander-Decks.csv) |
| [Phyrexia: All Will Be One Commander](https://magic.tradingcarddex.com/sets/phyrexia-all-will-be-one-commander-card-list) | 174 | [`Commander/MTG-Phyrexia-All-Will-Be-One-Commander.csv`](Commander/MTG-Phyrexia-All-Will-Be-One-Commander.csv) |
| [March of the Machine Commander](https://magic.tradingcarddex.com/sets/march-of-the-machine-commander-card-list) | 450 | [`Commander/MTG-March-of-the-Machine-Commander.csv`](Commander/MTG-March-of-the-Machine-Commander.csv) |
| [Tales of Middle-earth Commander](https://magic.tradingcarddex.com/sets/tales-of-middleearth-commander-card-list) | 585 | [`Commander/MTG-Tales-of-Middle-earth-Commander.csv`](Commander/MTG-Tales-of-Middle-earth-Commander.csv) |
| [Wilds of Eldraine Commander](https://magic.tradingcarddex.com/sets/wilds-of-eldraine-commander-card-list) | 173 | [`Commander/MTG-Wilds-of-Eldraine-Commander.csv`](Commander/MTG-Wilds-of-Eldraine-Commander.csv) |
| [Doctor Who](https://magic.tradingcarddex.com/sets/doctor-who-card-list) | 1178 | [`Commander/MTG-Doctor-Who.csv`](Commander/MTG-Doctor-Who.csv) |
| [The Lost Caverns of Ixalan Commander](https://magic.tradingcarddex.com/sets/the-lost-caverns-of-ixalan-commander-card-list) | 370 | [`Commander/MTG-The-Lost-Caverns-of-Ixalan-Commander.csv`](Commander/MTG-The-Lost-Caverns-of-Ixalan-Commander.csv) |
| [Murders at Karlov Manor Commander](https://magic.tradingcarddex.com/sets/murders-at-karlov-manor-commander-card-list) | 358 | [`Commander/MTG-Murders-at-Karlov-Manor-Commander.csv`](Commander/MTG-Murders-at-Karlov-Manor-Commander.csv) |
| [Fallout](https://magic.tradingcarddex.com/sets/fallout-card-list) | 1068 | [`Commander/MTG-Fallout.csv`](Commander/MTG-Fallout.csv) |
| [Outlaws of Thunder Junction Commander](https://magic.tradingcarddex.com/sets/outlaws-of-thunder-junction-commander-card-list) | 342 | [`Commander/MTG-Outlaws-of-Thunder-Junction-Commander.csv`](Commander/MTG-Outlaws-of-Thunder-Junction-Commander.csv) |
| [Modern Horizons 3 Commander](https://magic.tradingcarddex.com/sets/modern-horizons-3-commander-card-list) | 398 | [`Commander/MTG-Modern-Horizons-3-Commander.csv`](Commander/MTG-Modern-Horizons-3-Commander.csv) |
| [Bloomburrow Commander](https://magic.tradingcarddex.com/sets/bloomburrow-commander-card-list) | 356 | [`Commander/MTG-Bloomburrow-Commander.csv`](Commander/MTG-Bloomburrow-Commander.csv) |
| [Duskmourn: House of Horror Commander](https://magic.tradingcarddex.com/sets/duskmourn-house-of-horror-commander-card-list) | 373 | [`Commander/MTG-Duskmourn-House-of-Horror-Commander.csv`](Commander/MTG-Duskmourn-House-of-Horror-Commander.csv) |
| [Foundations Commander](https://magic.tradingcarddex.com/sets/foundations-commander-card-list) | 3 | [`Commander/MTG-Foundations-Commander.csv`](Commander/MTG-Foundations-Commander.csv) |
| [Aetherdrift Commander](https://magic.tradingcarddex.com/sets/aetherdrift-commander-card-list) | 184 | [`Commander/MTG-Aetherdrift-Commander.csv`](Commander/MTG-Aetherdrift-Commander.csv) |
| [Tarkir: Dragonstorm Commander](https://magic.tradingcarddex.com/sets/tarkir-dragonstorm-commander-card-list) | 413 | [`Commander/MTG-Tarkir-Dragonstorm-Commander.csv`](Commander/MTG-Tarkir-Dragonstorm-Commander.csv) |
| [Final Fantasy Commander](https://magic.tradingcarddex.com/sets/final-fantasy-commander-card-list) | 444 | [`Commander/MTG-Final-Fantasy-Commander.csv`](Commander/MTG-Final-Fantasy-Commander.csv) |
| [Edge of Eternities Commander](https://magic.tradingcarddex.com/sets/edge-of-eternities-commander-card-list) | 191 | [`Commander/MTG-Edge-of-Eternities-Commander.csv`](Commander/MTG-Edge-of-Eternities-Commander.csv) |
| [Lorwyn Eclipsed Commander](https://magic.tradingcarddex.com/sets/lorwyn-eclipsed-commander-card-list) | 176 | [`Commander/MTG-Lorwyn-Eclipsed-Commander.csv`](Commander/MTG-Lorwyn-Eclipsed-Commander.csv) |
| [Secrets of Strixhaven Commander](https://magic.tradingcarddex.com/sets/secrets-of-strixhaven-commander-card-list) | 426 | [`Commander/MTG-Secrets-of-Strixhaven-Commander.csv`](Commander/MTG-Secrets-of-Strixhaven-Commander.csv) |
| [Marvel Super Heroes Commander](https://magic.tradingcarddex.com/sets/marvel-super-heroes-commander-card-list) | 866 | [`Commander/MTG-Marvel-Super-Heroes-Commander.csv`](Commander/MTG-Marvel-Super-Heroes-Commander.csv) |
| [The Hobbit Commander](https://magic.tradingcarddex.com/sets/the-hobbit-commander-card-list) | 7 | [`Commander/MTG-The-Hobbit-Commander.csv`](Commander/MTG-The-Hobbit-Commander.csv) |
| [Reality Fracture Commander](https://magic.tradingcarddex.com/sets/reality-fracture-commander-card-list) | 103 | [`Commander/MTG-Reality-Fracture-Commander.csv`](Commander/MTG-Reality-Fracture-Commander.csv) |
| [Star Trek Commander](https://magic.tradingcarddex.com/sets/star-trek-commander-card-list) | 41 | [`Commander/MTG-Star-Trek-Commander.csv`](Commander/MTG-Star-Trek-Commander.csv) |
| [Darkhold Destiny Commander](https://magic.tradingcarddex.com/sets/darkhold-destiny-commander-card-list) | 1 | [`Commander/MTG-Darkhold-Destiny-Commander.csv`](Commander/MTG-Darkhold-Destiny-Commander.csv) |

### Arsenal (3 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Commander's Arsenal](https://magic.tradingcarddex.com/sets/commanders-arsenal-card-list) | 18 | [`Arsenal/MTG-Commanders-Arsenal.csv`](Arsenal/MTG-Commanders-Arsenal.csv) |
| [Commander Collection: Green](https://magic.tradingcarddex.com/sets/commander-collection-green-card-list) | 8 | [`Arsenal/MTG-Commander-Collection-Green.csv`](Arsenal/MTG-Commander-Collection-Green.csv) |
| [Commander Collection: Black](https://magic.tradingcarddex.com/sets/commander-collection-black-card-list) | 9 | [`Arsenal/MTG-Commander-Collection-Black.csv`](Arsenal/MTG-Commander-Collection-Black.csv) |

### Draft Innovation (19 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Conspiracy](https://magic.tradingcarddex.com/sets/conspiracy-card-list) | 210 | [`Draft Innovation/MTG-Conspiracy.csv`](Draft%20Innovation/MTG-Conspiracy.csv) |
| [Conspiracy: Take the Crown](https://magic.tradingcarddex.com/sets/conspiracy-take-the-crown-card-list) | 222 | [`Draft Innovation/MTG-Conspiracy-Take-the-Crown.csv`](Draft%20Innovation/MTG-Conspiracy-Take-the-Crown.csv) |
| [Battlebond](https://magic.tradingcarddex.com/sets/battlebond-card-list) | 256 | [`Draft Innovation/MTG-Battlebond.csv`](Draft%20Innovation/MTG-Battlebond.csv) |
| [Modern Horizons](https://magic.tradingcarddex.com/sets/modern-horizons-card-list) | 255 | [`Draft Innovation/MTG-Modern-Horizons.csv`](Draft%20Innovation/MTG-Modern-Horizons.csv) |
| [Jumpstart](https://magic.tradingcarddex.com/sets/jumpstart-card-list) | 496 | [`Draft Innovation/MTG-Jumpstart.csv`](Draft%20Innovation/MTG-Jumpstart.csv) |
| [Commander Legends](https://magic.tradingcarddex.com/sets/commander-legends-card-list) | 718 | [`Draft Innovation/MTG-Commander-Legends.csv`](Draft%20Innovation/MTG-Commander-Legends.csv) |
| [Modern Horizons 1 Timeshifts](https://magic.tradingcarddex.com/sets/modern-horizons-1-timeshifts-card-list) | 40 | [`Draft Innovation/MTG-Modern-Horizons-1-Timeshifts.csv`](Draft%20Innovation/MTG-Modern-Horizons-1-Timeshifts.csv) |
| [Modern Horizons 2](https://magic.tradingcarddex.com/sets/modern-horizons-2-card-list) | 494 | [`Draft Innovation/MTG-Modern-Horizons-2.csv`](Draft%20Innovation/MTG-Modern-Horizons-2.csv) |
| [Jumpstart: Historic Horizons](https://magic.tradingcarddex.com/sets/jumpstart-historic-horizons-card-list) | 389 | [`Draft Innovation/MTG-Jumpstart-Historic-Horizons.csv`](Draft%20Innovation/MTG-Jumpstart-Historic-Horizons.csv) |
| [Innistrad: Double Feature](https://magic.tradingcarddex.com/sets/innistrad-double-feature-card-list) | 535 | [`Draft Innovation/MTG-Innistrad-Double-Feature.csv`](Draft%20Innovation/MTG-Innistrad-Double-Feature.csv) |
| [Commander Legends: Battle for Baldur's Gate](https://magic.tradingcarddex.com/sets/commander-legends-battle-for-baldurs-gate-card-list) | 936 | [`Draft Innovation/MTG-Commander-Legends-Battle-for-Baldurs-Gate.csv`](Draft%20Innovation/MTG-Commander-Legends-Battle-for-Baldurs-Gate.csv) |
| [Jumpstart 2022](https://magic.tradingcarddex.com/sets/jumpstart-2022-card-list) | 835 | [`Draft Innovation/MTG-Jumpstart-2022.csv`](Draft%20Innovation/MTG-Jumpstart-2022.csv) |
| [The Lord of the Rings: Tales of Middle-earth](https://magic.tradingcarddex.com/sets/the-lord-of-the-rings-tales-of-middleearth-card-list) | 855 | [`Draft Innovation/MTG-The-Lord-of-the-Rings-Tales-of-Middle-earth.csv`](Draft%20Innovation/MTG-The-Lord-of-the-Rings-Tales-of-Middle-earth.csv) |
| [Ravnica: Clue Edition](https://magic.tradingcarddex.com/sets/ravnica-clue-edition-card-list) | 284 | [`Draft Innovation/MTG-Ravnica-Clue-Edition.csv`](Draft%20Innovation/MTG-Ravnica-Clue-Edition.csv) |
| [Modern Horizons 2 Timeshifts](https://magic.tradingcarddex.com/sets/modern-horizons-2-timeshifts-card-list) | 16 | [`Draft Innovation/MTG-Modern-Horizons-2-Timeshifts.csv`](Draft%20Innovation/MTG-Modern-Horizons-2-Timeshifts.csv) |
| [Modern Horizons 3](https://magic.tradingcarddex.com/sets/modern-horizons-3-card-list) | 528 | [`Draft Innovation/MTG-Modern-Horizons-3.csv`](Draft%20Innovation/MTG-Modern-Horizons-3.csv) |
| [Assassin's Creed](https://magic.tradingcarddex.com/sets/assassins-creed-card-list) | 306 | [`Draft Innovation/MTG-Assassins-Creed.csv`](Draft%20Innovation/MTG-Assassins-Creed.csv) |
| [Foundations Jumpstart](https://magic.tradingcarddex.com/sets/foundations-jumpstart-card-list) | 779 | [`Draft Innovation/MTG-Foundations-Jumpstart.csv`](Draft%20Innovation/MTG-Foundations-Jumpstart.csv) |
| [Mystery Booster Commander Edition](https://magic.tradingcarddex.com/sets/mystery-booster-commander-edition-card-list) | 80 | [`Draft Innovation/MTG-Mystery-Booster-Commander-Edition.csv`](Draft%20Innovation/MTG-Mystery-Booster-Commander-Edition.csv) |

### Masterpiece (16 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Zendikar Expeditions](https://magic.tradingcarddex.com/sets/zendikar-expeditions-card-list) | 45 | [`Masterpiece/MTG-Zendikar-Expeditions.csv`](Masterpiece/MTG-Zendikar-Expeditions.csv) |
| [Kaladesh Inventions](https://magic.tradingcarddex.com/sets/kaladesh-inventions-card-list) | 54 | [`Masterpiece/MTG-Kaladesh-Inventions.csv`](Masterpiece/MTG-Kaladesh-Inventions.csv) |
| [Amonkhet Invocations](https://magic.tradingcarddex.com/sets/amonkhet-invocations-card-list) | 54 | [`Masterpiece/MTG-Amonkhet-Invocations.csv`](Masterpiece/MTG-Amonkhet-Invocations.csv) |
| [Mythic Edition](https://magic.tradingcarddex.com/sets/mythic-edition-card-list) | 24 | [`Masterpiece/MTG-Mythic-Edition.csv`](Masterpiece/MTG-Mythic-Edition.csv) |
| [Ultimate Box Topper](https://magic.tradingcarddex.com/sets/ultimate-box-topper-card-list) | 40 | [`Masterpiece/MTG-Ultimate-Box-Topper.csv`](Masterpiece/MTG-Ultimate-Box-Topper.csv) |
| [Zendikar Rising Expeditions](https://magic.tradingcarddex.com/sets/zendikar-rising-expeditions-card-list) | 30 | [`Masterpiece/MTG-Zendikar-Rising-Expeditions.csv`](Masterpiece/MTG-Zendikar-Rising-Expeditions.csv) |
| [Strixhaven Mystical Archive](https://magic.tradingcarddex.com/sets/strixhaven-mystical-archive-card-list) | 63 | [`Masterpiece/MTG-Strixhaven-Mystical-Archive.csv`](Masterpiece/MTG-Strixhaven-Mystical-Archive.csv) |
| [The Brothers' War Retro Artifacts](https://magic.tradingcarddex.com/sets/the-brothers-war-retro-artifacts-card-list) | 189 | [`Masterpiece/MTG-The-Brothers-War-Retro-Artifacts.csv`](Masterpiece/MTG-The-Brothers-War-Retro-Artifacts.csv) |
| [Transformers](https://magic.tradingcarddex.com/sets/transformers-card-list) | 29 | [`Masterpiece/MTG-Transformers.csv`](Masterpiece/MTG-Transformers.csv) |
| [Multiverse Legends](https://magic.tradingcarddex.com/sets/multiverse-legends-card-list) | 261 | [`Masterpiece/MTG-Multiverse-Legends.csv`](Masterpiece/MTG-Multiverse-Legends.csv) |
| [Wilds of Eldraine: Enchanting Tales](https://magic.tradingcarddex.com/sets/wilds-of-eldraine-enchanting-tales-card-list) | 103 | [`Masterpiece/MTG-Wilds-of-Eldraine-Enchanting-Tales.csv`](Masterpiece/MTG-Wilds-of-Eldraine-Enchanting-Tales.csv) |
| [Jurassic World Collection](https://magic.tradingcarddex.com/sets/jurassic-world-collection-card-list) | 45 | [`Masterpiece/MTG-Jurassic-World-Collection.csv`](Masterpiece/MTG-Jurassic-World-Collection.csv) |
| [Special Guests](https://magic.tradingcarddex.com/sets/special-guests-card-list) | 134 | [`Masterpiece/MTG-Special-Guests.csv`](Masterpiece/MTG-Special-Guests.csv) |
| [Breaking News](https://magic.tradingcarddex.com/sets/breaking-news-card-list) | 80 | [`Masterpiece/MTG-Breaking-News.csv`](Masterpiece/MTG-Breaking-News.csv) |
| [Final Fantasy: Through the Ages](https://magic.tradingcarddex.com/sets/final-fantasy-through-the-ages-card-list) | 65 | [`Masterpiece/MTG-Final-Fantasy-Through-the-Ages.csv`](Masterpiece/MTG-Final-Fantasy-Through-the-Ages.csv) |
| [Edge of Eternities: Stellar Sights](https://magic.tradingcarddex.com/sets/edge-of-eternities-stellar-sights-card-list) | 180 | [`Masterpiece/MTG-Edge-of-Eternities-Stellar-Sights.csv`](Masterpiece/MTG-Edge-of-Eternities-Stellar-Sights.csv) |

### Treasure Chest (2 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Legendary Cube Prize Pack](https://magic.tradingcarddex.com/sets/legendary-cube-prize-pack-card-list) | 149 | [`Treasure Chest/MTG-Legendary-Cube-Prize-Pack.csv`](Treasure%20Chest/MTG-Legendary-Cube-Prize-Pack.csv) |
| [Treasure Chest](https://magic.tradingcarddex.com/sets/treasure-chest-card-list) | 282 | [`Treasure Chest/MTG-Treasure-Chest.csv`](Treasure%20Chest/MTG-Treasure-Chest.csv) |

### Spellbook (3 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Signature Spellbook: Jace](https://magic.tradingcarddex.com/sets/signature-spellbook-jace-card-list) | 8 | [`Spellbook/MTG-Signature-Spellbook-Jace.csv`](Spellbook/MTG-Signature-Spellbook-Jace.csv) |
| [Signature Spellbook: Gideon](https://magic.tradingcarddex.com/sets/signature-spellbook-gideon-card-list) | 8 | [`Spellbook/MTG-Signature-Spellbook-Gideon.csv`](Spellbook/MTG-Signature-Spellbook-Gideon.csv) |
| [Signature Spellbook: Chandra](https://magic.tradingcarddex.com/sets/signature-spellbook-chandra-card-list) | 8 | [`Spellbook/MTG-Signature-Spellbook-Chandra.csv`](Spellbook/MTG-Signature-Spellbook-Chandra.csv) |

### Minigame (15 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Zendikar Rising Minigames](https://magic.tradingcarddex.com/sets/zendikar-rising-minigames-card-list) | 5 | [`Minigame/MTG-Zendikar-Rising-Minigames.csv`](Minigame/MTG-Zendikar-Rising-Minigames.csv) |
| [Kaldheim Minigames](https://magic.tradingcarddex.com/sets/kaldheim-minigames-card-list) | 5 | [`Minigame/MTG-Kaldheim-Minigames.csv`](Minigame/MTG-Kaldheim-Minigames.csv) |
| [Strixhaven: School of Mages Minigames](https://magic.tradingcarddex.com/sets/strixhaven-school-of-mages-minigames-card-list) | 5 | [`Minigame/MTG-Strixhaven-School-of-Mages-Minigames.csv`](Minigame/MTG-Strixhaven-School-of-Mages-Minigames.csv) |
| [Modern Horizons 2 Minigames](https://magic.tradingcarddex.com/sets/modern-horizons-2-minigames-card-list) | 5 | [`Minigame/MTG-Modern-Horizons-2-Minigames.csv`](Minigame/MTG-Modern-Horizons-2-Minigames.csv) |
| [Adventures in the Forgotten Realms Minigames](https://magic.tradingcarddex.com/sets/adventures-in-the-forgotten-realms-minigames-card-list) | 5 | [`Minigame/MTG-Adventures-in-the-Forgotten-Realms-Minigames.csv`](Minigame/MTG-Adventures-in-the-Forgotten-Realms-Minigames.csv) |
| [Innistrad: Midnight Hunt Minigames](https://magic.tradingcarddex.com/sets/innistrad-midnight-hunt-minigames-card-list) | 3 | [`Minigame/MTG-Innistrad-Midnight-Hunt-Minigames.csv`](Minigame/MTG-Innistrad-Midnight-Hunt-Minigames.csv) |
| [Innistrad: Crimson Vow Minigames](https://magic.tradingcarddex.com/sets/innistrad-crimson-vow-minigames-card-list) | 3 | [`Minigame/MTG-Innistrad-Crimson-Vow-Minigames.csv`](Minigame/MTG-Innistrad-Crimson-Vow-Minigames.csv) |
| [Kamigawa: Neon Dynasty Minigames](https://magic.tradingcarddex.com/sets/kamigawa-neon-dynasty-minigames-card-list) | 3 | [`Minigame/MTG-Kamigawa-Neon-Dynasty-Minigames.csv`](Minigame/MTG-Kamigawa-Neon-Dynasty-Minigames.csv) |
| [Streets of New Capenna Minigames](https://magic.tradingcarddex.com/sets/streets-of-new-capenna-minigames-card-list) | 3 | [`Minigame/MTG-Streets-of-New-Capenna-Minigames.csv`](Minigame/MTG-Streets-of-New-Capenna-Minigames.csv) |
| [Commander Legends: Battle for Baldur's Gate Minigames](https://magic.tradingcarddex.com/sets/commander-legends-battle-for-baldurs-gate-minigames-card-list) | 3 | [`Minigame/MTG-Commander-Legends-Battle-for-Baldurs-Gate-Minigames.csv`](Minigame/MTG-Commander-Legends-Battle-for-Baldurs-Gate-Minigames.csv) |
| [Dominaria United Minigames](https://magic.tradingcarddex.com/sets/dominaria-united-minigames-card-list) | 3 | [`Minigame/MTG-Dominaria-United-Minigames.csv`](Minigame/MTG-Dominaria-United-Minigames.csv) |
| [The Brothers' War Minigames](https://magic.tradingcarddex.com/sets/the-brothers-war-minigames-card-list) | 3 | [`Minigame/MTG-The-Brothers-War-Minigames.csv`](Minigame/MTG-The-Brothers-War-Minigames.csv) |
| [Phyrexia: All Will Be One Minigames](https://magic.tradingcarddex.com/sets/phyrexia-all-will-be-one-minigames-card-list) | 5 | [`Minigame/MTG-Phyrexia-All-Will-Be-One-Minigames.csv`](Minigame/MTG-Phyrexia-All-Will-Be-One-Minigames.csv) |
| [The Lord of the Rings: Tales of Middle-earth Minigames](https://magic.tradingcarddex.com/sets/the-lord-of-the-rings-tales-of-middleearth-minigames-card-list) | 1 | [`Minigame/MTG-The-Lord-of-the-Rings-Tales-of-Middle-earth-Minigames.csv`](Minigame/MTG-The-Lord-of-the-Rings-Tales-of-Middle-earth-Minigames.csv) |
| [Assassin's Creed Minigames](https://magic.tradingcarddex.com/sets/assassins-creed-minigames-card-list) | 3 | [`Minigame/MTG-Assassins-Creed-Minigames.csv`](Minigame/MTG-Assassins-Creed-Minigames.csv) |

### Alchemy (16 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Alchemy: Innistrad](https://magic.tradingcarddex.com/sets/alchemy-innistrad-card-list) | 63 | [`Alchemy/MTG-Alchemy-Innistrad.csv`](Alchemy/MTG-Alchemy-Innistrad.csv) |
| [Alchemy: Kamigawa](https://magic.tradingcarddex.com/sets/alchemy-kamigawa-card-list) | 30 | [`Alchemy/MTG-Alchemy-Kamigawa.csv`](Alchemy/MTG-Alchemy-Kamigawa.csv) |
| [Alchemy: New Capenna](https://magic.tradingcarddex.com/sets/alchemy-new-capenna-card-list) | 30 | [`Alchemy/MTG-Alchemy-New-Capenna.csv`](Alchemy/MTG-Alchemy-New-Capenna.csv) |
| [Alchemy Horizons: Baldur's Gate](https://magic.tradingcarddex.com/sets/alchemy-horizons-baldurs-gate-card-list) | 436 | [`Alchemy/MTG-Alchemy-Horizons-Baldurs-Gate.csv`](Alchemy/MTG-Alchemy-Horizons-Baldurs-Gate.csv) |
| [Alchemy: Dominaria](https://magic.tradingcarddex.com/sets/alchemy-dominaria-card-list) | 39 | [`Alchemy/MTG-Alchemy-Dominaria.csv`](Alchemy/MTG-Alchemy-Dominaria.csv) |
| [Alchemy: The Brothers' War](https://magic.tradingcarddex.com/sets/alchemy-the-brothers-war-card-list) | 31 | [`Alchemy/MTG-Alchemy-The-Brothers-War.csv`](Alchemy/MTG-Alchemy-The-Brothers-War.csv) |
| [Alchemy: Phyrexia](https://magic.tradingcarddex.com/sets/alchemy-phyrexia-card-list) | 30 | [`Alchemy/MTG-Alchemy-Phyrexia.csv`](Alchemy/MTG-Alchemy-Phyrexia.csv) |
| [Alchemy: Wilds of Eldraine](https://magic.tradingcarddex.com/sets/alchemy-wilds-of-eldraine-card-list) | 30 | [`Alchemy/MTG-Alchemy-Wilds-of-Eldraine.csv`](Alchemy/MTG-Alchemy-Wilds-of-Eldraine.csv) |
| [Alchemy: Ixalan](https://magic.tradingcarddex.com/sets/alchemy-ixalan-card-list) | 30 | [`Alchemy/MTG-Alchemy-Ixalan.csv`](Alchemy/MTG-Alchemy-Ixalan.csv) |
| [Alchemy: Murders at Karlov Manor](https://magic.tradingcarddex.com/sets/alchemy-murders-at-karlov-manor--card-list) | 30 | [`Alchemy/MTG-Alchemy-Murders-at-Karlov-Manor.csv`](Alchemy/MTG-Alchemy-Murders-at-Karlov-Manor.csv) |
| [Alchemy: Outlaws of Thunder Junction](https://magic.tradingcarddex.com/sets/alchemy-outlaws-of-thunder-junction-card-list) | 30 | [`Alchemy/MTG-Alchemy-Outlaws-of-Thunder-Junction.csv`](Alchemy/MTG-Alchemy-Outlaws-of-Thunder-Junction.csv) |
| [Alchemy: Bloomburrow](https://magic.tradingcarddex.com/sets/alchemy-bloomburrow-card-list) | 30 | [`Alchemy/MTG-Alchemy-Bloomburrow.csv`](Alchemy/MTG-Alchemy-Bloomburrow.csv) |
| [Alchemy: Duskmourn](https://magic.tradingcarddex.com/sets/alchemy-duskmourn-card-list) | 30 | [`Alchemy/MTG-Alchemy-Duskmourn.csv`](Alchemy/MTG-Alchemy-Duskmourn.csv) |
| [Alchemy: Aetherdrift](https://magic.tradingcarddex.com/sets/alchemy-aetherdrift-card-list) | 30 | [`Alchemy/MTG-Alchemy-Aetherdrift.csv`](Alchemy/MTG-Alchemy-Aetherdrift.csv) |
| [Alchemy: Tarkir](https://magic.tradingcarddex.com/sets/alchemy-tarkir-card-list) | 30 | [`Alchemy/MTG-Alchemy-Tarkir.csv`](Alchemy/MTG-Alchemy-Tarkir.csv) |
| [Alchemy: Edge of Eternities](https://magic.tradingcarddex.com/sets/alchemy-edge-of-eternities-card-list) | 40 | [`Alchemy/MTG-Alchemy-Edge-of-Eternities.csv`](Alchemy/MTG-Alchemy-Edge-of-Eternities.csv) |

---

## License

Licensed under **[CC BY 4.0](LICENSE)** (Creative Commons Attribution 4.0 International).
Free to use in spreadsheets, apps, videos, and commercial projects with attribution to **[Trading Card Dex](https://tradingcarddex.com)**.
