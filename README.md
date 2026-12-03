# hai-research-qa-and-validation
 Research Access Intelligence Intern Lead's files
AYC Project A brings together four public data sources so that Data Science can build one picture of healthcare facilities, community health estimates, shortage designations and census geography for three California counties: L.A., Orange and Riverside.
The Research Intelligence Team does the documentation and validation work that has to be finished before the data is joined: checking each source, recording where it came from, listing what is still open, and handing a clean description to Data Science. Data Science downloads, checks and joins the data. 
Sources
CDPH Licensed and Certified Healthcare Facility Listing
Publisher
California Department of Public Health (data.ca.gov)
What we use
14,921 rows by 59 columns; 7,997 records in the three counties (LA 6,468, Orange 930, Riverside 599)
Notes
The retrieval date and the DATA_DATE inside the file are not yet reconciled. Record key is FACID.

CDC PLACES (2025 release)
CDC (data.cdc.gov)
40 modeled measures at county, place, tract and ZCTA level
Datasets: county i46a-9kgh (wide) and swc5-untb (long); place vgc8-iyc4 (wide) and eav7-hnsx (long); tract cwsq-ngmh (long); ZCTA qnzd-25i4 (long). The team decided on 2026-12-01 to use the long format at every level and to keep 3,144 counties.

HRSA shortage areas and health center sites
HRSA (data.hrsa.gov)
Primary care, dental and mental health shortage areas (HPSA), MUA/P, and the health center sites file
Scope is proposed, not confirmed. Shortage areas are polygons with no county or tract code, so they need a spatial overlay.

Census TIGER/Line
U.S. Census Bureau
tl_2026_06_tract.zip, retrieved 2026-11-13: 9,129 tracts, 58 counties, NAD83, 2020-based per the Census series description
Full TIGER/Line is used for assignment; cartographic files are for display only.

Files include source verification report, documentation and citation standards, master dataset registry, pre-submission dataset checklist, potential integration issues, validation checklists, cross-dataset consistency and compatibility report, research-to-technical handoff package, research QA checklist and findings, dataset validation status report, issue log tracker, and weekly progress reports.

The weekly procedure

1. Read the live Issue Log Tracker and note any status or evidence changes.
2. Update the Master Dataset Registry (cells and a Change Log entry for every change).
3. Update the Research QA Checklist and Findings, closing an item only when the evidence has been seen or the check reproduced. Anything told to us by another department stays Reported by [name].
4. Update the Handoff Package, Cross-Dataset Report, Validation Status Report and progress report so their numbers match the registry.
5. Check the work: counts against their sources, and open each document to confirm it renders.
