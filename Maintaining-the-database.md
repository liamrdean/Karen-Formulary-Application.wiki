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
A database is just an organized storage of data, in the context of the Karen Medical Formulary, the database can be found at 
app/src/main/assets/NAME.csv
it is in the csv (comma separated values) format, which is a simple format.

### _How can I edit .csv files?_
While technically due to the simplicity of csv you can edit it in *any* program that edits text, there are formatting issues that can happen with manually editing the csv, so you should use spreadsheet software.

We recommend using [Google Sheets](https://www.google.com/sheets/about/) as it allows you to directly import and export the database in the csv format we use with a few clicks.

### _How to add a drug to the database?_
Start by opening the csv in a spreadsheet editor. Add a row anywhere under the first two. The first two must remain at the top as they indicate what section each column represents and how to display the text in each section. 
In the new row you created, fill in the information according to the columns at the top. The medication name should be in MEDICATION, the english description information should be in DESCRIPTION_EN, the karen description should be in DESCRIPTION_KA, etc. The karen should show up as karen in the database. If you are adding something that is written in new karen, change it into Unicode before adding it to the database. Here are some tips and notes about that: [Karen Text](https://github.com/liamrdean/Karen-Formulary-Application/wiki/karen-text)

The medication must have a name, but that is the only field that must be filled in for the medication to show up in the app.

Any changes you make won't automatically update in the app. To do that, you need to add the csv back into the code base, make a new release, and send out an update. 

### _How to add another section in the dropdown menu?_

In the case you want to add a special drop-down menu for a specific drug, start by opening the csv in a spreadsheet editor. In the top row, at the very end, add a new column. In that new column in that same row, add the title of your section, The title should be in all caps with no spaces, then a _ and EN for english and KA for karen. You will need to add two columns with the same name but different languages to have an english version and a karen version of a section. If there is a section in one language but not the other, it will show up regardless of the toggle’s postion. 

Here are some examples of proper header names:

Valid Examples: 
|DOCTOR_KA|
|DOCTOR_EN|

Invalid examples:
|doctor|
|DOCTOR _EN|
|DOC_TOR_EN|

You also need a display name for the section, put this in the next row down. 
Once you have your column set up directly, add the information you want to add to the corresponding drug(s) rows. 

Any changes you make won't automatically update in the app. To do that, you need to add the csv back into the code base, make a new release, and send out an update. 