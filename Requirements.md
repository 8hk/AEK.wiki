# Software Requirements Documentation

## Glossary
**Annotation:** Extra information formatted in [Web Annotation Data Model](https://www.w3.org/TR/annotation-model) associated with different sections of a PubMed article.

**Ontology**: Biomedical ontology via [UMLS](https://www.nlm.nih.gov/research/umls/index.html).

**UMLS**: [Unified Medical Language System](https://www.nlm.nih.gov/research/umls/index.html) is a comprehensive biomedical ontology that can be queried by the system to find synonyms within the medical domain.

**WikiData**: A central, free, open knowledge base storing structured Wikimedia data.

## Functional Requirements
### User Requirements
1. Search

   1.1. A user shall be able to search for PubMed articles.

      1.1.1. A user shall be able to search articles by keywords they enter to the search bar.

      1.1.2. A user shall be able to see a search results summary for the search terms used before they are shown a full list of related articles.

      1.1.3. A user shall be able to click on the search terms combinations in the summary page to see the list of related articles.

      1.1.4. A user shall be able to see the search results as a list of articles with the article title, author(s), PubMed ID and three lines of abstract for each.
      
      1.1.5. A user shall be able to see how many of the search results belong to a year and see how that number changes over a chosen period of time.
    
      1.1.6. A user shall be able to filter the search result articles by a period in time using start and end dates.

      1.1.7.  A user shall be able to filter the search result articles by author.

      1.1.8.  A user shall be able to filter the search result articles  by article type.

   1.2. A user shall be able to click on a search result and see the full abstract/article.

   1.3. A user shall be able to search papers in the Mental Disorder subdomain.

   1.4 A user shall be able to see the differences between search results of search keyword combination.


### System Requirements
1. Search

   1.1. The system shall search for PubMed articles.

   1.1.1. The system shall search for the keywords entered into the search bar as well as the synonyms.

   1.1.2. The system shall find the synonyms of the keywords entered into the search bar using a medical ontology.

   1.2. The system shall provide a list of search results to the user.

   1.2.1. Search results will consist of a list of all related articles.

   1.2.2. Search results will include some visualization for the number of articles published over time.

   1.2.3. Search results can be filtered by by a period in time using start and end dates.

   1.2.4. Search results can be filtered by author.

   1.2.5. Search results can be filtered by article type.

   1.3. The system shall search for articles based on their annotations.

   1.4. The system shall search articles in Mental Disorder domain.

   1.5. The system shall search the full article if it is available otherwise its summary or abstract. 

   1.6. The system shall provide a list that shows the differences between search results of each search keyword combination as a summary page ?????

   1.7. The system shall provide numerical data of each result at the summary page.

   1.8. The system shall provide the historical progress of each result at the summary page.

   1.9. The system shall provide the paper title and its cutted abstract at result page. 

2. Annotation

   2.1. The system shall automatically annotate X number of articles in the subdomain.

   2.2. The system shall annotate only the abstracts of the articles.

   2.3. The system shall annotate articles with texts.

   2.4. The system shall find the synonyms of what is being annotated using a medical ontology to annotate them as well.


3. Recommendation

   3.1. The recommendation system shall be able to recommend the most suitable articles to users based on user search keywords with harvesting the search keywords at the ontologies.

   3.2. The recommendation system shall work based on the preference of user search criteria.


## Nonfunctional Requirements

1. Availability and Accessibility

   1.1. Language

   1.1.1. The platform shall be in English.

   1.1.2. The content in the platform shall be in English.

   1.2. The platform shall work as a web site.

   1.3. The platform response time for a request shall be less than a second.

2. Annotations

   2.1. The platform shall support W3C Web Annotation Data Model.

   2.2. The platform shall support W3C standards.

3. Entrez

   3.1. The platform shall retrieve data from Entrez.

   3.2. The platform shall be able to send Y requests per second to Entrez API.

4. UMLS

   4.1. The platform shall retrieve data from UMLS

   4.2. The platform shall be able to send Z requests per second to UMLS API.

5. Performance

   5.1. The platform shall work 7/24. 

   5.2. The platform shall support UTF-8.

   5.3. The platform should be able to respond up to Q requests per second.

