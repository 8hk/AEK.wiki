# ENTREZ
Entrez is a molecular biology database system which is produced by National Center for Biotechnology Information(NCBI). Entrez provides user with a primary text search and retrieval system covering over 20 databases such as PubMed,Nucleotide and Gene. 

## Entrez Programming Utilities (E-utilities)
The API for Entrez system of databases. The documentation and examples can be found in [here](https://www.ncbi.nlm.nih.gov)
With E-utilities API several options are available such as text search, download and linking data from different databases.

Base url for the API: https://eutils.ncbi.nlm.nih.gov/entrez/eutils
 
Example search:

esearch.fcgi?db=<database>&term=<query>

* Input: Entrez database (&db); Any Entrez text query (&term)

* Output: List of UIDs matching the Entrez query

* Example: Get the PubMed IDs (PMIDs) for articles about breast cancer published in Science in 2008

https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=pubmed&term=science[journal]+AND+breast+cancer+AND+2008[pdat]

References:
* https://www.ncbi.nlm.nih.gov/books/NBK25501/
