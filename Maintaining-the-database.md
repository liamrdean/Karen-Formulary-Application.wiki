# Drafts
First row is internal name of columns, columns ending with _KA and _EN have a languaged specified, means that column is for Karen or English respectively.

Second row is display name of columns, this is what is seen in the application.

# IMPORTANT
The top left of the csv *must always be*:

| MEDICATION | DOSAGE_EN |DOSAGE_KA | DESCRIPTION_EN | DESCRIPTION_KA |
| - | - | - | - | - |
| Medication | Dosage | Dosage| Description | Description |

**If the top left of the csv does not match, the app ***will*** break**. 
Other than that you can put anything in any column.

# Questions and answers
### _What is a database?_
A database is just a organized storage of data, in the context of the Karen Medical Formulary, the database can be found at 
app/src/main/assets/NAME.csv
it is in the csv (comma separated values) format, which is a simple format.

### _How can I edit .csv files?_
While technically due to the simpicity of csv you can edit it in *any* program that edit text, there are formating issues that can happen with manually editing the csv, so you should use a spreadsheet software.

We recommend using [Google Sheets](https://www.google.com/sheets/about/) as it allows you to directly import and export the database in the csv format we use with a few clicks.

