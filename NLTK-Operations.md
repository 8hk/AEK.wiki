## Why NLTK?
We need to process a documents to find specific keywords. There are several tools to achieve these goal. NLTK is one of them and common use library for tokenization or other operations. In fact we decided to use Elasticsearch, elasticsearch does not support but we also can write special rules for text processing but it requires lots of time. 

NLTK is great to process and find a keyword within the document. It may be slow but that's ok for now!

## Tokenization
Tokenization means splitting the given sentence into tokens.
For example: 
![Tokenization Example](https://cdn.analyticsvidhya.com/wp-content/uploads/2019/07/Screenshot-from-2019-07-05-13-50-56.png)


NLTK provides the sentence and word tokenization operations. The example below

```
from nltk.tokenize import word_tokenize 
text = """Founded in 2002, SpaceX’s mission is to enable humans to become a spacefaring civilization and a multi-planet 
species by building a self-sustaining city on Mars. In 2008, SpaceX’s Falcon 1 became the first privately developed 
liquid-fuel launch vehicle to orbit the Earth."""
word_tokenize(text)
```

> Output: ['Founded', 'in', '2002', ',', 'SpaceX', '’', 's', 'mission', 'is', 'to', 'enable', 
>          'humans', 'to', 'become', 'a', 'spacefaring', 'civilization', 'and', 'a', 
>          'multi-planet', 'species', 'by', 'building', 'a', 'self-sustaining', 'city', 'on', 
>          'Mars', '.', 'In', '2008', ',', 'SpaceX', '’', 's', 'Falcon', '1', 'became', 
>          'the', 'first', 'privately', 'developed', 'liquid-fuel', 'launch', 'vehicle', 
>          'to', 'orbit', 'the', 'Earth', '.']


## Stop Words
We can remove [stop words] (https://en.wikipedia.org/wiki/Stop_word#:~:text=In%20computing%2C%20stop%20words%20are,natural%20language%20data%20(text).&text=Other%20search%20engines%20remove%20some,in%20order%20to%20improve%20performance.) with using NLTK

```
import nltk
from nltk.corpus import stopwords
stopword = stopwords.words(‘english’)
text = “This is a Demo Text for NLP using NLTK. Full form of NLTK is Natural Language Toolkit”
word_tokens = nltk.word_tokenize(text)
removing_stopwords = [word for word in word_tokens if word not in stopword]
print (removing_stopwords)
```


> [OUTPUT]: 
> ['This', 'Demo', 'Text', 'NLP', 'using', 'NLTK', '.', 'Full', 'form', 'NLTK', 'Natural', 'Language', 'Toolkit']


## Lowercase
We also convert the text to lowercase. It could make our operations easier while inserting data to DB and retrieving data from DB.


```
text = “This is a Demo Text for NLP using NLTK. Full form of NLTK is Natural Language Toolkit”
lower_text = text.lower()
print (lower_text)
```

> [OUTPUT]: 
> this is a demo text for nlp using nltk. full form of nltk is natural language toolkit


## Finding Indexes
Even though NLTK has feature to find an index of query keyword, it does not support to find multiple indexes.
Instead after processing text for tokenization, we can use [this method](https://stackoverflow.com/a/46702020) or [this method](https://www.kite.com/python/answers/how-to-get-the-indices-of-all-occurrences-of-an-element-in-a-list-in-python) for finding the occurrences of keyword





References
1. https://www.analyticsvidhya.com/blog/2019/07/how-get-started-nlp-6-unique-ways-perform-tokenization/
1. https://becominghuman.ai/nlp-for-beginners-using-nltk-f58ec22005cd
1. https://likegeeks.com/nlp-tutorial-using-python-nltk/