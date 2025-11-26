WhiteRabbit takes some tables in a defined format and outputs a "Scan report".
The scan report is metadata; it describes the possible values of fields in the original tables.

## Output (scan report)

## Inputs
### Table format
WhiteRabbit requires one table to describe the people, and other tables to describe what needs to be mapped to the other OMOP tables.

#### Demographics table
Required columns:
- ID for each person
- Sex at birth
- Date of birth

This table is internally referred to as Demographics, but can be called whatever you want as long as you tell WhiteRabbit.
Sex at birth and date of birth can be dummies and filled in later.
As long as the IDs are reflected in the other tables, they aren't important for mapping.

#### Other tables
Required columns:
- *person_id*: An ID that can be found in the Demographics table



### Data sources
WhiteRabbit can use files or a database connection.
The datasets it reads from can be large, and require storage in a database, but the scan report that gets pulled out can be much smaller, as it only records the numbers of people with some attribute.

- **CSV files**
- **Databases**
  - *PostgreSQL*
  - *Trino*


## Requirements for TRExt
As far as I know, CogStack defaults to having the annotations saved in an OpenSearch database.
WhiteRabbit doesn't support OpenSearch directly.

### Example [WIP]
For the hackathon, Yamiko provided two csvs of output from CogStack tools:

**docs**
- row_id
- subject_id
- hadm_id
- seq_num
- icd9_code
- row_id.1
- subject_id.1
- hadm_id.1
- chartdate
- charttime
- storetime
- category
- descripton
- cgid
- iserror
- text


**annotations**
- document_id
- patient_id
- cui
- pretty_name
- source_value
- detected_name
- temporality
- meta_confidence
- start
- end
- accuracy
- type


I wrote a script to put that in a WhiteRabbit-compatible format.

1. Read in the tables
2. Make demographics
  i. Collect unique annotations.patient_id
  ii. Generate random genders for each
  iii. Generate random DOB for each
  iv. Save demographics to a csv
3. Add dates to the annotations
  i. join annotations with docs on document_id == row_id.1
  ii. Select patient_id, document_id, cui, source_value, chartdate
  iii. save to a csv

This meant we had two tables:
**demographics**
- patient_id (unique, from annotations)
- gender (dummy)
- date_of_birth (dummy)

**annotations**
- patient_id
- document_id
- cui (note: UMLS code, doesn't line up with SNOMED)
- source_value
- chartdate

This could be loaded into WhiteRabbit and generated a valid scan report.
The major shortcoming here is obviously that this reads from a csv.
The other shortcomings are that it would be great to read the SNOMED code in so automatic mapping could happen in Carrot.
The basic flow will be the same - get some view on the data that produces tables with those fields.