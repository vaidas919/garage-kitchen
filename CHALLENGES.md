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

## Taste versus defects
Taste isn't random. There's a broadly accepted median, and the outliers usually have explanations: cultures shaped by an oversupply of something, such as spice, or by a shortage that forced them to adapt. Given the resources, people across the world tend to reach for the same well-developed dishes. So taste is judged against that median, and any outlier is explained by its context (culture, availability, budget) rather than accepted as "just preference". Texture defects are simpler: dry, raw, mushy, burnt or soggy food is unpleasant for anyone, and those are bugs.
- Each run records **cooked** (fork test), **defects** (dry, raw, mushy and so on, each a bug to fix) and **taste** (judged against the median, with context for any outlier).
- The first release was cooked correctly but dry. That's a defect, not a matter of taste.

## The microwave in real life
Microwave cooking looks quick on paper. In a real kitchen, a glass bowl inside a 28 L box adds friction that the programme times don't show:
- **Getting it out is awkward.** The bowl is heavy, too hot to touch, and boxed in by the cavity.
- **The lid drips.** Lifting it lets condensation run off wherever it tips. Leaving it inside the cavity to avoid that just moves the mess into the oven.
- **Heat-up and cool-down add time.** The glass holds heat long after cooking stops, which pushes back time to table.
- **No pouring off.** You can't tip the water out the way you can from a metal pan with a handle.
- Being weighed against the hob for grains and pulses: a pan with a handle can be drained, served straight from, and doesn't need to cool before you can hold it.

## Energy isn't metered yet
The kWh figures are estimates from rated draw and time. A plug-in energy meter would make them real.
