# Meeting 8
**Date**: 07.12.2020 && 21:00 🕖  : - 22:30 🕗 

**Location**: Google Meet :office:


## Participants

### Attended :thumbsup:

1. Ayşegül Sarı Karabıyık
1. Esma Özelbaş
1. Hasan Kerem Ocakoğlu


## Agenda
1. Discuss annotator tool
1. Discuss dockerization process


## Meeting 8 Notes
We discussed the first milestone features. We decided to create simple annotator tool regarding to our class diagram. First things, we created simple request for UMLS API and BioPortal with using Postman. However we could not fetch the enough and necceseary information from UMLS API. That's why we decided to use BioPortal for further information. In fact its usage is easier than UMLS API. UMLS API has some tight rules for generating API Key.
The annotator tool will fetch the ontologies and their synonym informations and fetch the articles to annotate them each with regarding to W3C Web Annotation Model.

We decided to create a docker image with using docker compose. Currently we will implement the Python, Django, MongoDB and Elasticsearch into our docker-compose file. Later we would add another tools. 


## Assignments 	:scroll:

|Status :heavy_check_mark: :x: | Member :ghost:|Job :hammer:|  Deadline ⏲️ |
|:------:|:----------:|:-------------:|:------:|
|:heavy_check_mark:| Everyone |  Choosing Ontologies | 08.12.2020 19:00|
|:heavy_check_mark:| Esma|  Ontology Retrieval  | 13.12.2020 19:00|
|:heavy_check_mark:| Aysegul|  Create Annotations | 13.12.2020 19:00|
|:heavy_check_mark:| Kerem | Creating Docker | 13.12.2020 19:00|
