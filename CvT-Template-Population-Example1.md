Populating the template can be very difficult and is highly manual due to the heterogeneity in PK articles.  This example using article "Comparative oral and intravenous pharmacokinetics of phlorizin in rats having type 2 diabetes and in normal rats based on phase II metabolism" ([https://doi.org/10.1039/C8FO02242A](https://doi.org/10.1039/C8FO02242A)) with a pmid of 30806398 represents a typical case and, while informative, will not necessarily be reflective of some more complicated extractions.

### Documents
For manual curation, we recommend populating a new xlsx template for each article to facilitate mapping during the load into the database and to reduce possible errors during template creation and parsing.  Therefore, the _Documents_ sheet should only contain a single row of data.  For PMID_30806398, the title was found using the search from the pmid on pubmed ([https://www.ncbi.nlm.nih.gov/pubmed/](https://www.ncbi.nlm.nih.gov/pubmed/)).  This title was used to search Google Scholar ([https://scholar.google.com/](https://scholar.google.com/) which provided a link to the pdf (see Fig 1).  Once a pdf has been sourced, the extraction of the fields is quite straightforward with all information typically occurring on the first page (See Fig 2).

**Fig 1.** Finding a pdf using Google Scholar
[[https://github.com/USEPA/CompTox-PK-CvTdb/blob/master/WikiImages/google_scholar_search.PNG]]


**Fig 2.** _Document_ information in PMID_30806398 highlighted
[[https://github.com/USEPA/CompTox-PK-CvTdb/blob/master/WikiImages/document_info.PNG]]


### Studies
While extraction for _Documents_ is pretty self explanatory, the extraction of _Studies_ is where the complexity begins and requires a pretty thorough understanding of the experiments described in the article.  A study is generally equivalent to a single dosing strategy for a test substance.  If the test substance is different or the dosing regime changes in any way, it is considered a new study.  

In this publication there are 6 different dosing regimes: 3 intravenous doses of PHZ at 5, 10, and 20 mg/kg; and 3 oral gavage doses at 50, 100, and 200 mg/kg.  This content 
