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

## Decisions

Each notebook ends with a decision log explaining the choices we made, such as dropping rows with no BNF code and using the median instead of the average.