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



## Difference with Pubmed

The result of queries have huge difference between our system and Pubmed.
Our system searching the keywords from annotations and abstracts(with using Elasticsearch)
On the other hand, Pubmed algortihm has some differences such as Pubmed uses the Mesh terms while searching the keywords

"Bipolar Disorder" and "male" search results from Pubmed. We enabled the abstract option. Search results are between 2014 to 2019.

![WhatsApp Image 2021-02-16 at 15 34 06](https://user-images.githubusercontent.com/39605552/108089891-1f21b580-708b-11eb-808e-fa1cb97de603.jpeg)


**[Early-Onset Bipolar Disorder: Characteristics and Outcomes in the Clinic](https://pubmed.ncbi.nlm.nih.gov/28829159/) abstract. **
**There is no "male" keyword in the abstract.**

![WhatsApp Image 2021-02-16 at 15 34 06 (1)](https://user-images.githubusercontent.com/39605552/108089899-21840f80-708b-11eb-9e0a-4357087bc242.jpeg)

**[Bipolar disorder and substance use disorders. Madrid study on the prevalence of dual disorders/pathology](https://pubmed.ncbi.nlm.nih.gov/26990267/) abstract.**
**There is no "male" keyword in the abstract.**


![WhatsApp Image 2021-02-16 at 15 34 06 (2)](https://user-images.githubusercontent.com/39605552/108089906-234dd300-708b-11eb-80a7-3543aef1efb6.jpeg)

**The "male" keywrod comes from Mesh terms for both papers.**

![WhatsApp Image 2021-02-16 at 15 35 39](https://user-images.githubusercontent.com/39605552/108089912-25179680-708b-11eb-8f85-d95a34ec0599.jpeg)

