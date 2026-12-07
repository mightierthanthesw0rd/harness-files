# Prompt examples: rigid rules vs guided reasoning

The same task written two ways: an AI reads a commercial property insurance workbook (a statement of values, or SOV) and extracts one record per insured location. In these workbooks a location takes either one row or two (for example a second address line on the row below), and the parser has to tell which.

## (a) Rigid rules: don't write prompts like this

> Parse the SOV. Follow these rules exactly.
> 1. Each row is one location. Never merge rows.
> 2. A row without a Location ID is not a location.
> 3. If the Total Insured Value is blank, skip the row.
> 4. Never infer values; only extract what is written.
> 5. If the first cell is blank, the row continues the one above.

Each rule is well meant, and each breaks on a real workbook:
- Rule 1 forbids exactly the two-row case the parser has to handle.
- Rule 2 drops every location when the workbook has no ID column.
- Rule 3 silently drops a real building whose values are "TBD", leaving it uninsured.
- Rule 4 is ambiguous: a careful model may decide that joining "Suite 200" to the address above counts as inferring, and refuse to do it.
- Rule 5 misfires when the first column is a region grouping that is often blank.

## (b) Guided reasoning: write prompts like this

> You're extracting insured locations from a commercial property statement of values: a hand-made Excel list of the properties a company wants insured. Each location has an address, construction and occupancy details, insured values, and often an ID and notes.
>
> The count matters most. A missed location is uninsured, and one split in two is double-counted.
>
> Most locations take one row, but people often spill one onto a second row: a suite number, a city/state/ZIP line, or a note that wraps. The sheets also hold section headers, subtotals and blank rows, which aren't locations. For each row, ask: does this describe a different property, or more of the one above? A new property has an identity of its own (its own address or values); a continuation has little of its own and reads as the rest of the row above.
>
> Close calls:
> - "Suite 200" alone, under a full address → part of the location above.
> - "Building B" with its own values, at the same street address → a separate location.
> - A new address with values marked "TBD" → a separate location; flag the missing values.
> - A "Total" row → not a location, but your values should add up to it.
>
> If you're unsure, make your best call and flag it. For each location, list the rows it came from so a reviewer can check.

Why (b) works better: it explains the goal (the count) and the question to ask of each row, and it shows the boundaries with examples. The parser can then handle layouts neither prompt foresaw. Rules like those in (a) can't.
