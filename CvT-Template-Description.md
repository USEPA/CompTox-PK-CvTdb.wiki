Extracting data from another source and putting it in the template is complex in that the meta-data collection for the experiment often requires a rather deep understanding of in vivo PK experiments.  Contained in this page is a description of how we have used the template and examples of data extraction.

## CvT xlsx Template Description
The CvT template file located [here](https://github.com/USEPA/CompTox-PK-CvTdb/blob/master/CvT_data_template.xlsx) is an excel file containing a sheet corresponding to each table contained in the database.  The sheets in the order that is typically appropriate for population are as follows:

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
* fk_extraction_document_id - an integer that refers back to a row in the _Documents_ sheet describing the article that this study is documented in