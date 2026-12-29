# Implementation Gap Observatory

Which Moroccan laws still wait for the implementing texts (decrees, orders) that make them applicable, for how long, and whether the situation is improving.

## Run

- Data source: `https://api.journal.openmoroccangovernment.site` (read-only)
- As of: unavailable (the latest date observed in the corpus, not wall-clock)
- Resolved citation edges: 0 loaded (api total n/a); n/a unresolved edges excluded
- Laws cited (resolved targets): 0, 0 dated; 0 with an implementing citation; 0 still waiting candidates

> **Data source unavailable.** The corpus api could not be reached; the tables below are empty and this run makes no claim about Moroccan law.

## Headline

No law in this run is both uncited by an implementing act and at least 3 years old. That is not evidence that none waits: the resolved citation graph is thin, and a law that no act cites at all never enters it.

## Delay by decade of the law

No dated law in this run.

The within-3y share is a cohort measure: it only counts laws already at least three years old at the as-of date, so it is not biased by laws that are simply too young to have been cited. The median delay is not cohort-corrected and is subject to survivorship: a law only enters it once some act cites it.

## Delay by type of the first implementing act

No law has a dated implementing citation in this run.

## Oldest waiting laws

None in this run. That is not evidence that no Moroccan law waits: it only means no law in the resolved citation graph is both uncited by an implementing act and older than 3 years.

## Is it improving?

Not answerable in this run: too few dated laws per decade to compare cohorts. The corpus' citation graph is still sparse, so no direction is claimed.

## Data availability

- /refs: stopped after 0 records (URLError: <urlopen error timed out> for https://api.journal.openmoroccangovernment.site/refs?filter%5Bresolved%5D=true&page%5Bsize%5D=100)

Entries were joined per act id (not by paginating all 200k+ index entries); issue dates were fetched only as a fallback when an entry had no date.

## Limits

- A citation is not proof of implementation, and the absence of a citation is not proof of absence. An act may implement a law without citing it, and an act may cite a law without implementing it.
- Only resolved edges are studied. Edges naming a work the corpus has not resolved are excluded (their api total is in summary.csv). A law that no act cites at all never appears in the graph, so the waiting list can only contain laws that are cited by something -- and the true number of waiting laws is therefore at least as large as the list, not equal to it.
- The corpus pipeline is still running: data may be partial now and grow between runs. Never read meta.total as final.
- Law identity is grouped by cited docType and normalized number, as the naming convention spells it; one law republished in several acts is one row, and two different works sharing a number would merge.
- The law's own date is the earliest date seen among its resolved target acts (index entry date, href date, issue date fallback). An inaccurate index date propagates into every delay.
- Implementing acts are identified by the citing index entry's French type (décret, arrêté, dahir, décision). A dahir can promulgate rather than implement, and an arrêté can be routine; the type alone cannot tell.
- Arabic and French editions are separate stored acts, so the same implementing text can be counted twice; act ids are kept as the unit of citation and no cross-language deduplication is attempted.
- Delays measure the first citation, not entry into force, and p90 on a handful of laws is unstable.
- The as-of date is derived from the latest date observed in the corpus, not from today's clock; a stale corpus makes waiting laws look younger.
