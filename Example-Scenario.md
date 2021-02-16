### Scenario 1

A user searches for articles related to "bipolar disorder" in the context of genders "male" and "females":
- Main query: "bipolar disorder"
- Dimension 1: "male" "female"

![](https://raw.githubusercontent.com/8hk/AEK/dev/docs/Screenshots/query1.png)

The results for this search is as follows:

![](https://raw.githubusercontent.com/8hk/AEK/dev/docs/Screenshots/query1-results.png)

### Scenario 2

Since annotations are used in the system, using synonymous terms will result in similar set of articles.

One thing that will cause slight difference is Elasticsearch since all the results are a combination of annotation based search and Elasticsearch based search.

For example, it can be seen that "bipolar disorder" and "manic bipolar i disorder" are perceived as synonyms by the system since they are marked as alternatives in the following annotation: 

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

When a user searches for articles related to "manic bipolar i disorder" in the context of genders "male" and "females":
- Main query: "bipolar disorder"
- Dimension 1: "male" "female",

![](https://raw.githubusercontent.com/8hk/AEK/dev/docs/Screenshots/query2.png)

the results are really close as follows:

![](https://raw.githubusercontent.com/8hk/AEK/dev/docs/Screenshots/query2-results.png)

### Scenario 3

A user searches for "mixed bipolar disorder" which is another synonymous terms for bipolar disorder and search it in the context of various moods such as "joy", "anxiety", "depression".
- Main query: "mixed bipolar disorder"
- Dimension 1: "joy" "anxiety" "depression"

![](https://raw.githubusercontent.com/8hk/AEK/dev/docs/Screenshots/query3.png)

The results are as follows:

![](https://raw.githubusercontent.com/8hk/AEK/dev/docs/Screenshots/query3-results.png)