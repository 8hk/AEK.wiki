# Software Requirements Documentation

## Summary

Project aims to search keywords provided by user at PubMed with using Entrez API and harvest the Entrez API result with using Web Annotation Model and UMLS API to provide more reliable and intelligent search experience.

Another words, the aim is to create a search engine for Bipolar Disorder of PubMed articles from Entrez. For the keywords used in the search, one or multiple medical ontology (UMLS) will be used to find synonyms in improving the search experience. 

Before the user ever writes keywords in the search bar and starts searching, an automated annotation tool will have annotated the all the articles previously. This tool will be taking advantage of the UMLS ontology to figure out the relevant terminology used in the abstracts to annotate better as well. These annotations will be locally stored in a database with using W3C Web Annotation Data Model. When the user searches a keyword now, the system will actually be searching for the keywords in the annotations database and retrieve the articles the whole articles annotated in a relevant way.

The additional information related with authors or institutions of papers will be retrieved from WikiData and retrieved data will be supplied to the user for better search experience.

After user enters the keywords, the summary page that shows the bigger picture of search keywords and their dimension, will be provided to user. The user can identify what is the difference between of combination of search keyword. The extra effort that user should spent while researching will be reduced by providing the big picture.

Search results will be listed with some detailed information as text/graph. Also another graph will be presented showing the number of related articles published each year. The user can filter articles for their chosen time period with a start and an end date.



## Glossary
**Annotation:** Extra information formatted in [Web Annotation Data Model](https://www.w3.org/TR/annotation-model) associated with different sections of a PubMed article.

**Ontology**: Biomedical ontology via [UMLS](https://www.nlm.nih.gov/research/umls/index.html).

**UMLS**: [Unified Medical Language System](https://www.nlm.nih.gov/research/umls/index.html) is a comprehensive biomedical ontology that can be queried by the system to find synonyms within the medical domain.

**WikiData**: A central, free, open knowledge base storing structured Wikimedia data.

**Main Query**: The main search query.

**Dimension**: A group of keywords to contextualize the main query.

**Search Term / Keyword**: A search phrase within a dimension.

**Top Keywords**: Most frequently used phrases in an article.

**PubMed**: PubMed is a free full text search engine accessing primarily the MEDLINE database of references and abstracts on life sciences and biomedical topics

**Articles**: The scientific documents that is written and published by individuals who have scientific knowledge.

**Summary Page**: The page that shows the combination of numerical and graphical data related with the main query search results, keywords and dimensions to user.

**Search Results Page**: The page that shows a detailed list of articles related to the main query, and optionally a combination of other related keywords. This page also presents options to the users in order to filter the results by authors, publication date, and article type.

**W3C**: The World Wide Web Consortium is an international community that develops open standards to ensure the long-term growth of the Web.

**The Web Annotation Data Model**: The Web Annotation Data Model specification describes a structured model and format to enable annotations to be shared and reused across different hardware and software platforms. 

## Functional Requirements
### User Requirements
#### 1. Search

    1.1. A user shall be able to search for PubMed articles in the bipolar disorder subdomain.

        1.1.1. A user shall be able to search articles by a main search query that they enter to the search bar.

        1.1.2. A user shall optionally be able to create search dimensions containing single or multiple keywords.

           1.1.2.1. A user can create a maximum of six dimensions.

           1.1.2.2. A user can use a maximum of six keywords per dimension.

           1.1.2.3. A user can use a maximum of three words per keyword.


#### 2. Search Summary

    2.1. A user shall be able to see a summary page for the search results.

        2.1.1. A user shall be able to see summary information for a main query with all combinations of keywords across dimensions. These combinations shall include maximum one keyword per dimension.

        2.1.2. A user shall be able to see the number of articles, five top keywords, top three authors, and how the number of articles change over time for each combination.

    2.2. A user shall be able to click on a combination of search terms in the summary page to see the list of related articles in a search results page.

#### 3. Search Results

    3.1. A user shall be able to see the search results as a list of articles with the article title, author(s), and three lines of abstract for each.
    
    3.2. A user shall be able to filter the search results.

        3.2.1. A user shall be able to filter articles by a publication date.

        3.2.2. A user shall be able to filter articles by author.

        3.2.3. A user shall be able to filter articles by article type.

    3.3. A user shall be able to click on a detailed search result and directed to the full article via the Entrez URL. If the full article is not available, the user shall be linked to an abstract or summary if available.

### System Requirements
#### 1. Search

    1.1. The system shall search for PubMed articles in the bipolar disorder subdomain.

        1.1.1. The system shall search for the main query, keywords and dimensions entered into the search bar based on previous annotation.

        1.1.2. The system shall also search for the main query string in article abstracts even regardless of annotation.

    1.2. The system shall provide search results to the user.

        1.2.1. The system shall provide a summary result page to the user.

           1.2.1.1. The summary page shall present the number of articles based on a main query with a number of keyword combinations across dimensions.

           1.2.1.2. The summary page shall present a graph on how these number of articles change over the years for each keyword combinations.

           1.2.1.3. The summary page shall present some additional summary information for the set of articles in each combination regarding the top authors and top keywords.

           1.2.1.4. The summary page will include different links to detailed search results pages for each search term combinations.

        1.2.2. The system shall provide a detailed search results page for the chosen search term combination.

          1.2.2.1. The detailed search results page will list all the search results along with brief information on article title, authors, publish date and abstract.

           1.2.2.2. The detailed search results page will provide a link for each article or its abstract if possible.

        1.2.3. The system shall be able to filter search results based on chosen criteria.

           1.2.3.1. Articles can be filtered by publication date.

           1.2.3.2. Articles can be filtered by author.

           1.2.3.3. Articles can be filtered by article type.

    1.3. The system shall search for each keyword without splitting it into words.

    1.4. The system shall retrieve additional information on authors and institutions of papers from Wikidata.

#### 2. Annotation

    2.1. The system shall annotate around 50 thousand articles in the subdomain.

        2.1.1. The system shall periodically annotate articles so that new ones can be added to the search space over time.

    2.2. The system shall annotate the content of the articles. If available, all of the article will be annotated. If not and an abstract is available, then only the abstract shall be annotated.

    2.3. The system shall annotate articles with texts.

    2.4. The system shall use a medical ontology for annotation purposes.

       2.4.1. The system shall query an ontology to find synonymous phrases in the bipolar disorder subdomain and other related biomedical fields.

       2.4.2. The system shall search the content of all the articles for each entry of the ontology and annotate the relevant parts of the text accordingly.

    2.5. The system shall use the W3C Web Annotation Data Model while annotating.

    2.6. The system shall store the annotation in a database as jsonld.


## Nonfunctional Requirements

#### 1. Availability and Accessibility

    1.1. Language

       1.1.1. The platform shall be in English.

       1.1.2. The content in the platform shall be in English.

    1.2. The platform shall work as a web site.

    1.3. The platform response time for a request shall be less than a second.

#### 2. Annotations

    2.1. The platform shall support W3C Web Annotation Data Model.

    2.2. The platform shall support W3C standards.

#### 3. Entrez

    3.1. The platform shall retrieve data from Entrez.

    3.2. The platform shall be able to send 1 request per second to Entrez API.

#### 4. UMLS

    4.1. The platform shall retrieve data from UMLS.

    4.2. The platform shall be able to send 60 requests per second to UMLS API.

#### 5. Performance

    5.1. The platform shall work 7/24. 

    5.2. The platform shall support UTF-8.

    5.3. The platform shall be able to respond up to 5 requests per second.

