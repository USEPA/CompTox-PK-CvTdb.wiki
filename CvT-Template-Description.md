Extracting data from another source and putting it in the template is complex in that the meta-data collection for the experiment often requires a rather deep understanding of in vivo PK experiments.  Contained in this page is a description of templates that are available.

## CvT xlsx Template Description
Two template files exist for CvT data organization.  One template tailored to extraction of data from articles is located 
[here](https://github.com/USEPA/CompTox-PK-CvTdb/blob/master/CvT_data_template_articles.xlsx).  This excel file contains a sheet corresponding to each table contained in the database.  The sheets in the order that is typically appropriate for population are as follows:

1. Documents
2. Studies
3. Subjects
4. Series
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
The _Subjects_ sheet is intended for storing information on the animals used in the experiments.  Generally the information for animals is at the group level, but in some cases information is provided at for each individual.  Subjects should be stored at the level provided in the article.  The columns are

* id - a field which should have a unique integer that will allow you to refer back to this subject (or group of subjects) from other sheets
* species - the species of the subject(s) (e.g. "dog", "rabbit", or "rat")
* subtype - addition type information related to the species (e.g. "beagle", "F344", or "Sprague Dawley")
* sex - (Male, Female)
* age - often the age is specified using an age and should be recorded (e.g. "120 days, "4 weeks", or "19-28 yo")
* age_category - occasionally the age is only noted based on life-stage (e.g. "adult" or "child")
* height - the height or length of the subject
* weight - the weight of the subject
* curator_comment - there are many things that cannot be captured about the subjects in the other columns and anything the curator thinks may be important about the animals being tested that is not captured should be written in this field

### Series
The _Series_ sheet is where additional information for a single CvT line in a figure are stored.  Generally, there is a single series for a study/subject pairing, but sometimes measurements are taken in multiple tissues or multiple analytes are investigated.  The columns are

* id - a field which should have a unique integer that will allow you to refer back to this series from other sheets 
* analyte_name - the name of the chemical having its concentration measured and reported in the series
* figure_name - the name/number of the figure in the article (e.g. "Fig 3A")
* figure_series_identifier - there are often multiple series in a single figure and information to tell which series when looking at the figure should be stored (e.g. "squares" or "triangles")
* time_units - the time unit in the figure
* conc_units - the concentration units in the figure
* loq - when using analytical chemistry, there is a limit of quantitation: the concentration which is the lower limit the analytical method can accurately estimated.
* loq_units - the units for the limit of quantification
* anaytical_method_detail - additional details on the analytical method can be noted here
* radiolabeled - a true/false field for whether radiolabel was used to estimate the concentration rather than analytical chemistry
* fk_study_id - an integer that refers back to a row (as identified by the id column) in the _Study_ sheet describing the study performed to generate the data
* fk_subject_id - an integer that refers back to a row (as identified by the id column) in the _Subjects_ sheet describing the animals tested
* n_subjects_in_series - the number of subject used to generate the data displayed in the series
* conc_medium - the tissue or medium for which the concentration was measured (e.g. "plasma", "brain", or "urine")
* curator_comment - there are many things that cannot be captured about the series in the other columns and anything the curator thinks may be important about series that is not captured should be written in this field

### Conc_Time_Values
Finally we have reached the sheet where concentration-time value pairs for a series are stored.  The columns are

* fk_series_id - an integer that refers back to a row (as identified by the id column) in the _Series_ sheet describing the series information
* time - a time value (no units)
* conc - a concentration value (no units)
* conc_sd - a standard deviation for the concentration value
* conc_lower_bound - a lower bound for the concentration value
* conc_upper_bound - an upper bound for the concentration value

