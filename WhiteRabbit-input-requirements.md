[WhiteRabbit](https://ohdsi.github.io/WhiteRabbit/WhiteRabbit.html) takes some tables in a defined format and outputs a "Scan report".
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

- **Files**
  - CSV
  - SAS files
- **Databases**
  - *Trino*
  - MySQL
  - SQL Server
  - Oracle
  - PostgreSQL
  - Microsoft Access
  - Amazon RedShift
  - PDW
  - Teradata
  - Google BigQuery
  - Azure
  - Snowflake
  - Databricks


## Requirements for TRExt
As far as I know, CogStack defaults to having the annotations saved in an OpenSearch database.
WhiteRabbit doesn't support OpenSearch directly, so we need to do something else.

### Possibilities
#### Query the OpenSearch index to get the right data out

This feels the simplest to me, but I think it might have problems.
This would write big CSVs for the annotations.
These might be massive when we have many annotations x many patients.

#### Connect OpenSearch to WhiteRabbit

So I don't know how to do this, but WhiteRabbit uses the Java Database Connectivity (JDBC) driver to connect, and there's a JDBC driver for OpenSearch, so maybe they can be plugged into one another.
I don't know Java, though, and we don't want to build something we don't have to.

#### Mimic WhiteRabbit output

The ScanReport format is just an .xlsx spreadsheet.
It has a Field Overview sheet with the tables and fields in those tables described, then a sheet for each table.
The table sheets have pairs of columns for each field and a frequency value for that field.

That's all Carrot-mapper needs to make mappings.
I thought it would be a nice idea to have the OpenSearch integration just generate a scan report, which would probably be just as easy as getting it to make the tables we want.
Then I remembered that we also want to actually use the mappings in carrot-transform, which supports CSVs and SQLAlchemy tables, so we will need to get the tables anyway.

### Solution
As both WhiteRabbit and carrot-transform need the tables, we need to either:

- Emit CSVs
- Load the annotations into a database
  - carrot-transform's database integration is experimental

With either option, we need to choose when to do it

- Run normal CogStack pipeline, then get the data out
- Use the NiFi data flow to put the data into tables instead

The first option is probably easier to do once, but the second will be best in the long run.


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
    - Collect unique annotations.patient_id
    - Generate random genders for each
    - Generate random DOB for each
    - Save demographics to a csv
3. Add dates to the annotations
    - join annotations with docs on document_id == row_id.1
    - Select patient_id, document_id, cui, source_value, chartdate
    - save to a csv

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