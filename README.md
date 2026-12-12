# NHS drug concessions

This project looks at NHS drug price concessions. A concession is when a medicine is hard to get, so the NHS pays pharmacies a higher price than normal for a month. We look at how often this happens, which kinds of medicine it hits most, and how much more the NHS pays.

## Data

The data is the NHS Drug Tariff. One row is one pack of a medicine in one month. It has the normal price and, if the pack was on concession that month, the concession price.

We only use August 2014 to November 2026, because those are the months where concessions are recorded.

## Main findings

- The number of packs on concession hit a record in 2026.
- Category M packs go on concession far more often than category A or C.
- On a typical concession the NHS pays 1.45 times the normal price. Half of all concessions are between 1.2 and 2.4 times.
- A few are much bigger. The largest was olanzapine 20mg in 2017, which went from £1.55 to £127 (82 times the normal price).

## Predictions for November 2026

We trained a model to guess which packs will go on concession in the next 3 months. It only looks at packs with no concession in the last 6 months, so it predicts new concessions. In testing (January 2024 to August 2026, retraining each month on only the data known by then), 16.4% of the model's top 50 packs each month went on concession, against 9.4% for picking the packs with the most recent concessions and 2.0% for picking at random. It beat the average pack in all 32 test months.

We then retrained it on all the data and used it to score the 3,089 packs in November 2026. Its raw scores came out too low, because concessions are more common now than in the 10 years it learns from, so we re-fitted them to the last 12 months of known answers. These are the 10 most likely to go on concession by the end of February 2027:

| Pack | Category | Concessions in last 2 years | Packs of same drug on concession now | Chance |
|---|---|---|---|---|
| Venlafaxine 225mg modified-release capsules 28 | M | 7 | 6 | 60.4% |
| Venlafaxine 37.5mg modified-release capsules 28 | M | 0 | 6 | 53.2% |
| Propranolol 80mg tablets 56 | M | 8 | 4 | 45.6% |
| Fluoxetine 30mg capsules 30 | M | 0 | 5 | 45.3% |
| Lamotrigine 100mg dispersible tablets sugar free 56 | M | 0 | 4 | 37.6% |
| Risperidone 500microgram tablets 20 | M | 9 | 2 | 31.6% |
| Atorvastatin 10mg tablets 28 | M | 0 | 3 | 30.4% |
| Gliclazide 30mg modified-release tablets 28 | M | 0 | 3 | 30.4% |
| Amoxicillin 3g oral powder sachets sugar free 2 | A | 0 | 8 | 30.2% |
| Amoxicillin 500mg/5ml oral suspension sugar free 100ml | A | 0 | 8 | 30.2% |

- 18 of the top 20 packs are category M, even though only 304 of the 3,089 packs are. The other 2 are amoxicillin (category A), which has 8 other packs on concession now.
- Within category M, the biggest signal is other packs of the same drug already being on concession. Venlafaxine 37.5mg has had no concession in 2 years but has a 53.2% chance because 6 other venlafaxine packs are on concession now.
- The average pack's chance is 2.8%, so even 10% is a big warning.

## Decisions

Each notebook ends with a decision log explaining the choices we made, such as dropping rows with no BNF code and using the median instead of the average.