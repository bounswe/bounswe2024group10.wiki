# 1. Executive Summary 
## 1.1 Project Status
* We have decided on the community/topic which our application will be about. It is finance, since we have some of the group members which are a part of the community and helped developing other finance based applications.
* We have decided on the features we will add to our application which will give a fulfilling experience to the user. More info about it can be found on [draft of the forum](https://github.com/bounswe/bounswe2024group10/wiki/Draft-of-Forum) and [community features](https://github.com/bounswe/bounswe2024group10/wiki/Community-Features) pages.
* We have written many mock scenarios about the new features we want to add into our application.
* We have written requirements according to the features we want to add, common forum features and some standards we wanted to implement.
* We have designed mock-ups according to our requirements to determine how the UI would look.
* We have made database, class, use-case, sequence diagrams to determine how we would implement the backend.
* We have written the endpoints for user details, validating tokens, register & login.
* We have written the docker-compose file for our server.
* We have initialized the mobile application.
* We have done many deliverables which will be talked about in the 1.3 subsection.

## 1.3 List of Deliverables

### Web
* Register and login pages are fully functional. The user can create and login to its account and it can logout from its account. 
* There is a feed page which the feed can be sorted by date and trend. Currently, these data are embedded to the site and are mock.
* There is a bar for subforums and subforum page has been implemented. User can see all of the post, tags and comments. Currently, these data are embedded to the site and are mock and the page does not support nested comments. 
* The post page has been implemented. User can see all of the tags and comments. Currently, these data are embedded to the site and are mock.

### Mobile
* Register and login pages are fully functional. The user can create and login to its account and it can logout from its account. 
* There are three feed pages: "for you", "followed subforums", "follewed users". The feeds can be sorted by date, trend. Currently, these data are embedded to the site and are mock.
* There subforum page has been implemented. User can see all of the post, tags and comments. Currently, these data are embedded to the site and are mock and the page does not support nested comments. 
* The post page has been implemented. User can see all of the tags and comments. Currently, these data are embedded to the site and are mock and the page does not support nested comments.
* The user profile page has been implemented. Currently, these data are embedded to the site and are mock.
* The user portfolio & add portfolio page has been implemented. Currently, these data are embedded to the site and are mock.
* The asset page has been implemented. Currently, these data are embedded to the site and are mock.
* There is a search page which can search at popular, assets, subforums, etc. Currently, these data are embedded to the site and are mock.



# 2. Project Plan


# 3. Member Contributions
 
## 3.1 Mesut Melih Akpınar 
  




## 3.2 Yusuf Kağan Çiçekdağ
## 3.3 Oğuzhan Tuncer
## 3.4 Gülşen Şabak
## 3.5 Hüseyin Karataş
## 3.6 Ömer Faruk Erzurumluoğlu
## 3.7 Nazlıcan Aka 
## 3.8 Yasin Atlı
### Responsibilities
  * 
  * 
  *
  ### Main contributions
  *  
  *
  ### Code related issues
  | Task Name | Related issue |
  | --- | --- |
  | x | [#149]|
  | x | [#149]|
  | x | [#149]|
  | x | [#149]|
  ### Non-code related issues
  | Task Name | Related issue |
  | --- | --- |
  | x | [#149]|
  | x | [#149]|
  | x | [#149]|
  | x | [#149]|
  ### Pull requests ( created, merged, and reviewed)
  * 
  * 
  ### Additional information
## 3.9 Onur Kafkas

# 4. Evaluation of Tools
## 4.1. Diagrams
For creating the sequence diagrams we used the Mermaid language. Learning it was quite easy since the [tutorial](https://mermaid.js.org/syntax/sequenceDiagram.html) for creating sequence diagrams with it is really clear. Also the language itself is optimal for creating the sequence diagrams because the creator writes the codes downwards in the same order as the messages and replies as the diagram thus making it easy to follow the flow.

However, for creating the use case diagram and the class diagram we used draw.io since it was easier to handle the many connections/relations between elements by drawing it by hand, moreover creating more complex connection based diagrams is easier if the creator can see the big picture while creating the diagram because they can avoid mistakes better. 

## 4.2. Communication
Our main communication channel was Whatsapp because everyone can immediately see a message, which helps in urgent scenerios. We also used independent subgroup Whatsapp channels to communicate subgroup related things. Moreover, by listening to the feedback, we started using issues more actively, using them for discussion spaces helped us focus on topics clearly and follow the progress of each task.

## 4.3. Project Plan
For the project plan we used ProjectLibre. ProjectLibre makes adding tasks and interdependencies and seeing the order of tasks really easy. Moreover, being able to add tasks while seeing the chart itself makes it easier to follow the flow while creating it.

## 4.4. Backend Framework
We used Java Spring for our backend framework, decision was almost unanimous, because most members were more experienced in Java's class structure rather than Python's. Also the team members who are knowledgable in Java Spring were able to teach the other backend subgroup members' the ropes effectively.

## 4.5. Database
For the database MySQL was chosen unanimously over PostgreSQL thanks to its ease of use. Moreover, most members were more familiar with MySQL making operating with it better for the group.

## 4.6. Frontend
We used React for developing our web application's frontend. Our main reason for using React is its user-friendly developing environment 
.Moreover, React is supported by a large community, providing developers with extensive documentation, guides, and helpful resources. Additionally, numerous third-party libraries and tools further facilitate the development of React projects. Finally, React's JSX syntax offers an HTML-like structure, enhancing code readability and comprehensibility. This boosted our productivity and ensured consistent coding practices throughout the project.
## 4.7. Mobile

Also, we used react-native for our mobile application. React Native is a powerful framework for building cross-platform mobile applications, supported by a vast community and major industry players, resulting in a dynamic ecosystem and regularly updated libraries. Its component-based architecture allows for the modular development of mobile apps, ensuring reusability of components for cleaner and more maintainable code. This feauters of react-native have helped us a lot during the coding part of our mobile application.

### 4.8. Cloud Computer
We used DigitalOcean for our cloud computer. Thanks to DigitalOcean's 200$ gift card, we were able to rent a relatively good computer for running our application.

# 5. A summary of the customer feedback and reflections
During the Customer Presentation 1, Gülşen, Melih and Hüseyin were presenters. We have started to show our project with web, and then mobile part. 

Presentation was quite successful for our team. We have implemented many pages both in web and mobile parts. Therefore, we could be able to show the purpose of “Tradeverse”. Customers like the presentation totally. 

However, this presentation was our first presentation for the “Tradeverse”. As a result of this, we did not apply all the requirements and pages. Thus, we have some missing parts in our application.

Customers asked for more about comment part of the threads. Currently we have comments, utilized mock data, but, we have not implemented the comment on a comment. Customers asked about comment on comments feature, and we explained that we will implement this feature for the upcoming milestones. 
	
Another point Customers mentioned about is that she asked for bookmarking any thread or topic in the forum. We did not put bookmark option similar to like or unlike feature as a design choice. However, we implemented this by adding follow and unfollow mechanism. When users want to see more about one topic or a person, they can follow this topic or the person so that they can see the threads about the topic and the person. We have explained our implementation and logic of the bookmarking, and customers satisfied.
	
Lastly, Customers asked for semantic search, and told that we need to pay more attention to semantic search. We have not implemented semantic aspect of “Tradeverse”, but, it is in our future works. 
	
Overall, the presentation was quite fruitful, but we have some point to give attention from the feedback of the presentation.


