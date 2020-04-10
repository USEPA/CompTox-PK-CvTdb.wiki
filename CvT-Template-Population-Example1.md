CvTdb is a database of toxicokinetic tissue concentration vs. time (CvT) data extracted from the scientific literature. We are primarily interested in organic compounds, including pharmaceuticals, pesticides, industrial chemicals, and any other chemical likely to be found in commerce or the environment.

PubMed ID’s (PMID) are the way we identify papers – all data and other information are linked together with the PMID’s. You can access PubMed at [https://www.ncbi.nlm.nih.gov/pubmed](https://www.ncbi.nlm.nih.gov/pubmed) 

Populating the template (which is an Excel workbook) can be very difficult and is highly manual due to the heterogeneity in PK articles.  This example using article "Comparative oral and intravenous pharmacokinetics of phlorizin in rats having type 2 diabetes and in normal rats based on phase II metabolism" ([https://doi.org/10.1039/C8FO02242A](https://doi.org/10.1039/C8FO02242A)) with a pmid of 30806398 represents a typical case and, while informative, will not necessarily be reflective of some more complicated extractions.  The pdf and filled in template are available in https://github.com/USEPA/CompTox-PK-CvTdb/blob/master/WikiImages/Example1

The possible papers have been identified through keyword searches – it is always possible that a given paper does not contain CvT data. Therefore, start with Concentration vs. time values – if you can’t get CvT data you don’t care about the meta data on the other tabs We only care about papers that have extractable concentration vs. time data.
Could be multiple series on one graph (different doses, genders, etc.)
Give direct link to 

Three ways to get the data
1. Table in paper
1. Supplemental material
1. Extract from graph in paper ([WebPlotDigitizer](https://automeris.io/WebPlotDigitizer/))

To keep things simple we currently put one template file per article. 

For each paper five linked tables must be filled out: Documents, Subjects, Studies Series, and Conc Time Values

### Documents
Fill in a new copy of xlsx template for each article to facilitate mapping during the load into the database and to reduce possible errors during template creation and parsing.  Therefore, the _Documents_ sheet should only contain a single row of data.  For PMID_30806398, the title was found using the search from the pmid on pubmed ([https://www.ncbi.nlm.nih.gov/pubmed/](https://www.ncbi.nlm.nih.gov/pubmed/)).  This title was used to search Google Scholar ([https://scholar.google.com/](https://scholar.google.com/) which provided a link to the pdf (see Fig 1).  Once a pdf has been sourced, the extraction of the fields is quite straightforward with all information typically occurring on the first page (See Fig 2).

**Fig 1.** Finding a pdf using Google Scholar
[[https://github.com/USEPA/CompTox-PK-CvTdb/blob/master/WikiImages/google_scholar_search.PNG]]


**Fig 2.** _Document_ information in PMID_30806398 highlighted
[[https://github.com/USEPA/CompTox-PK-CvTdb/blob/master/WikiImages/document_info.PNG]]

PMID is sufficient as an id

### Studies
While extraction for _Documents_ is pretty self explanatory, the extraction of _Studies_ is where the complexity begins and requires a pretty thorough understanding of the experiments described in the article.  A study is generally equivalent to a single dosing strategy for a test substance.  If the test substance is different or the dosing regime changes in any way, it is considered a new study.  

In this publication there are 6 different dosing regimes: 3 intravenous doses of PHZ at 5, 10, and 20 mg/kg; and 3 oral gavage doses at 50, 100, and 200 mg/kg.  This content can be found in the paper in the "Methods>Animal experiments" section 2.3 (See Fig 3).  An important note when reading the information is that performs a 10 mg/kg dosing on normal animals is the same study as performing a 10 mg/kg dosing on T2D animals.  It is only the subject that has been changed.

**Fig 3.** _Study_ information in PMID_30806398 highlighted
[[https://github.com/USEPA/CompTox-PK-CvTdb/blob/master/WikiImages/study_info.PNG]]

### Subjects
The animals that are tested are generally pretty simple to describe in the _Subjects_ sheet, unless complex preparation of the animals is done to simulate a disease state.  In this case there are 2 different types of subjects: the normal mice and the T2D mice.  Occasionally, publication provide detailed information on the subjects (particular for human PK trials) in which case the complexity of the subjects can be high.  However, in this case the information contained "Methods>Animals" section 2.2 (see Fig 4) is sufficient to populate the two subject records in the template.

**Fig 4.** _Subject_ information in PMID_30806398 highlighted
[[https://github.com/USEPA/CompTox-PK-CvTdb/blob/master/WikiImages/subject_info.PNG]]

### Series
Series correspond to each line in the PK graph, and it can sometimes be difficult to understand the information that is being presented in that graph. Also, the same information can be presented in more than one figure.  This example has some complexity as the analytical methods are being used to detect (1) parent PHZ (PHZ that exists as PHT in the plasma) (2) total PHZ (parent PHZ + conjugated PHZ) and (3) total PHT (parent PHT + conjugated PHT).  Additionally, some of the graphs have zoomed in panels, meaning the same data is displayed more than once.  In total, 19 distinct series were extracted.  In this case, it was decided to extract the data from the following figures in the paper: Fig 4 (9 series), Fig 6 (2 series), Fig 7 (6 series), and Fig 8 (2 series).  It should be noted that Fig 6 replicates its normal curves from Fig 4 and Figure 8 replicates its T2D curves from Figure 7.

Most of the metadata information from the series come from the figure captions.  The difficulty comes in properly mapping the series to its study and subjects.  This is easier (provided you have enough monitor space) if you open each sheet in its own window using the "View>New Window" capabilities in excel.  That way, the series tab can be viewed at the same time as the study and subject tabs to ensure the id mapping is preserved.

### Conc_Time_Values
Finally, it is time to extract the actual data.  This is the most mundane part of the task.  First each figure containing data is put into a png (in my case using the Windows 10 native "Snipping Tool", though there are many options for getting an image out of the pdf).  Then data was extracted using WebPlotDigitizer (https://automeris.io/WebPlotDigitizer/).

Using Fig 4a from the publication as an example, the extracted image was uploaded into WebPlotDigitizer using File > Load Image.  "2D (X-Y) Plot" was selected as the plot type and then axes were aligned by clicking on the necessary points on the image (see Fig 5) followed by clicking "Complete" on the right side of the interface and inputting the x and y-values for those calibration points. Once calibrated, the web application automatically created a default dataset.  When a dataset is selected in the upper-left portion of the interface, a "Manual Extraction" panel appears on the right side of the interface with "Add Point" selected by default.  This allowed points to be added to the dataset by clicking on them in your image. These points were adjusted to be as close to accurate using the "Adjust Point" function and using the keyboard arrow and viewing the image in the zoomed in window in the top right corner of the interface.  Once all data points for a single series were clicked and adjusted, the data was exported by using the "View Data" button on the left side of the interface and then copying/pasting into the _ConcTimeValues_ sheet in the template.  The appropriate series id was added to that extracted dataset.  Since multiple series were available in Fig 4a, after copying the data into the template, the data was cleared the next series was extracted.  Then this was repeated for each figure that contained extractable data.  

**Fig 6.** _ConcTimeValue_ information being extracted using WebPlotDigitizer
[[https://github.com/USEPA/CompTox-PK-CvTdb/blob/master/WikiImages/axis_alignment.PNG]]
