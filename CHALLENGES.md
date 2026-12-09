# Known challenges

These are the problems with testing food like code. Each one has a way to keep it manageable.

## Replication is expensive
Every functional test is a full cook from scratch: buy, wash, trim, weigh, cook, wait and eat. Rerunning it to check every change wears you out fast.
- **Change one variable per run,** so every cook answers one question.
- **Use unit tests:** one potato, not a full batch, when testing a single setting such as water or a variety.
- **A real meal is the test.** Only run tests you'd eat anyway; don't cook just to test.
- **Leftovers become the next test,** for example reheat times, instead of a new cook.
- **Full runs only for releases.** A tag needs a full-size batch that has been cooked and eaten.

## Ingredients aren't constant
Potato varieties, sizes, age and storage change the result. A recipe that works with one bag may fail with the next.
- Log the variety or label, the size and where it was bought in each run file.

## Kit differs
Timings are for the Samsung MC28H5015AK at 900 W. Other microwaves, and even other bowls, will differ.
- Readers running it on other kit can report results through issues.

## Eating is subjective
"Cooked" can be measured with a fork; "nice to eat" can't. The first release was cooked correctly but too dry to enjoy.
- Each run records two verdicts: **cooked** (objective) and **eatable** (honest opinion).

## Energy isn't metered yet
The kWh figures are estimates from rated draw and time. A plug-in energy meter would make them real.
