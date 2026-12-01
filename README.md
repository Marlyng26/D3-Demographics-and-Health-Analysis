# Health and demographics across U.S. states

Florida and Texas had similar poverty rates in this 2014 dataset, 16.5% and 17.2%. The shares without health coverage were farther apart, 17.6% in Florida and 24.9% in Texas. The scatterplot lets you follow up on comparisons like that across all 50 states and the District of Columbia.

Select poverty, median age, or median household income on the horizontal axis. On the vertical axis, choose lack of health coverage, smoking, or obesity. Hover over a state abbreviation to read its values. Each point summarizes a state or district, so the chart describes differences between places.

## Open the chart

From the repository root, run `python -m http.server 8000 --directory StarterCode` and visit `http://localhost:8000/`. The page loads its [data](StarterCode/assets/data/data.csv) over HTTP. The [D3 code](StarterCode/assets/js/app.js) handles the axis changes, labels, and tooltips.
