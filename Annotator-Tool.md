# Annotator Tool - [DEV](https://github.com/8hk/AEK/blob/dev/annotator_tool/annotate_abstract.py)

This tool retrieves articles from PubMed via Entrez in the Bipolar Disorder domain and then firstly annotates the articles, secondly saves the annotations and article information to the database, and lastly inserts the article information to Elasticsearch.

Articles in PubMed are retrieved using certain keywords such as "bipolar disorder", "manic depression", "bipolar", and "manic depression disorder".

Annotation concepts are retrieved from various ontologies using the Ontology Retriever tool.

Article information such as article title, authors, PubMed ID, abstract and so on is stored in a MongoDB database. In addition to this, annotations within that article is also stored in the same database following the W3C Annotation standards.

An annotation example:

```
{
    context: 'http://www.w3.org/ns/anno.jsonld',
    id: 10,
    type: 'Annotation',
    body: [
        {
            type: 'Choice',
            source: 'http://purl.obolibrary.org/obo/DOID_3312',
            items: [
                {
                    type: 'TextualBody',
                    value: 'bipolar disorder'
                },
                {
                    type: 'TextualBody',
                    value: 'manic bipolar i disorder'
                },
                {
                    type: 'TextualBody',
                    value: 'manic depression'
                },
                {
                    type: 'TextualBody',
                    value: 'bipolar disorder manic phase'
                },
                {
                    type: 'TextualBody',
                    value: 'manic disorder'
                },
                {
                    type: 'TextualBody',
                    value: 'depressive-manic psych.'
                },
                {
                    type: 'TextualBody',
                    value: 'mixed bipolar disorder'
                },
                {
                    type: 'TextualBody',
                    value: 'manic depressive disorder'
                },
                {
                    type: 'TextualBody',
                    value: 'bipolar depression'
                },
                {
                    type: 'TextualBody',
                    value: 'manic bipolar affective disorder'
                }
            ]
        }
    ],
    target: {
        id: 'ec2-54-210-34-38.compute-1.amazonaws.com/articles/33508803',
        selector: {
            type: 'TextPositionSelector',
            start: 603,
            end: 619
        }
    }
}
```

For Elasticsearch, AWS Elasticsearch Service is used in order to create a server. All the articles with abstracts are processed and then indexed within this server using the Annotator Tool.

Later on the user will make requests to the application that will search within annotations in database and also make search requests to the Elasticsearch service running on the Elasticsearch server.

Everyday at 00:00 GMT, the Annotator Tool automatically runs on the server machine as a cronjob to annotate new articles.

## Ontology Retriever - [DEV](https://github.com/8hk/AEK/blob/dev/annotator_tool/ontology_retriever.py)

This tool retrieves concept information from various BioPortal ontologies for annotation purposes.

The tool downloads all classes in the listed ontologies, especially class labels and their synonyms.

## Database Backup

Database backup can be accessed at [this](https://github.com/8hk/AEK/tree/dev/mongo-db-export) location for the three collections used by the application. These collections are exported via the Mongo Express interface and can be imported in the same way.