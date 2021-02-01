## SUMMARY
In this manual, some of the features of the platform are listed and explained for the users.

Additionally, the live application URLs are shared; however, these are subject to change. 

### GitHub URL
Mentis Parchment application GitHub repository URL: https://github.com/8hk/AEK

Wiki page: https://github.com/8hk/AEK/wiki

Current application is running from the “server-settings” branch. This branch has the latest from the “dev” branch and some additional configuration to run on a server.

### Application URL
Mentis Parchment application can be reached at this address.

URL: http://ec2-54-210-34-38.compute-1.amazonaws.com

MongoDB Express Interface: http://ec2-54-210-34-38.compute-1.amazonaws.com:8081/db/mentisparchment_docker/

Relevant collections:
- annotated_article_ids
- annotation
- annotation_to_article

Elasticsearch Service URL: https://search-mentisparchment-6bcdasu7w3et4if2hhutn6iij4.us-east-1.es.amazonaws.com

## VIEWS AND FEATURES

### Search View
Enter a main query for search.

Optionally, dimensions up to six of them can be added to query a subject in different contexts. Click on “Add dimension” to add a new one, and click on “Remove dimension” to remove one. For each dimension, new search terms can be added by entering and clicking on tab to complete each search term. Each search term may consist of a number of words.

After the query and dimensions are complete, click on “Search”.

### Summary Page
Summary results are shown at the top of this page. There is a separate column for each combination of main query and dimensions. If there are no results for a particular combination, this is denoted below the columns.

In each column, the query and related combination of search terms are presented at the top. Additionally, information on the number of papers found, top authors for the search results, and top keywords, along with the number of papers over the years are all stated. At the bottom, there is a “Go To” button that will redirect user to the detailed search results within the same page. This will make the related results visible to the user.

Additionally, if the user wishes, they can use the search box at the top of the page to do a search in WikiData for various subjects. For example, the user may want to look up WikiData on a specific author or institution related to the search results.

### Detailed Results
Detailed results are shown in the Summary Page underneath the summary result columns.

Detailed results consist of PubMed ID, article title, authors, publication year, article type, PubMed link and an internal page for the article. The annotations are created with this article page in mind.

The user may click on either a PubMed link or the internal Article link to see more details about each result. Using pagination at the bottom of the page, they can also see more results.

Another feature of this page is the filter options. The user can filter the results based on a number of criteria such as PubMed ID, Title, Authors, Publication Year, Article Type, PubMed Link or Article Link.

### About Page
Some useful information on what this project is about can be found in this page. Additionally, it denotes the number of articles and annotations as well.