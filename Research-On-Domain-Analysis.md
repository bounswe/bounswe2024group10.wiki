# Web Application Development
### Abstract
* Web application development is defined as creating software and web-based applications that run on a web server and can be accessed over the internet using web browsers. This process involves designing, developing, testing, and deploying web-based systems that allow users to interact with data and perform tasks online.

### Details
* A web application is an interactive program that runs on a web server and is accessed through a web browser. A web app is built so that the user interface provides data back to the development team that designed it. This data offers insights into customer interests, usage, and preferences that can prove invaluable to product and marketing strategies. The data can also inform optimization and other client-centered aspects of the mobile app or desktop applications.

* A big difference between web applications and webpages is that user experience dictates web application design. Traditional web design is based on server-side programmers making decisions about what might enhance usability. In contrast, a web application has an [application program interface (API)](https://www.upwork.com/resources/apis-for-mobile-apps) that takes in large-scale data from the user side and then funnels that information into automation.

* For example, if a company has implemented an e-commerce web application that can track and report on which products a potential customer lingered over the longest, similar items can be suggested by the web application the next time the customer logs in. If that same company only had a website, the user’s experience would be based on what was available to every customer: a static and standardized set of options.

* Most mobile applications that appear on smartphones are web apps. Here’s a brief list of common web applications:

  *  Facebook, Instagram, Twitter, and other social media platforms
  *  Gmail, Yahoo, AOL, and any web-based email programs
  * Any self-service customer portal
  * Query sites, such as Quora and Google

* It’s important to note the [distinctions that exist between native web apps and mobile apps](https://www.upwork.com/resources/native-hybrid-web-app-differences). Mobile apps live on the device and are designed to run on a specified platform (such as iOS or Android). Examples would include Facebook Messenger and Google Maps. A Google search that takes you directly to the internet browser would be an example of a web app, while Google Maps is a mobile app.

* Remember that web applications are all about input, and traditional sites are all about output. If you want customers to enter their information, you’re likely looking at a web application. If you just want customers to read static information that they don’t contribute to as a user, a webpage might better suit your business needs.

* Developing a web app is all about setting goals for the app’s purpose. What need does the app fulfill? The user interface should be designed with that answer in mind. Information about the consumer will come from the user interface, so developers should design the app to receive and respond to that information. Web development entails tasks like:

  * Making sure the web app offers compatibility with both Android and iOS
  * Identifying life cycle and optimization metrics
  * Building an intelligent, iterative user interface

### Progressive web applications
* Progressive web applications are a newer type of web application which behaves like and often outperforms native applications. They are web applications which follow a slightly different methodology, and involve an additional set of technologies such as service workers, manifests, push notifications. Progressive web applications can be downloaded to your device, and stored on your homescreen which makes them accessible, and ’native-like’, and unlike web applications they can be accessed and used offline.



### Links:
* You can look this [youtube](https://www.youtube.com/watch?v=Qr4QMBUPxWo) link for further information about python web applicatin development 
* For general knowledge you can look this [youtube](https://www.youtube.com/watch?v=gQojMIhELvM&list=PLoYCgNOIyGAB_8_iq1cL8MVeun7cB6eNc) tutorial

# Mobile Application Development
* Mobile app(lication) development is the process used to create software for smartphones, tablets, and mobile devices. The overall process includes writing code to create the software and designing the app.
* The major points of mobile application is to design the software compatible with mobile phones' infrastructure such as battery, hardware, operating system (which is usually Android or iOS), etc.

### Links:
* A brief explanation about mobile app development can be found [here](https://buildfire.com/understanding-mobile-app-development-lifecycle/).






# Linked Data

**Linked Data** is structured data interlinked with other data, making it more useful through queries on the internet. It builds upon standard Web technologies such as HTTP, RDF, and URIs. Instead of merely displaying web pages and data for human readers, linked data extends them to be visible and share information in a way that can be read automatically by computers.

### Purpose, Vision

One of the visions of the linked data concept is for the Internet to become a global database, making interconnected data widely accessible.
Note that no single entity owns or controls all Linked Data. It's a collaborative effort of organizations, individuals, and institutions. By using RDF, websites can provide structured and semantically rich data, enabling better interoperability between different systems and applications.

### Structure

Linked data is represented by a graph data structure, providing more flexibility at the entity level compared to tabular data representation. Google has Knowledge Graph, and Facebook has OpenGraph for this purpose.

### RDF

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

### Additional Notes / Examples
Below is a simplified example of an HTML5 code snippet for a biography page that adopts RDF principles using JSON-LD (Json Linked Data)

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Biography Page</title>
  <script type="application/ld+json">
    {
      "@context": "https://schema.org",
      "@type": "Person",
      "name": "John Doe",
      "birthDate": "1990-01-15",
      "birthPlace": {
        "@type": "Place",
        "name": "Cityville, USA"
      },
      "alumniOf": {
        "@type": "CollegeOrUniversity",
        "name": "University of Example"
      },
      "jobTitle": "Web Developer",
      "worksFor": {
        "@type": "Organization",
        "name": "Example Company"
      },
      "description": "John Doe is a web developer with a passion for creating interactive and user-friendly websites.",
      "image": "john-doe.jpg"
    }
  </script>
</head>
<body>
  <header>
    <h1>John Doe</h1>
  </header>

  <section>
    <h2>About Me</h2>
    <p>John Doe is a web developer with a passion for creating interactive and user-friendly websites.</p>
  </section>

  <section>
    <h2>Biographical Information</h2>
    <ul>
      <li><strong>Birth Date:</strong> January 15, 1990</li>
      <li><strong>Birth Place:</strong> Cityville, USA</li>
      <li><strong>Alma Mater:</strong> University of Example</li>
    </ul>
  </section>

  <section>
    <h2>Professional Details</h2>
    <ul>
      <li><strong>Job Title:</strong> Web Developer</li>
      <li><strong>Works For:</strong> Example Company</li>
    </ul>
  </section>

  <section>
    <h2>Image</h2>
    <img src="john-doe.jpg" alt="John Doe">
  </section>
</body>
</html>
```

# API Use and Development

API stands for Application Programming Interface. It is a set of rules and protocols that allow one software application to interact with another.

APIs play a crucial role in enabling isolated systems and software to work together.

### Types of APIs

1. **RESTful APIs:**

   REST stands for Representational State Transfer. It uses standard HTTP methods such as GET, POST, DELETE, etc. Currently, RESTful APIs are the most popular type for web and mobile applications due to their simplicity and scalability.

2. **GraphQL APIs:**

   GraphQL provides clients with the option to retrieve only the data they need, offering more flexibility than REST APIs. It is also more efficient and reduces over-fetching.

3. **Authentication APIs:**

   Authentication APIs simplify the authentication and authorization process for applications.

4. **Payment APIs:**

   APIs that provide a set of functions and methods for online payments. Developers can integrate online payment systems into their mobile or web applications. Examples include Stripe and PayPal APIs.

To utilize a REST Api, we should send request to server which serves the API we want to use. Let us dive deeper to api request:

### REST API Request

A REST (Representational State Transfer) API request is typically composed of several componenst. Here are the key components of a REST API request:

1. **Endpoint (URL):**
   - **Definition:** The URL that uniquely identifies the resource or service the client wants to interact with.
   - **Example:** `https://api.example.com/users`
   - **Example:** `https://api.example.com/profile`
   - **Example:** `https://api.example.com/items/493827`
   - **Example:** `https://api.example.com/items?name=fridge&minPrice=2000`

2. **HTTP Method (Verb):**
   - **Definition:** Type of operation the client wants to perform on the resource. Common HTTP methods include GET, POST, PUT, PATCH, and DELETE.
   - **Example:** `GET` to retrieve data, `POST` to create a data on the resource, `PUT` or `PATCH` to update an existing resource, and `DELETE` to remove a resource.

3. **Headers:**
   - **Definition:** Additional information sent with the request, typically in the form of key-value pairs. Headers can include authentication tokens, content types, and more.
   - **Example:** 
     ```http
     Authorization: Bearer your_access_token (With this token, API can detect that client is authenticated so it performs the operations client asked.)
     Content-Type: application/json
     ```

4. **Parameters (Query Parameters or Path Parameters):**
   - **Definition:** Additional data sent with the request to modify the request or filter the response. Parameters can be included in the URL (query parameters) or within the URL path (path parameters). API can internally resolve this path parameters and performs the operations based on this query parameters.
   - **Example (Query Parameters):** `https://api.example.com/users?role=admin (**Meaning: Get the users which have admin role)`
   - **Example (Path Parameters):** `https://api.example.com/users/{id}  (**Meaning: Get the user with the given id)`


5. **Request Body:**
   - **Definition:** Contains data that the client wants to send to the server, typically used in `POST`, `PUT`, and `PATCH` requests. The format of the data (e.g., JSON or XML) is specified in the `Content-Type` header.
   - **Example:** `POST` Request that creates a new user:
     ```json
     {
       "username": "john_doe",
       "email": "john@example.com",
       "password": "secretpassword"
     }
     ```

6. **Authentication:**
   - **Definition:** Information used to authenticate the client's identity. Common methods include API keys, OAuth tokens, or basic authentication.
   - **Example:** Using an API key:
     ```http
     Authorization: ApiKey your_api_key
     ```

These components define the main structure and purpose of the REST API requests. The server processes the requests based on these given components and returns an appropriate response.


### Examples of a REST API Usage (JSONPlaceholder)

Here are some examples of using REST API, using the <a href="https://jsonplaceholder.typicode.com/" target="_blank" >JSONPlaceholder API</a> , which is an extremely basic mock API built for testing and learning purposes. Each endpoints below will send `GET` requests to the API. Click to see API responses for requests.

[Get all posts](https://jsonplaceholder.typicode.com/posts)

[Get post with postId:4](https://jsonplaceholder.typicode.com/posts/4)

[Get all comments](https://jsonplaceholder.typicode.com/comments)

[Get the comments belonging the post with id 1](https://jsonplaceholder.typicode.com/comments?postId=1)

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
