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

## NOTES ABOUT ENTREZ UTILITIES RESEARCH

[Quick Start](https://www.ncbi.nlm.nih.gov/books/NBK25500/)
[Sample Code](https://www.ncbi.nlm.nih.gov/books/NBK25498/)
E-Utilities: [1](https://www.ncbi.nlm.nih.gov/books/NBK25497/) [2](https://www.ncbi.nlm.nih.gov/books/NBK25499/)

**Example**

Search abstracts with the "cancer" keyword in PubMed and retrieve the IDs of 60 of them:
https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=pubmed&term=cancer&retmax=60

Fetch 2 of these abstracts with the given IDs in the text format:
https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=pubmed&id=33147463,33147101&retmode=text&rettype=abstract

sample postman collection for simple Entrez api call for pubmed


```
{
	"info": {
		"_postman_id": "c05d2c34-b3e6-409a-b9f4-eb5c3b9e29db",
		"name": "entrez",
		"schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json"
	},
	"item": [
		{
			"name": "simplerequest",
			"event": [
				{
					"listen": "test",
					"script": {
						"id": "c80db599-76fd-4814-a549-73725ba35d5c",
						"exec": [
							
							"pm.environment.set(\"api_key_var\", \"\");"
						],
						"type": "text/javascript"
					}
				}
			],
			"request": {
				"method": "GET",
				"header": [],
				"url": {
					"raw": "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esummary.fcgi?db=pubmed&id=123456&api_key={{api_key_var}}",
					"protocol": "https",
					"host": [
						"eutils",
						"ncbi",
						"nlm",
						"nih",
						"gov"
					],
					"path": [
						"entrez",
						"eutils",
						"esummary.fcgi"
					],
					"query": [
						{
							"key": "db",
							"value": "pubmed"
						},
						{
							"key": "id",
							"value": "123456"
						},
						{
							"key": "api_key",
							"value": "{{api_key_var}}"
						}
					]
				}
			},
			"response": []
		}
	],
	"protocolProfileBehavior": {}
}
```
We can use the following features of Entrez
```
Execute a search from database - ESearch (text searches),
Upload UID(Unique ID) to Entrez - EPost (UID uploads),
Download document summary or full record - ESummary (document summary downloads),
Find related data between Entrez Links - ELink (Entrez links),
Get database statics - EInfo (database statistics),
Searching over global Entrez - EGQuery (global query),
Getting spelling suggestions - ESpell (spelling suggestions)
```

In addition to the ones above mentioned EFetch will also be useful in retrieving abstracts.

Do we want to use the Entrez History server / Web Environment functionality and how can we make use of it.... Something to think about.

## The Entrez Databases
There are a number of databases in this ecosystem containing information on the biomedical field. This well of information could be useful in addition to the PubMed related facilities provided. A list of these databases can be found [here](https://www.ncbi.nlm.nih.gov/books/NBK3837/).

### [Information on PubMed Advanced Search](https://pubmed.ncbi.nlm.nih.gov/help/#pubmedhelp.Search_Field_Descrip)