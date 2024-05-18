# 1. Executive Summary
## 1.1. Project Summary
The domain of our project, Animal Troove, is animals. In our app, people can create an account to share pictures of their pets, rare animals they encounter, or an animal  that they saw and want to learn what it is. In these posts users can add a location and what is more is that they can also add the name of the animal to the post, which will be used to store the post semantically using Wikidata API.

By using Wikidata API and utilizing semantic search, we can fetch interesting data about the animals, such as their diel cycle, speed, conservation status etc or find animals in a specific family. Moreover, when searching an animal, the posts containing animals that are in the same family also show up, enriching the learning experience.

## 1.2. Project Status
After the 2nd milestone, we changed the structure of the subteams. Since there was no need for a database team, we only had web frontend, mobile frontend and a backend group.

Unfortunately we weren't able to deploy the application for the 2nd milestone, but our team worked hard on it and managed to deploy the application which runs on a computer we rented from DigitalOcean.

Since the milestone, we have made improvements on the search such as being able see other animals and the posts in the same family as the main animal that is searched, and being able to search families and getting animals in that family.

We have also added post creation to our application as well. Registered users can now create a post by adding an animal name, which will be used to store the post semantically, location and a caption. Moreover registered users can comment, like and dislike the post, and all users will be able to see the comments on a post and the amount of likes and dislikes. And all users can see these posts in their home page.

Login and register functionalities were working before the 2nd milestone but we have also improved login by enforcing a strong password and keeping the password in hashed form for better security.

Registered users can also see their home page, which displays their posts.

## 1.Y. Functionalities of the Application

### Users can create an account by giving a username, e-mail, name and surname and password.
![resim](https://github.com/bounswe/bounswe2024group10/assets/123084352/25a84ab9-6257-44ab-849b-dca40aa8bc59)
### E-mail is checked if it is available.
![resim](https://github.com/bounswe/bounswe2024group10/assets/123084352/66d0bc2b-b157-4852-a0bf-e9971a5fb78b)
### E-mail has to be in valid form
![resim](https://github.com/bounswe/bounswe2024group10/assets/123084352/6af93d90-9473-4cb9-bfd3-6a43898c784b)
### Username is checked if it is available.
![resim](https://github.com/bounswe/bounswe2024group10/assets/123084352/52127f14-1d06-4df4-91d2-0a934957987f)
### Password must be secure enough
![resim](https://github.com/bounswe/bounswe2024group10/assets/123084352/64a2f20a-f571-42ed-a01e-fb6bfa537575)
### Users can log in with their credentials.
![resim](https://github.com/bounswe/bounswe2024group10/assets/123084352/d0344f56-d9d7-4552-8594-35fd3955da89)
### Users must enter the correct values
![resim](https://github.com/bounswe/bounswe2024group10/assets/123084352/9d268922-be9e-4795-87e9-abe18d5e1d03)
### Registered Users can create posts by entering a picture, caption, animal name and a location.
![resim](https://github.com/bounswe/bounswe2024group10/assets/123084352/8e36b5fa-5117-470f-ae15-cdf958bcfee5)
### Registered Users can (un)like a post
![resim](https://github.com/bounswe/bounswe2024group10/assets/123084352/3b7efdc7-392f-491f-99b4-14ed95e4ea81)
### Guest Users can not like a post
![resim](https://github.com/bounswe/bounswe2024group10/assets/123084352/858cfc14-8a67-445c-91f0-51afb8db6612)
### Registered Users can (un)dislike a post
![resim](https://github.com/bounswe/bounswe2024group10/assets/123084352/1d151f7f-fa5c-413d-af38-1098cfc65dca)
### Guest Users can not dislike a post
![resim](https://github.com/bounswe/bounswe2024group10/assets/123084352/874877ea-ae2c-4120-9852-a4961321aea0)
### Registered Users can (un)bookmark a post
![resim](https://github.com/bounswe/bounswe2024group10/assets/123084352/e123184f-e232-412e-a309-475ce48f151f)
### Guest Users can not bookmark a post
![resim](https://github.com/bounswe/bounswe2024group10/assets/123084352/7004cd31-2e27-4490-a8a9-b016715ea17e)


### Registered Users can comment on a post
![resim](https://github.com/bounswe/bounswe2024group10/assets/123084352/4f79de0b-b71d-4caf-996c-2fdd6ffd59fe)
### Guest Users can not comment on a post 
(Unfortunately the pop-up message says that they have commented succesfully, however they can not)
### All Users can see the comments on a post.
![resim](https://github.com/bounswe/bounswe2024group10/assets/123084352/c6087877-bc92-4262-99a3-f00f60ff7064)
### All users can search species on the search bar
![resim](https://github.com/bounswe/bounswe2024group10/assets/123084352/1a72ba43-963a-4cb1-8c2b-0c351f193a51)
### All users can search families on the search bar
![resim](https://github.com/bounswe/bounswe2024group10/assets/123084352/6dc83a54-d3b5-4861-8f9f-578ffc24563f)
### All users can see the feed
![resim](https://github.com/bounswe/bounswe2024group10/assets/123084352/17f5139b-b54e-4c6f-b147-d2bf41a7fb4c)
### Registered users can see their own page.
![resim](https://github.com/bounswe/bounswe2024group10/assets/123084352/a6df22f2-408d-4349-be7a-06d9a7f1ebb0)

## 1.3. Code and Release Tag

## 1.4. Instruction for Building and Deploying the App
## Installing project
To install the project: go to the desired location in your machine and run ' git clone https://github.com/bounswe/bounswe2024group10.git'. Alternatively, one can download the code zip folder.

## Project Structure
After going to the root level of the project, you can access the src folder there. src folder contains backend,frontend and mobile codes.
#### Running Frontend 
Go to web/animaltrove folder.
Run 'npm i' to install project dependencies.
After installing dependencies, run 'npm start' in order to start development server.
You can access the development server on your browser on localhost:3000

#### Running Mobile App 
Go to mobile/animaltrove folder.
Run 'npm i' to install project dependencies.
After installing dependencies, run 'npm start' in order to start development server.
Metro bundler will return a qr code for expo.
Install expo on your mobile phone and scan the given qr code, then app will be started on your device.

#### Running Backend 
Go to backend/animaltrove folder.
run 'mvn spring-boot:run'
Then you can access the backend api on localhost:8080


## Environment Variables
You need to set up these necessary environment variables to run the application. Go to the root of your project and create .env file to keep environment variables. Fill the .env file with these variable.
#### Spring Boot Settings
```
spring.application.name=animaltrove
spring.jpa.hibernate.ddl-auto=update
spring.datasource.url=jdbc:mysql://localhost:3306/AnimalTrove?useSSL=false&serverTimezone=UTC
spring.datasource.username=root
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
spring.jpa.show-sql=true
```

#### Frontend Environment Variables
```
baseUrl: http://localhost:8080
```

#### Mobile Environment Variables
```
baseUrl: http://10.0.2.2:8080
```

## docker-compose usage
Docker compose file helps us to build and run the Spring Boot project, React project and the MySQL database through volume and image composition. To run the application, multiple images for the apps should be composed into the docker-compose and run there.

### Building and running docker containers
```
docker-compose up --build
```

By default, started web application will be running on localhost:3000 and the spring application will be running of localhost:8080.

# Running the application online
Use that url to access the application: 165.22.95.135:3000

## 1.5. Documented API Functionalities

# API Documentation for RegisteredUserController

## Base URL
All API requests are made to:
```
/api/users
```

## Endpoints

### POST /register

This endpoint is used to register a new user.

#### Request

The request body must include a JSON object with the following properties:

- `userName` (string): The username of the user.
- `email` (string): The email of the user.
- `password` (string): The password of the user.
- `name` (string): The name of the user.
- `birthday` (date): The birthday of the user.
- `bio` (string): The bio of the user.
- `profilePicture` (byte array): The profile picture of the user.

#### Response

The response body returns a JSON object with the following properties:

- `success` (boolean): Indicates if the registration was successful.
- `message` (string): A message describing the result of the operation.

### POST /login

This endpoint is used to login a user.

#### Request

The request body must include a JSON object with the following properties:

- `userName` (string): The username of the user.
- `password` (string): The password of the user.

#### Response

The response body returns a JSON object with the following properties:

- `success` (boolean): Indicates if the login was successful.
- `message` (string): A message describing the result of the operation.
- `token` (string): The JWT token for the authenticated session.

### POST /details

This endpoint is used to get the details of a user.

#### Request

The request body must include a JSON object with the following properties:

- `username` (string): The username of the user.

#### Response

The response body returns a JSON object with the following properties:

- `success` (boolean): Indicates if the operation was successful.
- `message` (string): A message describing the result of the operation.
- `user` (object): The user object with all the details of the user.

## 1.6. Status of the Requirements

## 1.7. Deliverables

| Name | Status | Link |
| - | - | - |
| Use Case Diagram | Delivered | [Link](https://github.com/bounswe/bounswe2024group10/wiki/Use-Case-Diagram) |
| Sequence Diagram | Delivered | [Link](https://github.com/bounswe/bounswe2024group10/wiki/Sequence-Diagrams) |
| Class Diagram | Delivered | [Link](https://github.com/bounswe/bounswe2024group10/wiki/Class-Diagram) |
| RAM | Delivered | [Link](https://github.com/bounswe/bounswe2024group10/wiki/Responsibility-Assignment-Matrix) |
| Project Plan | Delivered | [Link](https://github.com/bounswe/bounswe2024group10/wiki/Project-Plan) |
| User Tests | Delivered | [Link](https://github.com/bounswe/bounswe2024group10/wiki/User-Tests) |
| Integration Tests | Delivered | [Link](https://github.com/bounswe/bounswe2024group10/wiki/Integration-Tests) |

## 1.8. Application Meetings

| Name | Link |
| - | - |
| Database-1 | [Link](https://github.com/bounswe/bounswe2024group10/wiki/Meeting-Notes#april-8-2024) |
| Frontend-1 | [Link](https://github.com/bounswe/bounswe2024group10/wiki/Meeting-Notes#april-19-2024) |
| Backend-1 | [Link](https://github.com/bounswe/bounswe2024group10/wiki/Meeting-Notes#april-21-2024---backend-meeting) |
| Database-2 | [Link](https://github.com/bounswe/bounswe2024group10/wiki/Meeting-Notes#april-21-2024) |
| Database-Backend | [Link](https://github.com/bounswe/bounswe2024group10/wiki/Meeting-Notes#april-24-2024) |
| Mobile-1 | [Link](https://github.com/bounswe/bounswe2024group10/wiki/Meeting-Notes#april-26-2024) |
| Frontend-2 | [Link](https://github.com/bounswe/bounswe2024group10/wiki/Meeting-Notes#may-9-2024---frontend-meeting) |
| Backend-2 | [Link](https://github.com/bounswe/bounswe2024group10/wiki/Meeting-Notes#may-11-2024---backend-meeting) 

## 1.9. Evaluation of Tools
### 1.9.1 Diagrams
For ER diagram we used lucas.app for generating the ER diagram. We tried to use its SQL generation by diagram feature but it did not work as we assumed. Since we tried to use this feature, our database implementation was flawed. Then, we fixed our ER diagram on lucas.app and wrote the SQL code by hand. At the near end we polished some of our mistakes.
  
For creating the sequence diagrams we used the Mermaid language. Learning it was quite easy since the [tutorial](https://mermaid.js.org/syntax/sequenceDiagram.html) for creating sequence diagrams with it is really clear. Also the language itself is optimal for creating the sequence diagrams because the creator writes the codes downwards in the same order as the messages and replies as the diagram thus making it easy to follow the flow.

However, for creating the use case diagram and the class diagram we used draw.io since it was easier to handle the many connections/relations between elements by drawing it by hand, moreover creating more complex connection based diagrams is easier if the creator can see the big picture while creating the diagram because they can avoid mistakes better. 

### 1.9.2. Communication
Our main communication channel was Whatsapp because everyone can immediately see a message, which helps in urgent scenerios. We also used independent subgroup Whatsapp channels to communicate subgroup related things. Moreover, by listening to the feedback, we started using issues more actively, using them for discussion spaces helped us focus on topics clearly and follow the progress of each task.

### 1.9.3. Project Plan
For the project plan we used ProjectLibre. ProjectLibre makes adding tasks and interdependencies and seeing the order of tasks really easy. Moreover, being able to add tasks while seeing the chart itself makes it easier to follow the flow while creating it.

### 1.9.4. Backend Framework
We used Java Spring for our backend framework, decision was almost unanimous, because most members were more experienced in Java's class structure rather than Python's. Also the team members who are knowledgable in Java Spring were able to teach the other backend subgroup members' the ropes effectively.

### 1.9.5. Database
For the database MySQL was chosen unanimously over PostgreSQL thanks to its ease of use. Moreover, most members were more familiar with MySQL making operating with it better for the group.

### 1.9.6. Frontend
We used React for developing our web application's frontend. Our main reason for using React is its user-friendly developing environment 
.Moreover, React is supported by a large community, providing developers with extensive documentation, guides, and helpful resources. Additionally, numerous third-party libraries and tools further facilitate the development of React projects. Finally, React's JSX syntax offers an HTML-like structure, enhancing code readability and comprehensibility. This boosted our productivity and ensured consistent coding practices throughout the project.

Also, we used react-native for our mobile application. React Native is a powerful framework for building cross-platform mobile applications, supported by a vast community and major industry players, resulting in a dynamic ecosystem and regularly updated libraries. Its component-based architecture allows for the modular development of mobile apps, ensuring reusability of components for cleaner and more maintainable code. This feauters of react-native have helped us a lot during the coding part of our mobile application.

### 1.9.7. Cloud Computer
We used DigitalOcean for our cloud computer. Thanks to DigitalOcean's 200$ gift card, we were able to rent a relatively good computer for running our application.

## 1.10. Team Management
Almost as soon as our teams were assigned, we have created our Whatsapp group in order to provide a fast and efficient communiacation inside our group. At the first stages of our project, we started having online Discord meetings where everyone available in the team would come and discuss our tasks and progress. Then, at the start of implementation stage, we divided our group into 4 subgropus, which are dealing with web frontend, mobile frontend, backend and database; where people can take part in one or more groups as well. Also the groups were not entirely seperate, some people were working in two groups, some of them work in one but support others, or at least help providing necessary communication between groups in order to make our progress in a parallel and compatible manner. During the implementation stage, some people from our database team started to take part in other groups, as these groups require more humanpower and we had more than enough people assigned to the databse team. In parallel of these subgroup creations, we also created Whatsapp groups for these subgroups as well, for providing more domain-specific, fast and efficient communication. Some groups also were able to meet face to face during the implementation stage, thus the more knowledgable members were able to jump start the process easier, since the less knowledgable members were able to watch the coding process first-hand.

Apart from these ways of communication, we were also active inside our GitHub repository as well. From the start of our project, we created and assigned issues for each other and discussed topics such as the current situation, up-to-dateness, how well and clear does the issue look, etc. under issue comments; while also providing support for some tasks (like installations, bug fixes, etc.) and gave practical solutions to each other. At first, we were not so active on our GitHub but after the first milestone, we realized that utilzing GitHub as a communication tool as well provides better trackability of our tasks and progress, as well as obtaining task-specific information in a faster and more detailed manner.

## 1.11. Challenges
From the start of our project till the end, we had some challenges. One of our first chalenges was the meeting scheduling and participation. As some people are working at somewhere where others can also have various other tasks, it was a bit difficult to find some time where everyone is available for a meeting. Also, as many people in our group live far away from the university, face-to-face meeting was almost impossible. As a solution, we had Discord meetings and tried to choose times so that a lot of group members would be available at that time.

A second challenge which we have faced was learning how to do the implementation. Some of our group members were experienced in software-related tasks like frontend, backend, etc. while some others does know much about these topics. As a result, the initial steps were usually done by those experienced ones while others learned about their domains by available resources on the Internet and also codes which were written by others inside the group. During this process, these experienced people guide others to provide a better understanding of what they are doing, and it was indeed quite helpful for them.

One of the biggest problems during the implementation was the time management of our tasks. As many people are busy with their tasks and responsibilities both inside and outside the school, it was hard to motivate ourselves for starting the implementation stage. As a result, things went on to the last minute and accordingly we were not able to fulfill all of our aimed objectives and some of them were missing. 


# 2. Member Contributions
## 2.1. Nazlıcan Aka
  ### 2.1.1. Efforts
| Task Name                                       | Related Issue |
| ---------------------------------------------- | ------------- |
| I have created Milestone - 2 to link our issues, and make easy to keep track of issues milestone to milestone.[here is the Milestone-2](https://github.com/bounswe/bounswe2024group10/milestone/2) | [related issue #55](https://github.com/bounswe/bounswe2024group10/issues/55) |
| I have added the first meeting note for the Frontend team. I have took notes during the meeting. | [here is the wiki page for frontend meeting 1](https://github.com/bounswe/bounswe2024group10/wiki/Meeting-Notes#april-19-2024) |
| I have created login and sign up pages for the web application. I have used React for the first time. Also, I have created new branch and push my code in there, then create a pull request. After merging main-web and login and sign-up pages, with Oğuzhan Tuncer and me took a look at my code and make changes and use the last version in the web application. Because we won' t use the login and sign up branch anymore, I have deleted the branch according to lead of Mesut Melih Akpınar| [here is the issue #58](https://github.com/bounswe/bounswe2024group10/issues/58) |
| Gülşen Sabak and me updated the previous RAM, we make sections and add new rows to cover all issues and tasks. Also, we made changes according to feedbacks coming from our teammates| [here is the issue and conversations #115](https://github.com/bounswe/bounswe2024group10/issues/115), [RAM](https://github.com/bounswe/bounswe2024group10/wiki/Responsibility-Assignment-Matrix) |
| After creating RAM, Gülşen Sabak and me created project plan using Project Libre. We have updated the plan, make necessary connections and assign dates and durations. Also, we have assign people to tasks. | [here is the issue #114](https://github.com/bounswe/bounswe2024group10/issues/114), [the pod file, it can be opened using Project Libre 352_2.pod](https://github.com/bounswe/bounswe2024group10/blob/main/352_2.pod), [here is the screenshots of Project Plan](https://github.com/bounswe/bounswe2024group10/wiki/Project-Plan)|
  ### 2.1.2. Challenges Faced
I wanted to learn about frontend, but I have no experience about any language or technology used in frontend. Therefore, I have leant about some basics needs for creating frontend, [here is the issue #70](https://github.com/bounswe/bounswe2024group10/issues/70). In addition to frontend, I did not have much knowledge about git and gitHub. So, I have gotten help from my teammates, Melih Akpınar halp me, [here is the issue #97](https://github.com/bounswe/bounswe2024group10/issues/97).
## 2.2. Melih Akpınar
  ### 2.2.1. Efforts
| Task                                               | Related                                     |
| -------------------------------------------------- | ------------------------------------------------- |
| Create communication channels for backend team.    |                                                   |
| Create Spring Boot project and initialize backend. | [#68](../issues/68)                               |
| Make Spring Boot configurations.                   | [#68](../issues/68)                               |
| Implement a mock Animal entity class as an example for issue [#81](../issues/81) to show my teammates how it's done. | [#81](../issues/81) |
| Split tasks and open issues for backend team       | [#81](../issues/81), [#82](../issues/82)          |
| Design backend structure.                          |                                                   |
| Implement register / login API.                    | [#81](../issues/81), [#82](../issues/82)          |
| Implement the very first version of the search API. | [#123](../issues/123)                             |
| Fix login endpoint bug detected by @OguzTNCR.      | [#102](../issues/102)                             |
| Implement password encryption and authentication token. |                                   |
| Fix CORS policy bug.                               |                                                   |
| Set up Digital Ocean droplet and add people's public SSH keys |                                   |
| Lead Backend Meeting 2 and take notes.             |                                                   |
| Distribute user-post interaction tasks between backend people and open issues | [#134](../issues/134), [#135](../issues/135), [#136](../issues/136), [#137](../issues/137) |
| Fix dockerization.                                 | [#144](../issues/144) |
| Implement endpoints related to in-app posts.       | [#134](../issues/134), [#159](../issues/159), [#160](../issues/160)                             |
| Implement feed API. | |
| Implement endpoints related to post-user interactions. | [#162](../issues/162), [#169](../issues/169), [#182](../issues/182)                              |
| Fixed and resolved conflicts between the codes written by backend team. |                   |
| Deliver all the front-end team's requests before the project presentation. | [#176](../issues/176), [#179](../issues/179), [#180](../issues/180) |
| Deployment to DigitalOcean                         |                                                   |
  ### 2.2.2. Challenges Faced
One challenge I encountered during the development process was related to the CORS policy of Spring, particularly when interfacing with the frontend. We Postman was getting responses successfully butbfrontend consistently encountered errors upon sending requests. This made harder to address the problem. Eventually, we identified that the CORS policy was restricting requests from the frontend, causing the errors. Adjusting the CORS configuration in Spring solved this problem.

At the start of the 3rd milestone, everyone was excited, but as time went on, some people became less active. This meant that important tasks were left undone or not done well, which could have made our project fall behind. As the leader of the backend team, I stepped in and take on extra work to keep the project moving forward. This included writing key parts of the code, fixing errors, and sorting out problems in our work. While this was tough and sometimes frustrating, it taught me important lessons.

I learned the importance of staying strong and flexible when facing problems. By taking charge and staying positive, I was able to keep the project on track. This experience also showed me how important good communication and leadership are. By talking regularly with my teammates, setting clear goals, and offering help, I was able to create a more cooperative and productive team.

In the end, overcoming these challenges helped me grow as a leader and ensured the project was completed successfully. It reminded me that hard work and teamwork are essential for success.

## 2.3. Yasin Atlı
  ### 2.3.1. Efforts
| Task Name | Link | Related Issue |
| - | - | - |
| Chechked uniqueness of attributes and corrected them. |   |  [#60](https://github.com/bounswe/bounswe2024group10/issues/60)  |
| Added some missing requirements |  | [#56](https://github.com/bounswe/bounswe2024group10/issues/56)  |
| Did a git research and documented it |  [Git Reasearch]( https://github.com/bounswe/bounswe2024group10/wiki/Git-Research )   |  [#57](https://github.com/bounswe/bounswe2024group10/issues/57) |
| Reviewed some pull requests | [PR #109](https://github.com/bounswe/bounswe2024group10/pull/109), [PR #96](https://github.com/bounswe/bounswe2024group10/pull/96) | N/A |
| Solved the branch incompatibility problem  | N/A | [#92](https://github.com/bounswe/bounswe2024group10/issues/92) |
| Created additional sequence diagrams | [Sequence Diagrams](https://github.com/bounswe/bounswe2024group10/wiki/Sequence-Diagrams)| [#76](https://github.com/bounswe/bounswe2024group10/issues/76) |
| Opened some pull requests | [PR #80](https://github.com/bounswe/bounswe2024group10/pull/80), [PR #90](https://github.com/bounswe/bounswe2024group10/pull/90), [PR #112](https://github.com/bounswe/bounswe2024group10/pull/112) | N/A |
| Created Login and Signup pages for the mobile application | [Corresponding pull request](https://github.com/bounswe/bounswe2024group10/pull/90) | [#85](https://github.com/bounswe/bounswe2024group10/issues/85) |
| Created the Main page for the mobile application | [Corresponding pull request](https://github.com/bounswe/bounswe2024group10/pull/90) | [#85](https://github.com/bounswe/bounswe2024group10/issues/91) |
| Fixed UserGestureHandler error on mobile app. |  |  [#107](https://github.com/bounswe/bounswe2024group10/issues/107) |
| Fixed Unique key error on mobile app. |  | [#107](https://github.com/bounswe/bounswe2024group10/issues/107)  |
| Created the Post Details page for the web application | [Corresponding pull request](https://github.com/bounswe/bounswe2024group10/pull/80) | [#62](https://github.com/bounswe/bounswe2024group10/issues/62) |

  ### 2.3.2. Challenges Faced
  Programming for mobile and frontend, which I had never done before, brought along a plethora of challenges for me. To overcome these challenges, I had to delve deep into research. Despite the difficulties, this experience has been valuable for me.

   I resolved the inconsistency issue in the branches by learning and utilizing GitHub's revert feature, bringing our branch back to its intended state. Additionally, I fixed the userGestureHandler error in our mobile application by importing the react-native gesture handler library and making necessary adjustments in the application file. This error had been a significant source of distraction for us, and finding the solution relieved not only myself but also my fellow team members. When connecting our mobile application to the backend, we encountered a CORS error, which we resolved by connecting it to the API URL specific to mobile, thus addressing the CORS issue.

## 2.4. Yusuf Kağan Çiçekdağ
  ### 2.4.1. Efforts
| Task Name | Link | Related Issue |
| - | - | - |
| Fixed the Mobile App Initialization Issue | [#67 (Spring Boot)](https://github.com/bounswe/bounswe2024group10/issues/67) | [#54](https://github.com/bounswe/bounswe2024group10/issues/54) |
| Initialized Spring Boot and React Native (Expo) on my computer, helped other teammates for the initialization steps | N/A | [#67 (Spring Boot)](https://github.com/bounswe/bounswe2024group10/issues/67), [#53 (React Native)](https://github.com/bounswe/bounswe2024group10/issues/53) |
| Created MyProfile and Post pages for mobile application | [Corresponding pull request](https://github.com/bounswe/bounswe2024group10/pull/112) | [#86](https://github.com/bounswe/bounswe2024group10/issues/86) |
| Reviewed some pull requests | [PR #105](https://github.com/bounswe/bounswe2024group10/pull/105), [PR #106](https://github.com/bounswe/bounswe2024group10/pull/106), [PR #121](https://github.com/bounswe/bounswe2024group10/pull/121) | N/A |
| Solved the "Android network error" with Gülşen Sabak | N/A | [#125](https://github.com/bounswe/bounswe2024group10/issues/125) |
| Implemented "Search" function for mobile application with Gülşen Sabak and Hüseyin Karataş, connected it with our backend search endpoint | [Corresponding contribution](https://github.com/bounswe/bounswe2024group10/commit/c485927177b5e16c0f6cb91bc8e6145410bf5488) | [#123](https://github.com/bounswe/bounswe2024group10/issues/123) |
| Created the initial version of the ER diagram | [March 29 Meeting](https://github.com/bounswe/bounswe2024group10/wiki/Meeting-Notes#march-29-2024) | N/A |
| Opened some pull requests | [PR #96](https://github.com/bounswe/bounswe2024group10/pull/96), [PR #124](https://github.com/bounswe/bounswe2024group10/pull/124) | N/A |
| Initialized main-mobile branch | [Branch initialization-Part 1](https://github.com/bounswe/bounswe2024group10/commit/f254480050df5894280222b2c294c1ea0ba00980), [Branch initialization-Part 2](https://github.com/bounswe/bounswe2024group10/commit/810332eb2d87611e183a7d11e644f2103d575540), [Branch initialization-Part 3](https://github.com/bounswe/bounswe2024group10/commit/bc255917774147357a59a5d880754d807cd02ac4) | N/A |
| Opened mobile-main branch | [mobile-main branch](https://github.com/bounswe/bounswe2024group10/tree/mobile-main) | N/A |
| Fixed a typo at database-main branch | [Branch Activity](https://github.com/bounswe/bounswe2024group10/activity?ref=database-main) | N/A |
| Helped Gülşen Sabak and Hüseyin Karataş for writing the README file | [README file](https://github.com/bounswe/bounswe2024group10/blob/main/README.md) | [#127](https://github.com/bounswe/bounswe2024group10/issues/127) |
| Wrote my contributions to the Milestone 2 Report | [Milestone 2 Report](https://github.com/bounswe/bounswe2024group10/wiki/Milestone‐2-Report) | [#128](https://github.com/bounswe/bounswe2024group10/issues/128) |
  ### 2.4.2. Challenges Faced
Due to my curiosity about mobile and backend, I took part in both teams, however as we have started the implementation stage later than expected and the mobile application issues took more time than I have expected, I was not able to actively participate in the backend team and took an active role in the mobile team instead. Also, learning the main logic of React Native was arduous for me, as I took a false approach at first. Later, I got used to React Native. Thanks to Yasin Atlı, Gülşen Sabak and Hüseyin Karataş, I was able to adapt to mobile team and the main logic of doing frontend easier.

Another big issue of mine was connecting the mobile frontend to the backend server, which the team has spend lots of time onto. In the web application, sending request directly to the localhost (127.0.0.1) was working well, but it surprisingly did not work when it came to the mobile application. Later I have learned that we should have used 10.0.2.2 rather than 127.0.0.1 and also after fixing an https request with an http one, it eventually worked.
## 2.5. Ömer Faruk Erzurumluoğlu
  ### 2.5.1. Efforts
| Task Name | Link | Related Issue |
| - | - | - |
| Write the ER Diagram | [ER Diagram](https://lucid.app/lucidchart/559c5d84-72e2-4d6e-97c8-a68ab0a7af72/edit?invitationId=inv_9f643780-4452-4007-b33e-8c694b832640&page=0_0#) | [#69](https://github.com/bounswe/bounswe2024group10/issues/69), [#76](https://github.com/bounswe/bounswe2024group10/issues/76) |
| Write the code for initializing the database | [Branch](https://github.com/bounswe/bounswe2024group10/tree/database-main) | [#73](https://github.com/bounswe/bounswe2024group10/issues/73) |
| Write the classes | [#106](https://github.com/bounswe/bounswe2024group10/pull/106) | [#81](https://github.com/bounswe/bounswe2024group10/issues/81) |
| Write classes for query portability | [#106](https://github.com/bounswe/bounswe2024group10/pull/106) | [#81](https://github.com/bounswe/bounswe2024group10/issues/81) |
| Docker and Deploy | None | [#98](https://github.com/bounswe/bounswe2024group10/issues/98) |
| Find and Changed Some Requirements | None | None |

  ### 2.5.2. Challenges Faced
While writing the classes for database implementation, I realized we did our whole ER diagram and SQL wrong. Since the ER diagram is required for progress of the database and backend, I sit through and fixed the ER diagram, rewrite the SQL code and wrote all of the classes in nearly 24 hours. It was a though process but since I was able to done it in time, we were able to progress in backend. I nearly had no idea about how to write the dockerfile and docker-compose.yml. Someone in our group wrote the Spring part of the dockerfile but we needed to connect it to a database. I was sure that the answers were given by the ChatGPT was right but after a lot of hours and some hysterics, I realized it gave me wrong answers. I looked at some examples and were able correct it. After that I tried to deploy but I could not. Since I did not speak with the forend, I did not know about npm run and threw away many hours. Some of colleagues were able to fix the issues though.
   
## 2.6. Onur Kafkas
  ### 2.6.1 Top 3 most important issues
  * [#136](https://github.com/bounswe/bounswe2024group10/issues/136) - Like/dislike endpoints
  * [#153](https://github.com/bounswe/bounswe2024group10/issues/153) - Dislike adaptation
  * [#172](https://github.com/bounswe/bounswe2024group10/issues/172) - Post class constructor bug


  ### 2.6.2 Top 3 pull requests
  * [#152](https://github.com/bounswe/bounswe2024group10/pull/152) - Controller, request, response, service implementation for like.
  * [#163](https://github.com/bounswe/bounswe2024group10/pull/163) - Like/dislike fix
  * [#175](https://github.com/bounswe/bounswe2024group10/pull/175) - Fix post/username issue


  ### 2.6.3 Contributions
  I implemented the like and dislike functions by myself for the backend. I coded all their required spring files (controller, service, request, 
  response, repository). I also coded all the same files for their unlike and undislike versions. I fixed an issue related to post creation. I altered 
  its parameters and general related functionality.

  I also helped with a few postman tests related to post creation. I co-analyzed bugs that my teammates had found. We encountered an issue related to the 
  post endpoint that made us reconsider the database. The team decided to change the endpoint code and keep the database as is.

  ### 2.6.4 Challenges faced
  The number of files required only for a single (like) functionality is very high when using Spring-boot. The connection between all these files and 
  configuring all function parameters to be compatible with each other when importing other files were not easy to keep track of. Although the request 
  and response files were pretty straightforward, the controller and especially the service were a bit more complicated. The functions within them 
  required more care as I received build errors several times during the process, at the end of which I finally got the errorless docker build.


  

  


## 2.7. Hüseyin Karataş
  ### 2.7.1. Efforts
| Task Name | Related Issue / PR |
| - | - |
| Reviewed some issues and renamed them properly. | [#28](../issues/28) |
| Contributed to the login and signup logic in the mobile app. | [#76](../issues/76)|
| Opened some pull requests | [#131](https://github.com/bounswe/bounswe2024group10/pull/131) |
| Created some issues | [#132](../issues/132), [#53](../issues/53), [#55](../issues/55) |
| Initialized the react web application. | [#52](../issues/52)|
| Created the profile  page and profile settings page for the web application | [#61](../issues/61) |
| Connected Login and Signup Screens in web app to the backend endpoints | [#103](../issues/103) |
| Added instructions for running the applications into the [readme.md file](https://github.com/bounswe/bounswe2024group10)|[#127](../issues/127)|
| Contributed to the searching logic in the mobile app. |[#123](../issues/123) |
  ### 2.7.2. Challenges Faced
Version Control and Collaboration: Managing code changes and collaborating with my team was challenging since I have not worked on such team in which every team member edits the same repository. Some Conflicts and unexpected git errors have occured during development process.
## 2.8. Ali Bartu Konca
  ### 2.8.1. Efforts
| Task Name | Link | Related Issue |
| - | - | - |
| Created the sequence diagrams with the contributions of Yasin Atlı | [Diagram](https://github.com/bounswe/bounswe2024group10/wiki/Sequence-Diagrams) | [Related Issue](https://github.com/bounswe/bounswe2024group10/issues/76) |
| Helped Oğuzhan Tuncer create the use case diagram | [Diagram](https://github.com/bounswe/bounswe2024group10/wiki/Use-Case-Diagram) | [Related Issue](https://github.com/bounswe/bounswe2024group10/issues/76) |
| Created the class diagram | [Diagram](https://github.com/bounswe/bounswe2024group10/wiki/Class-Diagram) | [Related Issue](https://github.com/bounswe/bounswe2024group10/issues/76) |
| Wrote the executive summary part of the report | [Report](https://github.com/bounswe/bounswe2024group10/wiki/Milestone%E2%80%902-Report) | [Related Issue](https://github.com/bounswe/bounswe2024group10/issues/128) |
| Coded some of the relations, these relations are mentioned in the comments of the issue, in the database | [Database](https://github.com/bounswe/bounswe2024group10/blob/main/src/backend/animaltroove/DBSQL/DB.sql) | [Related Issue](https://github.com/bounswe/bounswe2024group10/issues/69) |
| Created the fields in the database with Gülşen Sabak and Ömer Faruk Erzurumluoğlu | [Database](https://github.com/bounswe/bounswe2024group10/blob/main/src/backend/animaltroove/DBSQL/DB.sql) | [Related Issue](https://github.com/bounswe/bounswe2024group10/issues/50) |
| Written the SPARQL queries for the search function and helped Melih Akpınar implement them | [Search Service](https://github.com/bounswe/bounswe2024group10/blob/backend-main/src/backend/animaltroove/src/main/java/com/bounswe2024group10/animaltroove/service/SearchService.java) | [Related Issue](https://github.com/bounswe/bounswe2024group10/issues/100) |
| Reviewed and modified Melih Akpınar's pull request for the search endpoint | [Pull Request](https://github.com/bounswe/bounswe2024group10/pull/116) | N/A |
| Opened a branch for some changes for the search functionality | [Branch](https://github.com/bounswe/bounswe2024group10/tree/bartukonca-search-1) | N/A |
| Opened a pull request for updating the query with Hüseyin Karataş | [Pull Request](https://github.com/bounswe/bounswe2024group10/pull/121) | [Related Issue](https://github.com/bounswe/bounswe2024group10/issues/123) |
  ### 2.8.2. Challenges Faced
Beginning the implementation stage was difficult for me since I don't have any experience in these fields, so I decided to enter the database subgroup because it seemed the easiest to learn and implement. However, I also didn't take the course on databases as well, which caused me to lag behind a bit. Moreover, following my team was also difficult when making certain implementation decisions because I had no idea about the pros and cons of each decision. But thankfully my team was understanding and they shared resources for learning these topics, and coding together face to face also helped me follow the process and ask questions and understand greatly.



## 2.9. Gülşen Sabak
  ### 2.9.1. Efforts
| Task Name | Related issue |
| --- | --- |
| Nazlıcan Aka and me updated the previous Project Plan via using Project Libre. We assign dates and durations. | [#149](https://github.com/bounswe/bounswe2024group10/issues/149) |
| Nazlıcan Aka and me updated the previous RAM, we add new rows to cover all tasks. | [#150](https://github.com/bounswe/bounswe2024group10/issues/150)  |
| I have created the user test template to fit user tests in a scale. | [#156](https://github.com/bounswe/bounswe2024group10/issues/156) |
| I have wrote all user tests. | [#151](https://github.com/bounswe/bounswe2024group10/issues/151) | 
| I have created the integration test template to fit integration tests in a scale.. | [#177](https://github.com/bounswe/bounswe2024group10/issues/177) |
| I have wrote all integration tests. | [#170](https://github.com/bounswe/bounswe2024group10/issues/170) |
| I have created User Profile Screen for mobile. | [#157](https://github.com/bounswe/bounswe2024group10/issues/157)  |
| Yasin Atlı and me have created service response constants for mobile. | [#167](https://github.com/bounswe/bounswe2024group10/issues/167)  |
| I have helped Nazlıcan Aka for Milestone 3 updates | [#141](https://github.com/bounswe/bounswe2024group10/issues/141)  |
| Opened pull request | [#158](https://github.com/bounswe/bounswe2024group10/pull/158) |
| Review pull request | [#168](https://github.com/bounswe/bounswe2024group10/pull/168) |
| Wrote my contributions to the Milestone 3 Report | [#194](https://github.com/bounswe/bounswe2024group10/issues/194) |

### Challenges Faced:
In that milestone, I have faced some little challenges. Actually, since I have practiced creating a Screen too much, I have not be challenged in that part. However, at the begining writing service response is a little bit confusing for me. After, I understand the specific logic behind it, I understand how to write them. In addition, writing integration tests is a little bit hard for me, since I was not sure about how to write them. I have searched it in the internet. Also, I have checked previous years integration tests. After these ones, I got how to write them, and I have created tests. 

### Github Links for issues, pull requests and wiki documentation:
* I have created Screens in mobile part. I just pushed the code for Screens. I didn't create pull request for all of them. Also, at the begining of the milestones, I was working on database part. Because of that, I don't have too much pull requests.
Also, in general, I have commited and pushed the changes to side branches not directly main. Because of that, my contribution may seem little, but in actual it is not. Also, I have reviewed some pull requests.
  * These are the link for my pull requests. [#158](https://github.com/bounswe/bounswe2024group10/pull/158) and [#109](https://github.com/bounswe/bounswe2024group10/pull/109)
  * These are the link for pull requests that are reviewed by me. [#168](https://github.com/bounswe/bounswe2024group10/pull/168) and [#90](https://github.com/bounswe/bounswe2024group10/pull/90)

* I think the 3 most important issues are these ones: 
  * I think, all type of tests are important for that milestone. I wrote all of th euser tests for milestone. [#151](https://github.com/bounswe/bounswe2024group10/issues/151)
  * Tests are important for that milestone. I wrote all of the integration tests for milestone. [#170](https://github.com/bounswe/bounswe2024group10/issues/170)
  * I think, writing service response constants are important. Without them we cannot implement the mobile correctly. [#167](https://github.com/bounswe/bounswe2024group10/issues/167)  

* Wiki documentation:

## 2.10. Oğuzhan Tuncer
  ### 2.10.1. Efforts
| Task Name | Link | Related Issue |
| - | - | - |
Attended and moderated the web meeting. Initialized and planned the project. Created some subtasks and assigned them to web development team with the help of Hüseyin Karataş.| |[#58](../issues/58), [#59](../issues/59), [#61](../issues/61), [#62](../issues/62) |
Implemented the PostCard component. Even though it was not required for this milestone it is a key component in our project and will be used frequently. |[#75](../pull/75) |[#59](../issues/81) |
Revised the LoginSignUp page with Nazlıcan Aka since we need more fields in the signup part. Also added styling to improve the user interface. | |[#103](../issues/103) |
Tested the api/users/login and api/users/register and reported the bugs to the back-end team. This way we were able to debug our code in a fast manner. | |[#102](../issues/102) |
Researched the annotation for the CORS policy. This way we solve the CORS issue in our server. |[#118](../pull/118) | | 
Wrote the dockerfile for the web and work on the deployment. Also worked on the deployment of the the backend to the digitalocean. | | [#132](../issues/132)|




  ### 2.10.2. Challenges Faced
I faced with the CORS policy issue in our server. So I had to do a research for the annotation to be used in the back-end server. Also testing and debugging the endpoints were challenging and took my time. Additionally the dockerfile and the deployment process was very hard since I have no prior experience on them. I believe that deployment was very hard and took a lot of time to learn and solve the problems we faced with .


Prepared by: Ali Bartu Konca 2021400177