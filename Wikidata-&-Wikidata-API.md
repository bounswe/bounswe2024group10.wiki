# Wikidata 
* Wikidata is a free and open knowledge base that can be read and edited by both humans and machines.
Wikidata acts as central storage for the structured data of its Wikimedia sister projects including Wikipedia, Wikivoyage, Wiktionary, Wikisource, and others. 
* Loosely, it can be described [Wikidata](https://www.wikidata.org/) as Wikipedias database with over 46 million data items (April 2018).Wikidata also provides support to many other sites and services beyond just Wikimedia projects.

### Available Data
Like Wikipedia, there are all kinds of data stored in Wikidata. As such, when you are looking for a specific dataset or if you want to answer a curious question, it can be a good start looking for that data at Wikidata first.

Example questions:
* What is the capital city of every member of the European Union and how many inhabitants live there?
* Which countries use 112 as an emergency number?

### Features
* A free and open knowledge base that can be read and edited by both humans and machines.
* It contains various data types (e.g. text, images, quantities, coordinates, geographic shapes, dates).
* It uses SPARQL.

### Idea and Concept of the SPARQL
* SPARQL is a query language for RDF databases. In contrast to relational databases like SQL, items are not part of any tables. Instead, items are linked with each other like a graph or network:
![](https://i.ibb.co/Xb5nWtS/1-HH5qv-BUo-Lyxcx9-QCJdi-SA.png)

To describe these relations, we can use a triple(A triple is a statement containing a subject predicate and object):

* Germany (subject) has the capital (predicate) Berlin (object).
* Berlin (subject) has the coordinates (predicate) 3.5million (object).
* The European Union (subject) has the member (predicate) Germany (object).
* Germany (subject) is a member of (predicate) the European Union (object).

If you want to dive deeper into the concept of SPARQL, I recommend this [Youtube Video](https://www.youtube.com/watch?v=FvGndkpa4K0).

### How to Query from Wikidata? 
* To get data from Wikidata you simply use triples (like to one above) to write a SPARQL query. Let’s have a look how such a SPARQL query might look like. Note, that we are using specific identifiers to define the right relationship and item:
   ```sparql
    SELECT ?country
    WHERE 
    {
        ?country   wdt:P463     wd:Q458.
        #country   #member of   #European Union
    } 


* Here, we simply ask for the countries that are part of the European Union.

* Do you recognize the subject-predicate-object statement? We just select those countries, for which the condition holds: the country ( ?country ) is a member of (wdt:P463) the European Union (wd:Q458).

# Wikidata API

## Wikibase Rest API
- Wikidata is a free and collaborative knowledge base that can be edited by anyone, serving as a central repository for structured data.
- The Wikidata API allows developers to access and interact with the data stored in Wikidata programmatically.

### Documentation
- The official documentation for the Wikidata API can be found on the [Wikimedia website](https://doc.wikimedia.org/Wikibase/master/js/rest-api/).

### Endpoint
- The Wikibase Rest API endpoint is `https://wikidata.org/w/rest.php/wikibase/v0`.

### Data Retrieval
- The API provides methods to retrieve information about items, properties, queries, and more.
- One can retrieve data in various formats such as JSON, XML, and others.
- SPARQL (SPARQL Protocol and RDF Query Language) is commonly used to query Wikidata. SPARQL queries can be executed using the API.

## MediaWiki Action API
- The MediaWiki Action API provides a way to access and interact with MediaWiki-powered wikis programmatically.
- Designed to allow developers to perform various actions, retrieve data, and manipulate content on MediaWiki wikis.

### Documentation
- Official documentation for the MediaWiki Action API is available on the [MediaWiki website](https://www.mediawiki.org/wiki/API:Main_page).

### Endpoint
- The API endpoint is typically `https://www.mediawiki.org/w/api.php`.

### Actions
- The API supports a range of actions, including fetching page content, editing pages, searching, and more.
- Some actions may require authentication, and OAuth is commonly used for secure access.
