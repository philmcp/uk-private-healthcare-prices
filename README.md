# UK private healthcare prices by town

Middle (median) published prices for seven kinds of private treatment and care in the UK, for the country and for 128 towns and cities. 539 rows, checked in December 2026. CSV, CC BY 4.0.

**File:** [`uk-private-healthcare-prices.csv`](uk-private-healthcare-prices.csv)

| Service | Main figure | UK middle price | Businesses | Towns | Source site |
|---|---|---|---|---|---|
| Dental implants | Single implant with crown (per tooth) | £2,800 | 958 | 123 | [dentalimplantprices.co.uk](https://dentalimplantprices.co.uk/) |
| Composite bonding | Composite bonding, per tooth | £280 | 435 | 38 | [compositebondingcost.co.uk](https://compositebondingcost.co.uk/) |
| Fertility treatment | IVF cycle (per cycle) | £4,740 | 22 | 2 | [ivfcosts.co.uk](https://ivfcosts.co.uk/) |
| Hair transplant | Hair transplant (estimated price for 2,000 grafts) | £5,000 | 92 | 13 | [hairtransplantcostuk.co.uk](https://hairtransplantcostuk.co.uk/) |
| Live-in care | Live-in care, per week | £1,350 | 97 | 9 | [liveincarecosts.co.uk](https://liveincarecosts.co.uk/) |
| Private CT scan | CT scan, one area | £495 | 33 | none | [privatectscan.co.uk](https://privatectscan.co.uk/) |
| Cataract surgery | Standard lens (per eye) | £2,866 | 39 | none | [cataractcosts.co.uk](https://cataractcosts.co.uk/) |

## Columns

| Column | Meaning |
|---|---|
| `service` | One of the seven services |
| `treatment` | The treatment or item priced |
| `what_the_price_covers` | The unit or basis of the price, blank where providers rarely state one |
| `area_type` | `uk` or `town` |
| `area`, `nation` | The place. `nation` is blank for the UK rows |
| `middle_price_gbp` | The median published price, in whole pounds |
| `businesses` | How many separate businesses the figure rests on. Never fewer than 3 |
| `oldest_check` | The oldest date on which a price in that area was last seen on its provider's own website |
| `page` | The page that shows the figure |

## How the figures are made

- Each price was read on the provider's own public website. Nothing is a survey, a quote we asked for, or what a patient paid.
- A provider with several prices for one treatment counts at its lowest comparable price, and many of those are "from" prices. Read a figure as a middle *starting* price.
- A group with several branches does not outvote independents. In six of the services its branches share one vote. In fertility treatment each group votes once, with its lowest price.
- A town includes providers within a set distance of its centre. Each provider is counted in one town.
- A row needs prices from at least 3 separate businesses. Most small towns have no row for that reason.

## Limits

- Only providers that publish a price are counted. Those that do not may charge more or less.
- What a price includes differs between providers. The source pages say more.
- Hair transplant figures for 2,000 grafts are partly estimates, worked out from each clinic's own published prices.
- CT scans and cataract surgery have UK figures only.
- This is price information, not medical advice, and says nothing about quality.

## Who publishes this

Sellframe Ltd (registered in Scotland, SC472357), which also owns and runs the seven source sites linked above. The individual providers' prices are their own published words and are not in this file. To report a mistake, open an issue here or use the contact page of the site concerned.

## Licence

[Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/). Reuse the averages freely with credit to the source site in the `page` column.
