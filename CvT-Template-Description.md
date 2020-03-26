Extracting data from another source and putting it in the template is complex in that the meta-data collection for the experiment often requires a rather deep understanding of in vivo PK experiments.  Contained in this page is a description of templates that are available.

## CvT xlsx Template Description
Two template files exist for CvT data organization.  One template tailored to extraction of data from articles is located 
[here](https://github.com/USEPA/CompTox-PK-CvTdb/blob/master/CvT_data_template_articles.xlsx).  This excel file contains a sheet corresponding to each table contained in the database.  The sheets in the order that is typically appropriate for population are as follows:

1. Documents
2. Studies
3. Series
4. Subjects
5. Conc_Time_Values

An important part of the template is the "id" fields.  The "id" fields are important for creating linkages between the sheets.  In the database they are auto populated, but while using the template, a user must define and ensure that the ids refer back to the appropriate information.

### Documents
The _Documents_ sheet is intended for documenting information associated with the article from which the data is being extracted.  The information collected is much as would be expected.  The columns are

* id - a field which should have a unique integer that will allow you to refer back to the document from other sheets
* pmid - the pubmed id for the article
* doi - the url for the resolving the digital object identifier (doi) for the publication (e.g. "https://doi.org/10.1039/C8FO02242A")
* first author - the name of the first author of the article in "Firstname MI. Lastname" format (e.g. "Zhanguo Wang")
* year - the publication year for the article
* title - the title of the publication

### Studies
The _Studies_ sheet is intended for storing information on a set of conditions in a PK experiment.  Often a single experiment will have several sets of conditions and a single article may have multiple experiments described.  The columns are

* id - a field which should have a unique integer that will allow you to refer back to this study from other sheets
* fk_extraction_document_id - an integer that refers back to a row (as identified by the id column) in the _Documents_ sheet describing the article in which this study is documented
* test_substance_name - the name used in the article for the substance being dosed to the animal
* dose_level - the quantitative value for the dose being used to treat the animal
* dose_level_unit - the unit for the dose being used to treat the animal (e.g. "mg/kg" or "ppm")
* adminstration_route - the route by which the dose was administered (e.g. "iv", "oral", or "gavage")
* dose_duration - length of time over which the dose was given (mostly reported for inhalation and dermal studies)
* dose_frequency - the time between dosing
* dose_vehicle - doses are often dissolved in a solution or put into animal feed.  This field is where information on that can be noted
* dose_volume - when a dose is dissolved the volume of the solution used for dosing is provided and should be captured in this field
* fasting_period - the length of time an animal is fasted prior to dosing.  Fasting can have a big effect on the absorption of oral doses so should be reported in this field.
* curator_comment - there are many things that cannot be captured about the experiment in the other columns and anything the curator thinks may be important about the experiment that is not captured should be written in this field

### Subjects
The _Subjects_ sheet is intended for storing information on the animals used in the experiments.  Sometimes the information for the animals is 