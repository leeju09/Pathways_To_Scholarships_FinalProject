# Pathways to Scholarships: Data driven study of scholarships for Middle and High school students

Author: Julia Lee

Course: DSCI 2001-51 Data Science I

Project: Pathways to Scholarships

---

## Project Overview

This repository contains the complete data analysis, visualizations, and final reporting artifacts for a study of scholarships available to middle and high school students across the United States.

I combined three data sources into a single master dataset of 427 unique scholarships:

267 from Metro State University

137 from classmates' collected data

23 from my own research

After cleaning and deduplicating, I generated 8 visualizations using matplotlib, seaborn, and plotly to answer 25 research questions about scholarship geography, award amounts, grade levels, eligibility requirements, deadlines, and provider types.

---
## Key Findings

- Typical award: Median $3,000**, mean **$9,546 (pulled up by a few very large awards).

- Concentration: 49.8% of awards fall between $1,000 and $4,999; 24.2% are $10,000+.

- Geography: 64.9% are state/local; 32.1% are national. Top states by count: Tennessee (25), Minnesota (25), California (21).

- Deadlines: March is the peak with 27 deadlines; January has 20, February 14, April 12.

- Grade levels: 84.5% target high school students; only 8 rows are explicitly middle-school-eligible.

- Eligibility: 22.7% require an essay; 19.0% require a recommendation.

- Provider mix: foundation/nonprofit dominates at 38.4% (164 rows).

- STEM: Highest median award at **$3,750** (compared to Arts $2,000, Business $1,000).

---
## Methods

- Data Loading: Loaded all 49 columns from the Master sheet of Lee_Julia_data.xlsx to preserve pre-cleaned helper columns (award_max_num, deadline_dt, _clean flags).

- Cleaning: Dropped QA artifact rows, standardized the geography flag, promoted _clean columns to standard names, lowercased provider types (merging foundation variants into one category of 164), and used the pre-parsed numeric award and date columns.

- Deduplication: Verified 0 duplicates using lowercased scholarship name + URL domain matching.

- Visualization: Created 8 charts (5 matplotlib, 1 seaborn, 2 plotly) saved as PNGs.

- Analysis: Answered all 25 research questions (exceeds the ≥16 requirement) in a single output cell.

- Export: Saved the final workbook with Master, Merge_Log, and QA_Dropped sheets and downloaded all figures.

---
## Data Limitations

- Incomplete listings: Award amount is populated for only 50% of rows and deadline for 24%.

- Changing deadlines: Scholarship cycles shift annually; verification dates were recorded, but deadlines may change.

- Duplicated listings: Zero exact duplicates remain, but fuzzy duplicates across aggregator sites may still exist.

- Account-based searches: Some platforms (e.g., Bold.org, Scholarship America) require account creation to view full details.

- Other gaps: Financial need shows 0% "yes" (data-labeling issue), renewable is 94% NaN, 65 rows have unknown grade level, 13 have unknown geography, and 25 have no provider type.

---
## Recommendations

- Students: Target the January–April deadline window, prepare one reusable essay and two recommendation letters, prioritize renewable and state last-dollar programs, start in sophomore/junior year, and consider STEM fields (highest median award at $3,750).

- Parents: Verify FAFSA and your specific state grant deadlines (e.g., California's CADAA, New York's TAP), treat "national" labels skeptically (65% are state or local), and verify need-based eligibility directly with providers.

- Counselors: Maintain local-award lists (Dollars for Scholars, community foundations), flag "Unknown" eligibility fields for verification, and build early awareness of the 8 middle-school options.

- Educators: Encourage early exposure through programs like Jack Kent Cooke and Scholastic, note the under-supply of trade/vocational awards relative to STEM, and use this dataset as a teaching artifact for data cleaning and visualization.

