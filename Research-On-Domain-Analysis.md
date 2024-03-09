## Web Application Development
* Web application development is defined as creating software and web-based applications that run on a web server and can be accessed over the internet using web browsers. This process involves designing, developing, testing, and deploying web-based systems that allow users to interact with data and perform tasks online.

### Links:
* You can look this [youtube](https://www.youtube.com/watch?v=Qr4QMBUPxWo) link for further information about python web applicatin development 
* For general knowledge you can look this [youtube](https://www.youtube.com/watch?v=gQojMIhELvM&list=PLoYCgNOIyGAB_8_iq1cL8MVeun7cB6eNc) tutorial

## Mobile Application Development
* Mobile app(lication) development is the process used to create software for smartphones, tablets, and mobile devices. The overall process includes writing code to create the software and designing the app.
* The major points of mobile application is to design the software compatible with mobile phones' infrastructure such as battery, hardware, operating system (which is usually Android or iOS), etc.

### Links:
* A brief explanation about mobile app development can be found [here](https://buildfire.com/understanding-mobile-app-development-lifecycle/).



# Linked Data

**Linked Data** is structured data interlinked with other data, making it more useful through queries on the internet. It builds upon standard Web technologies such as HTTP, RDF, and URIs. Instead of merely displaying web pages and data for human readers, linked data extends them to be visible and share information in a way that can be read automatically by computers.

## Purpose, Vision

One of the visions of the linked data concept is for the Internet to become a global database, making interconnected data widely accessible.

## Structure

Linked data is represented by a graph data structure, providing more flexibility at the entity level compared to tabular data representation. Google has Knowledge Graph, and Facebook has OpenGraph for this purpose.

## RDF

**RDF**, which stands for Resource Description Framework, is a framework for representing information on the web. It is a specification developed by the World Wide Web Consortium (W3C) for describing resources on the web in a machine-readable way. Note that not every website on the internet might adopt RDF standards.

Linked data concept is built upon RDF triples. An RDF triple follows the Subject - Predicate - Object pattern:

- A. Painter painted A Nice Day
- A Painter has the gender female


![](https://drive.usercontent.google.com/download?id=1peXWCnV3SYh-_KQAe5T_ikkhTVj8h7E3)

For relations and results to be meaningful, each node should be unique so that two different clients will not see different results related to that node.

![](https://drive.usercontent.google.com/download?id=1T-1jnxfPrXyyGp7bvLC3l5tM6vxR6PZK)

Every authority has a unique universal resource identifier (URI). Checking [Virtual International Authority File (VIAF)](https://viaf.org/), we can see that all authorities have a unique ID.

**Triple Store** is a purpose-built database to store RDF triples.

**SPARQL** is the language to query and retrieve RDF triples.

![](https://drive.usercontent.google.com/download?id=1sewvsSfkqgDVClhjaoeLluHU0oJdK7P_)

## Additional Notes

Note that no single entity owns or controls all Linked Data. It's a collaborative effort of organizations, individuals, and institutions. By using RDF, websites can provide structured and semantically rich data, enabling better interoperability between different systems and applications.
