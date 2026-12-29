# Louisiana Hospital Scorecard: Which hospitals need a closer look?

## The business problem
A health insurer's network team needs to know which Louisiana hospitals
to review and how the state compares with the nation.

## Key findings
- Louisiana ranks 45th of 51 states and territories on my overall score.
- Mortality is the largest gap: -0.047 vs. 0.028 nationally.
- Rural Louisiana hospitals scored -0.053 vs. 0.036 for urban ones (only 5 are rural).

## My recommendation
Review Glenwood Regional, Opelousas General, North Oaks, and Thibodaux
Regional first. These are flags for follow-up, not proof of poor care.

## How I did it
I used Python and pandas to score acute care hospitals on mortality, safety,
and readmissions, then joined USDA and AHRQ data. See `notebooks/` for the
code, `data/` for sources, and the memo PDF for limitations.

## What I'd do next
Look at the specific measures behind each flag and add patient experience data.
