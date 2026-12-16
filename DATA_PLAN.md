# Data Plan

## Identifiers
**Prompt:** What one ID links every record of a sample, and where is the crosswalk?

**Status:** Decided 

**Answer, exact question, or reason:** Cross walk sheets have been created to match batch numbers to test specimen numbers

**Where recorded, or who/what would settle it:** ids.csv, raw/CT-scan-sheet.csv, raw/batch-notes.txt

**Lead (Open only):** N/A


## Storage
**Prompt:** Where is the canonical data store, who controls access, and when was a restore last tested?

**Status:** Decided

**Answer, exact question, or reason:** Data to be stored in the university share drive. Files will be backed up to secondary storage location comprised of physical external hard drives and stored at the students desk. Data will be backed up from the desk top to both the university share drive and the secondary storage hard drives weekly. 

**Where recorded, or who/what would settle it:** This Repository's README.md file. 

**Lead (Open only):** N/A


## Continuity
**Prompt:** If you left tomorrow, who could find and open your data, and what would they fail to find?

**Status:** Open

**Answer, exact question, or reason:** Does a new student need to be assigned the ownership of this data? Where in the group share drive can this data be stored. 

**Where recorded, or who/what would settle it:** This Repository's README.md file. (susmat-dossier-Chris-P-13/README.md)

**Lead (Open only):** A discussion with the advisor is needed in order to determine to whom in the group the responsibility of the managing former student's old collected data.


## Provenance
**Prompt:** For your most important result, can you trace it back to raw data and methods? Where is the record?

**Status:** Decided

**Answer, exact question, or reason:** Raw data stored in excel files stored in the canonical data storage location. ids.csv lists meaning of the unit abbreviation used in the raw data files.

**Where recorded, or who/what would settle it:** susmat-dossier-Chris-P-13/raw/PC-tensile-raw.csv 

**Lead (Open only):**


## Meaning
**Prompt:** Could a stranger interpret every column, unit, and missing value without asking you?

**Status:** Decided

**Answer, exact question, or reason:** ids.csv lists meaning of the unit abbreviation used in the raw data files.

**Where recorded, or who/what would settle it:** susmat-dossier-Chris-P-13/ids.csv

**Lead (Open only):**


## Quality
**Prompt:** What validation check runs before data are used, and where are corrections logged?

**Status:** Decided

**Answer, exact question, or reason:** Data manually inspected for irregularities. These irregularities are tracked in the validation log file.

**Where recorded, or who/what would settle it:** susmat-dossier-Chris-P-13/validation-log.md

**Lead (Open only):**


## Sharing
**Prompt:** What will be shared publicly at publication, under what license, and what must stay restricted?

**Status:** Open

**Answer, exact question, or reason:** Does the sponsor agreement allow public release of the CT stacks at publication?

**Where recorded, or who/what would settle it:** The sponsor agreement and the research office.

**Lead (Open only):** The agreement has a publication-review clause, so derived porosity tables may be allowed even if the raw stacks are not.


## Riskiest open question

### The question
**Continuity:** Does a new student need to be assigned the ownership of this data? Where in the group share drive can this data be stored. There is a potential loss of Access controls in the event that I leave and data is not transferred to share drive that other students and/or my adviser has access to or if my student account and its stored data is terminated after I leave.

### Following it further
Data is already to be stored in physical hard drives in order to ensure redundancy, but in the event of pending loss of the canonical storage data will need to be transferred to a new canonical storage location. 

**Solution 1 (Preferred):** Move data to another university operated share drive owned by the group rather than an individual student

**Solution 2:** Use an outside cloud/share drive storage pending public access requirements.
