## 2026-12-01 | Data validation: Christian-PC-tensile-cleaned.csv

**What was wrong:** Specimen PC-B03-S01's UTS value was recorded as 1620 when all other similarly recorded values were on the order of 1.6, 
this is an incorrect reading if the MPa unit convention is used; 
it was was discovered that the reading was exported with units of kPa rather than MPa.

**What I did:** Shifted the result by 3 orders of magnitude, reducing value from 1620 to 1.62; 
updated known_issues field in the data dictionary

**Result:** Value now reads: 1.62

## 2026-12-01 | Data validation: Christian-PC-tensile-cleaned.csv

**What was wrong:** Values for PC-B01-S01 and PC-B03-S01 were blank

**What I did:** Replaced blank values with "-" to indicate that there is a known null reading/missing data and not an error.

**Result:** Values for PC-B01-S01 and PC-B03-S01 now read: -
