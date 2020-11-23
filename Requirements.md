# Software Requirements Documentation

## Summary

Project aims to search keywords provided by user at PubMed with using Entrez API and harvest the Entrez API result with using Web Annotation Model and UMLS API to provide more reliable and intelligent search experience.

Another words, the aim is to create a search engine for Mental Disorder of PubMed articles from Entrez. For the keywords used in the search, one or multiple medical ontology (UMLS) will be used to find synonyms in improving the search experience. 

Before the user ever writes keywords in the search bar and starts searching, an automated annotation tool will have annotated the all the articles previously. This tool will be taking advantage of the UMLS ontology to figure out the relevant terminology used in the abstracts to annotate better as well. These annotations will be locally stored in a database with using W3C Web Annotation Data Model. When the user searches a keyword now, the system will actually be searching for the keywords in the annotations database and retrieve the articles the whole articles annotated in a relevant way.

The additional information related with authors or institutions of papers will be retrieved from WikiData and retrieved data will be supplied to the user for better search experience.

After user enters the keywords, the summary page that shows the bigger picture of search keywords and their dimension, will be provided to user. The user can identify what is the difference between of combination of search keyword. The extra effort that user should spent while researching will be reduced by providing the big picture.

Search results will be listed with some detailed information as text/graph. Also another graph will be presented showing the number of related articles published each year. The user can filter articles for their chosen time period with a start and an end date.



## Glossary
**Annotation:** Extra information formatted in [Web Annotation Data Model](https://www.w3.org/TR/annotation-model) associated with different sections of a PubMed article.

**Ontology**: Biomedical ontology via [UMLS](https://www.nlm.nih.gov/research/umls/index.html).

**UMLS**: [Unified Medical Language System](https://www.nlm.nih.gov/research/umls/index.html) is a comprehensive biomedical ontology that can be queried by the system to find synonyms within the medical domain.

**WikiData**: A central, free, open knowledge base storing structured Wikimedia data.

**Search Term**: Keywords entered to the search bar.

**Dimension**: A group of keywords

**PubMed**: PubMed is a free full text search engine accessing primarily the MEDLINE database of references and abstracts on life sciences and biomedical topics

**Articles**: The scientific documents that is written and published by individuals who have scientific knowledge.

**Summary Page**: The page that shows the combination of numerical and graphical data related with keywords and dimensions to user.

**W3C**: The World Wide Web Consortium is an international community that develops open standards to ensure the long-term growth of the Web.

**The Web Annotation Data Model**: The Web Annotation Data Model specification describes a structured model and format to enable annotations to be shared and reused across different hardware and software platforms. 

## Functional Requirements
### User Requirements
1. Search

   1.1. A user shall be able to search for PubMed articles in the mental disorders subdomain.

        1.1.1. A user shall be able to search articles by keywords they enter to the search bar.

        1.1.2. A user shall be able to create search dimensions containing single or multiple keywords.

2. Search Summary

   2.1. A user shall be able to see a summary page for the search results.

        2.1.1. A user shall be able to see summary information for all combinations of the dimensions they used.

   2.2. A user shall be able to see the differences between search results of search keyword combination.

   2.3. A user shall be able to click on a combination of search terms in the summary page to see the list of related articles in the search results page.

3. Search Results

   3.1. A user shall be able to see the search results as a list of articles with the article title, author(s), PubMed ID and three lines of abstract for each.

   3.2. A user shall be able to see how many of the search results belong to a year and see how that number changes over a chosen period of time.
    
   3.3. A user shall be able to filter the search result articles by a publication date.

   3.4.  A user shall be able to filter the search result articles by author.

   3.5.  A user shall be able to filter the search result articles by article type.

   3.6. A user shall be able to click on a detailed search result and see the full article.

### System Requirements
1. Search

   1.1. The system shall search for PubMed articles.

       1.1.1. The system shall search for the keywords and dimensions entered into the search bar based on previous annotation.

   1.2. The system shall provide search results to the user.

        1.2.1. The system shall provide a summary result page to the user.

          1.2.1.1. The summary page shall present the number of articles for each search term and their combinations, along with how these numbers change year-by-year.

          1.2.1.2. The summary page will include different links to detailed search results pages for each search term and their combinations.

        1.2.2. The system shall provide a detailed search results page for each search term and their combinations.

          1.2.2.1. The detailed search results page will listing all the search results along with brief information on authors, publish date and so on.

          1.2.2.2. The detailed search results page will include a graph on how the number of articles have changed year-by-year

       1.2.3. Search results can be filtered by by a period in time using start and end dates.

       1.2.4. Search results can be filtered by author.

       1.2.5. Search results can be filtered by article type.

   1.3. The system shall search for articles based on their annotations.

   1.4. The system shall search articles in Mental Disorder domain.

   1.5. The system shall search the full article if it is available otherwise its summary or abstract. 

   1.6. The system shall provide a list that shows the differences between search results of each search keyword and dimension combination as a summary page 

   1.7. The system shall provide numerical data of each result at the summary page.

   1.8. The system shall provide the historical progress of each result at the summary page.

   1.9. The system shall provide the paper title and three lines of its abstract at the result page.

   1.10. The system shall not separate phrases entered by the user if they are given in quotation marks.

   1.11. The system shall be able to retrieve additional data related with paper from Wikidata regarding the search result.

2. Annotation

   2.1. The system shall automatically annotate X number of articles in the subdomain.

   2.2. The system shall annotate only the abstracts of the articles.

   2.3. The system shall annotate articles with texts.

   2.4. The system shall find the synonyms of what is being annotated using a medical ontology to annotate them as well.

   2.5. The system shall use the W3C Web Annotation Data Model while annotating.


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

