# NHS drug concessions

This project looks at NHS drug price concessions. A concession is when a medicine is hard to get, so the NHS pays pharmacies a higher price than normal for a month. We look at how often this happens, which kinds of medicine it hits most, and how much more the NHS pays.

## Data

The data is the NHS Drug Tariff. One row is one pack of a medicine in one month. It has the normal price and, if the pack was on concession that month, the concession price.

We only use August 2014 to November 2026, because those are the months where concessions are recorded.

For the cost to the NHS we also use the NHSBSA's Prescription Cost Analysis (PCA), which says how much of each medicine was handed out in England each month from January 2021. We join it to the tariff on BNF code.

## Main findings

- Concessions cost the NHS in England about **£306m** extra in the 12 months to September 2026. September 2026 alone was £44m, 3 times September 2025. Our method gives £110m for the 12 months to August 2022, close to OpenPrescribing's £107m ([Pharmaceutical Journal](https://pharmaceutical-journal.com/article/news/extra-cost-of-drug-concessions-reaches-highest-levels-for-more-than-two-years)). £306m is on the low side: since April 2023 the discount comes off the normal price but not the concession price, and counting it that way gives about £341m.
- The number of packs on concession hit a record in 2026.
- Category M packs go on concession far more often than category A or C.
- On a typical concession the NHS pays 1.45 times the normal price. Half of all concessions are between 1.2 and 2.4 times.
- A few are much bigger. The largest was olanzapine 20mg in 2017, which went from £1.55 to £127 (82 times the normal price).

![Extra cost of concessions to the NHS in England each month, January 2021 to September 2026](concession-cost.png)

## Predictions for November 2026

We trained a model to guess which packs will go on concession in the next 3 months. It only looks at packs with no concession in the last 6 months, so it predicts new concessions. In testing (January 2024 to August 2026, retraining each month on only the data known by then), 16.4% of the model's top 50 packs each month went on concession, against 9.4% for picking the packs with the most recent concessions and 2.0% for picking at random. The list is mostly category M packs, but it does better than picking category M packs at random (17.2% against 10.5%), and it beat the simple rule in 26 of 32 months, with 4 ties.

We then retrained it on all the data and used it to score the 3,089 packs in November 2026. The raw scores were too low, as concessions are more common now, so we calibrated them on the last 12 known months. These are the 10 most likely to go on concession by the end of February 2027:

| Pack | Chance | Why |
|---|---|---|
| Venlafaxine 225mg modified-release capsules 28 | 60.4% | category M, 6 other venlafaxine packs on concession now, on concession 7 of the last 24 months |
| Venlafaxine 37.5mg modified-release capsules 28 | 53.2% | category M, 6 other venlafaxine packs on concession now, but no concession in the last 2 years |
| Propranolol 80mg tablets 56 | 45.6% | category M, 4 other propranolol packs on concession now, on concession 8 of the last 24 months |
| Fluoxetine 30mg capsules 30 | 45.3% | category M, 5 other fluoxetine packs on concession now, but no concession in the last 2 years |
| Lamotrigine 100mg dispersible tablets sugar free 56 | 37.6% | category M, 4 other lamotrigine packs on concession now, but no concession in the last 2 years |
| Risperidone 500microgram tablets 20 | 31.6% | category M, 2 other risperidone packs on concession now, on concession 9 of the last 24 months |
| Atorvastatin 10mg tablets 28 | 30.4% | category M, 3 other atorvastatin packs on concession now, but no concession in the last 2 years |
| Gliclazide 30mg modified-release tablets 28 | 30.4% | category M, 3 other gliclazide packs on concession now, but no concession in the last 2 years |
| Amoxicillin 3g oral powder sachets sugar free 2 | 30.2% | 8 other amoxicillin packs on concession now, category A, but no concession in the last 2 years |
| Amoxicillin 500mg/5ml oral suspension sugar free 100ml | 30.2% | 8 other amoxicillin packs on concession now, category A, but no concession in the last 2 years |

- 18 of the top 20 packs are category M, even though only 304 of the 3,089 packs are. The other 2 are amoxicillin (category A), which has 8 other packs on concession now.
- Within category M, the biggest signal is other packs of the same drug already being on concession. Venlafaxine 37.5mg has had no concession in 2 years but has a 53.2% chance because 6 other venlafaxine packs are on concession now.
- The average pack's chance is 2.8%, so even 10% is a big warning.

## Which ones would cost the most

A concession on a rarely used medicine costs very little, but one on a very common medicine can cost millions. So for each pack we work out:

- **cost if conceded**: how much extra the NHS would pay each month if it went on concession (usual price rise × price per tablet × tablets handed out per month)
- **expected cost**: chance × cost if conceded

Sorting by expected cost, the top 50 packs cover £2.6m a month, against £0.9m for the top 50 by chance. Only 12 packs are on both lists.

| Pack | Category | Chance | Cost if conceded (per month) | Expected cost (per month) |
|---|---|---|---|---|
| Omeprazole 20mg gastro-resistant capsules 28 | M | 14.4% | £2.47m | £355k |
| Metformin 500mg tablets 28 | M | 24.1% | £956k | £230k |
| Furosemide 40mg tablets 28 | M | 14.4% | £955k | £137k |
| Valaciclovir 500mg tablets 10 | M | 17.7% | £586k | £104k |
| Amlodipine 5mg tablets 28 | M | 14.4% | £667k | £96k |
| Venlafaxine 225mg modified-release capsules 28 | M | 60.4% | £158k | £96k |
| Lansoprazole 30mg gastro-resistant capsules 28 | M | 24.1% | £394k | £95k |
| Fenofibrate micronised 267mg capsules 28 | M | 25.2% | £343k | £86k |
| Nitrofurantoin 100mg modified-release capsules 14 | M | 14.4% | £571k | £82k |
| Naproxen 500mg gastro-resistant tablets 56 | M | 16.6% | £462k | £77k |

- Venlafaxine 225mg is the most likely concession but only sixth by cost, because much less of it is prescribed.
- Omeprazole 20mg has a lower chance (14%), but about 95 million capsules are handed out a month, so a concession would cost about £2.5m a month.

## Replaying past months

To check the money list works, we went back to every month from January 2024 to June 2026 and made each list at the end of that month, using only the data known by then (the list uses that month's concessions). Then we added up what the concessions each list caught really cost over the next 3 months.

| Top 50 sorted by | Concessions caught | Real extra cost of those concessions |
|---|---|---|
| Chance | 212 | £35m |
| Cost if conceded, ignoring chance | 92 | £98m |
| Expected cost (chance × cost if conceded) | 153 | £143m |
| The 50 biggest category M medicines, no model | 147 | £141m |

All new concessions in those months cost £384m.

- The money list caught 37% of that, against 9% for the chance list. It catches fewer concessions but bigger ones, and won in 19 of the 30 months.
- But the 50 biggest category M medicines, with no model at all, do almost as well (£141m) and beat the money list in 9 of 30 months. So the money list's gain comes mostly from picking big category M medicines, not from the model. Sorting by size across all categories gets only £98m, because category A and C medicines rarely go on concession.
- In November 2025 both lists caught 8 concessions. The chance list's cost £0.5m and the money list's £10.0m, mostly aspirin 75mg dispersible (£6.4m) and fluoxetine 20mg (£1.6m). Aspirin was there because so much of it is used. Its 6.6% chance was the default about half of category M packs got that month.

The 3-month windows overlap, so £143m isn't the cost of one year, but every list is counted the same way.

## Who would use it

The watchlist can be made once a month's concessions are known, and looks up to 3 months ahead. In testing, 40% of the concessions it caught started the next month, 35% the month after and 25% in the third month, so the time to act is often short.

- ICB medicines teams pay for prescribing out of their budgets. The money watchlist shows which concessions would cost them most, like omeprazole 20mg at about £2.5m a month across England, so they can plan how much they're likely to spend each month.
- DHSC and NHS England agree concession prices. They could see which medicines might run short and ask suppliers to make more before the price goes up.
- Pharmacies lose money when they can't buy a medicine at the tariff price. They could stock up on packs near the top of the list while they're still cheap, before they go on concession.

## How to run

Install the libraries (Python 3.11 or newer):

```
pip install -r requirements.txt
```

Then run the notebooks in this order: 

1. clean-data
2. explore-data
3. train-model
4. evaluate-model
5. cost

xgboost-model was an experiment for using an XGBoost model instead of a logistic regression model, which ended up being worse so you dont have to run it.

## Decisions

Each notebook ends with a decision log explaining the choices we made, such as dropping rows with no BNF code and using the median instead of the average.