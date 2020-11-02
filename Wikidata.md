# Wikidata

Wikidata is a free and open knowledge database.It can be used and modified by humans and machines.

It is a central repository containing structured data that can be dynamically read and downloaded and used by projects. 

### Example:

Let say we want to query information about Berlin. The query will be: 

https://www.wikidata.org/w/api.php?action=wbgetentities&sites=enwiki&titles=Berlin&props=descriptions&languages=en&format=json

Since we want output to be in the JSON format, the response of this query well be as follows:

{
    "entities": {
        "Q64": {
            "type": "item",
            "id": "Q64",
            "descriptions": {
                "en": {
                    "language": "en",
                    "value": "capital and largest city of Germany"
                }
            }
        }
    },
    "success": 1
}

The explanation of the keywords in the query:

* http://www.wikidata.org/w/api.php is the main endpoint.
* action=wbgetentities tells the API to get the data for Wikibase entities.
* sites=enwiki means get the data from English Wikipedia.
* titles=Berlin indicates the title of the page to get data from.
* props=descriptions indicates properties to get from the entities, in this case the property is the descriptions of the entities.
* languages=en means filter the results down to the English language.
* format=json indicates JSON output, which is the recommended output format.

Since we want output to be in the JSON format, the response of this query well be as follows:

{
    "entities": {
        "Q64": {
            "type": "item",
            "id": "Q64",
            "descriptions": {
                "en": {
                    "language": "en",
                    "value": "capital and largest city of Germany"
                }
            }
        }
    },
    "success": 1
}

[Wikidata:Glossary](https://www.wikidata.org/wiki/Wikidata:Glossary)

[Wikidata:API](https://www.mediawiki.org/wiki/Wikibase/API)

### References:
* https://www.mediawiki.org/w/index.php?title=Wikibase/API&action=edit&section=6
* https://www.wikidata.org/wiki/Wikidata:Main_Page