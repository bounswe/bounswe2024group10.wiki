# Project Status Summary

## Overview

Tradeverse Forum is a web application designed to facilitate discussions on financial news, analyses, and related topics. It provides users with a collaborative platform to share insights and engage in interactive discussions about various financial assets, aided by real-time data.

## Current Status

The Tradeverse project is successfully deployed and operational. The following functionalities have been implemented:

- **User Registration and Authentication**: Users can register and log in securely using JWT-based authentication.
- **Interactive Features**:
  - Users can create posts, comment, like/dislike, and interact with others' content.
  - Users can annotate posts and comments using the W3C Annotation Standard.
  - Annotations are displayed on the right side of the screen, allowing users to view and interact with them.
  - When a user mentions a stock in their post, an interactive chart showing recent price changes is displayed. This enhances posts with real-time stock data visualization.
- **User Profiles and Portfolios**:
  - Users can create and manage a personal portfolio.
  - Profiles include customizable user information and user types selected during registration.
  - User types include: Beginner, Day Trader, Investor, Finance Enthusiast, and Finance Analyst.
- **Subforums**:
  - Subforums enable users to participate in niche discussions, e.g., NASDAQ, Crypto.
  - New subforums can be created dynamically to expand the scope of the forum.
  
## Achievements

1. The platform is fully deployed and accessible to users.
2. Real-time updates on financial assets are integrated, enhancing the interactivity of discussions.
3. W3C standards for annotations are implemented, elevating the platform's compliance and usability.
4. An extensive and intuitive user interface supports both beginners and seasoned finance professionals.

The project is on track, with all major features implemented and tested. Documentation and deployment processes have been streamlined to ensure ease of maintenance and scalability.
## Status of Deliverables 
## Final Release Notes
## Changes from the Previous Milestone
Based on previous milestones, our team implemented several changes to improve the development process. One significant improvement was optimizing the backend to make the application faster. This included adding new endpoints and ensuring the backend completed its tasks earlier, giving the frontend team more time to connect with and test API endpoints effectively.

Additionally, we avoided making last-minute changes, which significantly reduced the risk of breaking something critical right before deadlines. This was achieved by thoroughly planning every step in advance and prioritizing robust testing during development.

Another key improvement was enhancing communication within the team. We ensured that everyone stayed aligned on goals and progress, which minimized misunderstandings and improved collaboration. Collectively, these changes led to smoother development cycles, higher-quality deliverables, and an overall more efficient project workflow.
## Reflections and Lessons Learned

Reflecting on our Final Milestone Demo, we gained valuable insights and lessons from the feedback:

1. **User Information Visibility**  
   Users were unable to identify others beyond profile pictures, resulting in lost information. This highlighted the importance of designing interfaces that make key user details readily visible.

2. **Data Structure and Presentation**  
   While Wikidata was used effectively for assets, subform parts lacked similar support. Additionally, timestamps embedded within text made them less accessible, emphasizing the importance of presenting such information in distinct formats for clarity.

3. **Dynamic Features and Historical Data**  
   The dynamic nature of the news was well-received; however, the absence of historical data for assets pointed to an area where a broader perspective could have enriched the experience.

4. **Search Functionality**  
   The search feature for assets lacked semantic capabilities, it is hardcoded. This limited its usability, and incorporating semantic search, possibly leveraging Wikidata, could have made it far more powerful.

5. **Tags and Annotations**  
   Tags, being derived directly from user-generated text, lacked semantic depth. Annotations, especially on mobile, were unavailable, and requiring users to click to view them diminished usability. Displaying annotations directly could have enhanced the user experience significantly.

This milestone taught us the importance of designing for clarity, accessibility, and semantic richness. While we were unable to address these aspects within the scope of the project, the lessons learned provide a foundation for improving similar projects in the future.

## What could have been done differently

During our project, we had some setbacks including both minor and major ones as a team. Our first -and probably the foremost- issue was the general time management & effort distribution during the project. Most of our contributions were provided just some days ago between our major milestones (Customer Presentation 1,2; and the Final Milestone) and other times our repository was much more stable. Our overall effort can be more equally distributed which would provide a constant ongoing progess to the project, as well as establishing more harmony between our subteams (web, mobile, and backend) and lower our stress accordingly. Another thing we might have done differently is the communication & progress tracking inside and in-between frontend and backend teams. At some parts of the project, the frontend teams were way ahead of the backend team, which resulted in a rush at the backend team trying to provide necessary endpoints to the frontend teams, while frontend teams were at the same time trying to connect their pages to these endpoints; and when everything was combined with code bugs and lack of time, things did not go very well for us unfortunately. Some other things which can be done differently include more equal task distribution inside our subteams, using GitHub in a more effective manner, etc.

# Progress Based on Teamwork
## Summary of Work
| Name                     | Summary of Work       |
|--------------------------|-----------------------|
| Mesut Melih Akpınar      |                       |
| Yusuf Kağan Çiçekdağ     | Mobile aplication page design, writing/editing required functions and establishing connections between pages and backend endpoints, writing reports (Most of Customer Presentation 2 Report, some parts of the Final Milestone Report, as well as some of the Lab reports), giving support to team members in related tasks, especially during Lab hours |
| Oğuzhan Tuncer           |                       |
| Gülşen Sabak             |                       |
| Hüseyin Karataş          | I leaded the mobile application development process along with its ui ux design. I made modifications for the previously added api connections and established new ones for the new api services. Also I came up with new feature implementation on mobile app which I mentioned about my individual contribution section. Designed a navigation system inside the application for higher user experience.                      |
| Ömer Faruk Erzurumluoğlu |                       |
| Nazlıcan Aka             |                       |
| Yasin Atlı               |                       |
| Onur Kafkas              |                       |

## Software Requirements (Copied from the prev milestone, to be edited)
### Functional Requirements
* #### 1.1. User Requirements

 * 1.1.1. Account
    * 1.1.1.1. ✅ Users shall be able to open an account.
        * 1.1.1.1.1. ⚠️ Users **shall** enter their unique e-mail, unique username, and password to open an account to become a registered user.  
            * 1.1.1.1.1.1. ✅ Registered users **shall be able to** enter the application using their own username and password.
            * 1.1.1.1.1.2. ❌ Registered users **should be able to** make the application remember their username and password. 
        * 1.1.1.1.2. ❌ Registered users **shall be able to** put up a profile picture. 
            * 1.1.1.1.2.1. ❌ Registered users **shall be able to** change their profile pictures.
            * 1.1.1.1.2.2. ❌ Registered users **shall be able to** delete their profile pictures.
        * 1.1.1.1.3. ⚠️ Registered users **shall be able to** write their personal information in their personal pages while either creating their account or after registering the application.
            * 1.1.1.1.3.1. ❌ Registered users **shall be able to** change this information. 
    * 1.1.1.2. ✅ Guest users **shall be able to** use the application.
        * 1.1.1.2.1. ✅ Guest users **shall be able to** see the content of the forum.
    * 1.1.1.3. ✅ Registered users **shall** enter their e-mail or username and password to re-enter their account if they are logged out.
    * 1.1.1.4. ❌ Admin user **shall be able to** block another authenticated user. 
    * 1.1.1.5. ❌ Admin users **shall be able to** unblock another authenticated user.
    * 1.1.1.6. ❌ Registered users **shall be able to** delete their accounts. 
    * 1.1.1.7. ❌ Registered users **shall be able to** change their password. 
    * 1.1.1.8. ❌ Registered users **shall be able to** follow the subforum topics.
    * 1.1.1.9. ❌ Registered users **shall be able to** unfollow the subforum topics.
    * 1.1.1.10. ❌ Registered users **shall be able to** follow the other users.
    * 1.1.1.11. ❌ Registered users **shall be able to** unfollow the other users.
    * 1.1.1.12. ⚠️ Registered users **shall be able to** choose a user tag according to their interests in finance.
        * 1.1.1.12.1. ⚠️ Registered users **shall be able to** choose one of the four user tags, which are investors, day traders, Financial Analysts/Researchers, or Financial Enthusiasts.
        * 1.1.1.12.2. ❌ Registered users **shall be able to** change their user tag to another user tag.



* 1.1.2. Posts 
    * 1.1.2.1. ❌ Registered users **shall be able to** post forum posts.
    * 1.1.2.2. ❌ Registered users **shall be able to** like posts.
       * 1.1.2.2.1. ⚠️ Users **shall be able to** see how many users have liked a post. 
    * 1.1.2.3. ❌ Registered users **shall be able to** unlike a post. 
    * 1.1.2.4. ❌ Registered users **shall be able to** dislike posts.
       * 1.1.2.4.1. ⚠️ Users **shall be able to** see how many users have disliked a post.
    * 1.1.2.5. ❌ Registered users **shall be able to** remove a dislike from a post.
    * 1.1.2.6. ❌ Registered users **shall be able to** comment on posts.
       * 1.1.2.6.1. ⚠️  Users **shall be able to** see the comments.
    * 1.1.2.7. ❌ Registered users **shall be able to** delete their comment on a post.
    * 1.1.2.8. ❌ Users **shall be able to** find information about the financial assets in the post.
    * 1.1.2.10. ❌ Guest users **shall be able to** post charts of financial assets.
    * 1.1.2.11. ❌ Registered users **shall be able to** delete their posts.

 * 1.1.3. Search 
      * 1.1.3.1. ⚠️ Users **shall be able to** search forums based on their name. 
      * 1.1.3.2. ⚠️ Users **should be able to** search post and forums by their related tags.   

##### 1.1.4 Forum Topics and Discussions
* 1.1.4.1 ❌ Registered users **shall be able to** create new topics related to financial assets. 
* 1.1.4.2 ❌ Registered users **shall be able to** like, unlike, dislike, and undislike posts.
* 1.1.4.3 ❌ Registered users **shall be able to** write comments under posts.
* 1.1.4.4 ❌ Registered users **shall be able to** delete their own posts and comments. 
* 1.1.4.5 ❌ Registered users **shall be able to** edit their own posts and comments. 
* 1.1.4.6 ❌ Registered users **shall be able to** add a title, description, and public tags while creating a post. 
* 1.1.4.7 ❌ Registered users **shall be able to** upload images while creating a post.
* 1.1.4.8 ❌ Registered users **shall be able to** comment under posts and reply to comments. 
* 1.1.4.9 ❌ Registered users **shall be able to** create posts to share opinions, questions, etc. 

##### 1.1.5 Subforum Management
* 1.1.5.1 ❌ Admin users **shall be able to** create subforums (e.g., Bitcoin, Borsa Istanbul). 
* 1.1.5.2 ❌ Admin users **shall be able to** delete subforums. 
* 1.1.5.3 ❌ Admin users **shall be able to** ban users.
* 1.1.5.4 ❌ Admin users **shall be able to** add only one base tag to the subforums.


##### 1.1.6 News Filtering
* 1.1.6.1 ⚠️ Registered user **shall be able to** categorize news articles by asset type and relevance.
* 1.1.6.2 ⚠️ Registered  user **shall be able to** filter forum news based on desired financial assets.
* 1.1.6.3 ⚠️ Registered  user **should be able to** set up personalized news feeds for selected assets.

##### 1.1.7 Portfolio Sharing
* 1.1.7.1 ❌ Registered user **shall be able to** create and share their own financial portfolios.
* 1.1.7.2 ❌ Registered user **should be able to** set privacy levels for their portfolios (public, friends-only, private).
* 1.1.7.3 ❌ Registered user **shall be able to** view portfolio performance metrics and analytics.
* 1.1.7.4 ❌ The registered user who has portfolios in the application **shall not be able to** share his/her portfolios on feeds. 
* 1.1.7.5 ❌ The registered user who has portfolios in the application **shall be able to** change the visibility of his/her portfolios on his/her profile page.




#### 1.2 System Requirements
##### 1.2.1 Financial Asset Integration

* 1.2.1.1 ❌ The system **shall be able to** provide the current values of financial assets mentioned in the topics.
* 1.2.1.2 ❌ The system **shall be able to** retrieve financial data from reliable third-party APIs.
* 1.2.1.3 ❌ The system **should be able to** update financial asset values in real-time or at regular intervals.

#### 1.2.2 Search and Navigation
* 1.2.2.1 ⚠️ The system **shall be able to** provide a search function to find topics, users, and assets.
* 1.2.2.2 ❌ The system **should be able to** offer advanced search filters (e.g., date range, asset type).




---

###  🛠️ 2. Non-Functional Requirements

#### 2.1 Performance

* 2.1.1 ⚠️ The system **shall** load pages within 6 seconds under normal network conditions. 
* 2.1.2 ⚠️ The system **should** handle up to 100 concurrent users without performance degradation.

#### 2.2 Security

* 2.2.1 ⚠️ The system **shall** encrypt user passwords and sensitive data.
* 2.2.2 ⚠️ The system **should** implement measures against common web vulnerabilities (e.g., SQL injection, XSS).
* 2.2.3 ⚠️  The system **shall** comply with relevant data protection regulations.

#### 2.3 Usability

* 2.3.1  ⚠️ The system **shall** have an intuitive and user-friendly interface.
* 2.3.2 ✅ The system **should** be accessible on various devices (desktop, tablet, mobile).
* 2.3.3 ⚠️ The system **should** follow UI/UX best practices for navigation and layout.
* 2.3.4 ⚠️ The system **shall** allow easy navigation between different sections of the forum.

#### 2.4 Scalability

* 2.4.1 ⚠️ The system **should** be designed in a sustainable manner in order to accommodate future growth in user base and functionality.
* 2.4.2 ✅ The system **shall** use scalable technologies and architectures.

#### 2.5 Reliability and Availability

* 2.5.1 ⚠️ The system **shall** have an uptime of 99.5% excluding scheduled maintenance.
* 2.5.2 ❌ The system **should** implement data backup and recovery mechanisms.

#### 2.6 W3S Web Annotation
* 2.6.1 Annotation Capability
  * 2.6.1.1 ❌ The system shall support W3C Web Annotation standards, enabling users to annotate posts, comments, and financial analysis sections with text, 
   tags, and links.
  * 2.6.1.2 ❌  The system shall support various annotation types, such as highlighting, commenting, and linking within content.

* 2.6.2 Annotation Storage and Retrieval
   * 2.6.2.1 ❌ The system shall securely store annotations, associating them with the relevant content and users.
   * 2.6.2.2 ❌ Users shall be able to retrieve their own and view others' annotations on relevant content.
* 2.6.3 W3C Compliance
   * 2.6.3.1 ❌ The system shall adhere to W3C Web Annotation standards, ensuring compatibility and consistency with external platforms and future technologies.

## API Endpoints


## User Interface / User Experience
### Links
- [Annotation](https://github.com/bounswe/bounswe2024group10/blob/main/web/tradeverse/src/components/styles/annotation.module.css)
- [Comment](https://github.com/bounswe/bounswe2024group10/blob/main/web/tradeverse/src/components/styles/comment.module.css)
- [Feed](https://github.com/bounswe/bounswe2024group10/blob/main/web/tradeverse/src/components/styles/feed.module.css)
- [Post](https://github.com/bounswe/bounswe2024group10/blob/main/web/tradeverse/src/components/styles/post.module.css)
- [Post Header](https://github.com/bounswe/bounswe2024group10/blob/main/web/tradeverse/src/components/styles/postHeader.module.css)
- [Home Page](https://github.com/bounswe/bounswe2024group10/blob/main/web/tradeverse/src/components/styles/style.module.css)
- [Subforum Navbar](https://github.com/bounswe/bounswe2024group10/blob/main/web/tradeverse/src/components/styles/subforumNavbar.module.css)

### Images (to be added)

## W3C Standard - Annotations

-   **Standard Adoption**:  
    We adopted the **W3C Web Annotation Data Model** to structure annotations, ensuring compliance with international web standards.
    
-   **Annotation Features**:
    
    -   Users can annotate text within posts and comments.
    -   Annotations are displayed contextually on the right-hand side of the screen for easy accessibility.
    -   Both posts and comments can have multiple annotations, allowing users to highlight and discuss specific parts.
-   **Backend Implementation**:
    
    -   The backend was designed to handle storing and retrieving annotations as JSON-LD (Linked Data).
    -   Annotations are linked to specific posts or comments using unique identifiers.
    -   RESTful endpoints for annotation CRUD (Create, Read, Update, Delete) operations were developed.
-   **Frontend Integration**:
    
    -   A user-friendly annotation tool was integrated into the post/comment view. Users can select text and create an annotation with a simple interface.
    -   Annotations are displayed in a sidebar, showing details such as the selected text, user who created the annotation, and any associated comments.
-   **Real-Time Updates**:
    
    -   Annotations are synced in real time using WebSockets. Users viewing a post can see new annotations without refreshing the page.
-   **Permissions and Visibility**:
    
    -   Annotations are user-specific, with options to make them public or private.
    -   Public annotations are visible to all users, fostering collaborative discussions.
    -   Private annotations are restricted to the user who created them.
-   **Use Cases**:
    
    -   Highlighting key points in financial analyses.
    -   Adding clarifications or insights to specific phrases in posts.
    -   Enhancing discussions with targeted feedback or questions.

## Scenarios
# Whole Scenario
Ege Yalın is a student at Dokuz Eylül University studying Economics. He is a freshman. He wants to explore finance. Also, he needs money so he wants to get an insight how to make money from stock exchange. When they are in a microeconomic class, their professor suggest Tradeverse application. After class, Ege wants to give a chance to Tradeverse. At first sight, he enters as a guest. After he spends time in the application, he likes the Tradeverse. He decides to sign up, and put a tag as "beginner". He follows his professor, Warren Buffet and Doran Acemoğlu since he trusts their advices. After that, he sees the post of his professor. He wants to put some questions as annotation about what the professor writes in his post. Since he has some assets in stock exchange, he wants to share his portfolio with other users. Then, he searches the assets to add and add his assets. Then he goes to search page to see recent posts. He faces that Aygaz assets prices increases, so he wants to get an information about Aygaz. He clicked the asset name and faces the information page about Aygaz. He decides to buy some Aygaz assets, since he thinks that the price of Aygaz is going to increase. He goes back to his portfolio and add Aygaz assets. He finally goes to for you page and looks for the posts of followed topics and followed users.

# Relations with Features and Work Completed

1-) Guest User, Login & Register Properties: "At first sight, he enters as a guest. After he spends time in the application, he likes the Tradeverse. He decides to sign up..."

2-) User Tags: "... and put a tag as "beginner""

3-) Following Other Users: "He follows his professor, Warren Buffet and Doran Acemoğlu since he trusts their advices."

4-) Annotation Standard: "He wants to put some questions as annotation about what the professor writes in his post."

5-) Search Functionality, seeing recent posts: "Then, he searches the assets to add and add his assets. Then he goes to search page to see recent posts."

6-) Asset Details: "He clicked the asset name and faces the information page about Aygaz."

7-) Adding Assets to Portfolio: "He goes back to his portfolio and add Aygaz assets."

8-) "For You", "Followed Topics/Subforums", "Followed Users' Posts" Pages: "He finally goes to for you page and looks for the posts of followed topics and followed users."

# Project Artifacts
## User Manual
## System Manual

### System Requirements

#### For Web Application Deployment
- **Operating System**: Any OS with Docker support (Linux, macOS, Windows)
- **Software**: 
  - Docker (version 20.10 or later)
  - Docker Compose
- **Hardware**:
  - Minimum 4 GB RAM
  - 10 GB of free disk space

#### For Mobile Application Development
- **Operating System**: Any OS with Node.js and Expo support
- **Software**: 
  - Node.js (version 16 or later)
  - Expo CLI
  - Android Studio (optional, for emulation)
- **Hardware**:
  - Minimum 4 GB RAM
  - 5 GB of free disk space

---

### Installation Instructions

#### Web Application Setup
1. **Install Prerequisites**: Ensure Docker and Docker Compose are installed on your system.
2. **Clone the Repository**:
   ```bash
   git clone https://github.com/bounswe/bounswe2024group10.git
   cd bounswe2024group10
      ```
3. **Configure Environment Variables**:
   - Open the `docker-compose.yaml` file.
   - Modify the database credentials if necessary:
     ```yaml
     MYSQL_ROOT_PASSWORD=rootpassword
     MYSQL_DATABASE=tradeverse
     MYSQL_USER=tradeuser
     MYSQL_PASSWORD=tradepassword
     ```

4. **Build and Run the Application**:
   ```bash
   docker-compose up --build
    ```
5. **Access the Application**:

	-   Frontend: `http://localhost:3000/`
	-   Backend API: `http://localhost:8080/api/`
	-   Database: `http://localhost:3306/`

#### Mobile Application Setup

1.  **Install Prerequisites**: Ensure Node.js and Expo CLI are installed:
    
    `npm  install -g expo-cli`
    
2.  **Clone the Mobile Repository**:
    
    `git clone <your-mobile-repo-url> cd tradeverse/mobile`
    
4.  **Install Dependencies**: Navigate to the mobile directory and install the required dependencies:
    
    `npm  install`
    
5.  **Start the Development Server**: Start the Expo development server by running:
    
    `npm start`
    
    This will open a new tab in your browser with the Expo developer tools.
6.  **Run the Application**:
    -   **Using Android Emulator**:
        -   Ensure Android Studio is installed and an emulator is set up.
        -   In the Expo developer tools, click "Run on Android device/emulator."
    -   **Using a Physical Device**:
        -   Install the Expo Go app from the Google Play Store.
        -   Scan the QR code displayed in the Expo developer tools to run the app on your device.
7.  **Build the APK** (Optional for production): To create a standalone APK for the mobile app:
    
    `npm  install -g eas-cli eas build --platform android`
    
    -   **Follow the Prompts**: The EAS build process will guide you through configuration options.
    -   **Download the APK**: Once the build is complete, you will receive a link to download the APK file. You can then install this APK on any Android device.


## Software Requirements Specification
## Software Design Documents
## User Scenarios and mockups
## Project Plan
## Unit Tests

# Individual Documentation

## 2.2 Yusuf Kağan Çiçekdağ 
### Group: Group 10/Tradeverse, Subgroup: Android
### Responsibilities
  * Mobile aplication page design, writing/editing required functions and establishing connections between pages and backend endpoints
  * Writing some reports (Most of Customer Presentation 2 Report, some parts of the Final Milestone Report, as well as some of the Lab reports)
  * Giving support to team members in related tasks, especially during Lab hours

### Main contributions
  * xxx
  * xxx


### API contributions
  | Task Name | Related PR |
  | --- | --- |  
  | --- | --- |

### Code related issues
  | Task Name | Related PR |
  | --- | --- |  
  | --- | --- |

### Management related issues
  | Task Name | Related PR |
  | --- | --- |  
  | --- | --- |

### PRs
  | Task Name | Related PR |
  | --- | --- |  
  | --- | --- |

### Additional Information
  * xxx

Below are links for our prepared unit tests:

1-) [Post Service Unit Tests](https://github.com/bounswe/bounswe2024group10/blob/main/backend/src/test/java/service/PostServiceUnitTest.java)

2-) [Subforum Service Unit Tests](https://github.com/bounswe/bounswe2024group10/blob/main/backend/src/test/java/service/SubforumServiceUnitTest.java)

3-) [User Service Unit Tests](https://github.com/bounswe/bounswe2024group10/blob/main/backend/src/test/java/service/UserServiceUnitTest.java)

## 2.3 Yasin ATLI 
### Group: Group 10/Tradeverse, Subgroup: Frontend / Backend
### Responsibilities
  * 

### Main contributions
  * xxx
  * xxx


### API contributions
  | Task Name | Related PR |
  | --- | --- |  
  | --- | --- |

### Code related issues
  | Task Name | Related PR |
  | --- | --- |  
  | --- | --- |

### Management related issues
  | Task Name | Related PR |
  | --- | --- |  
  | --- | --- |

### PRs
  | Task Name | Related PR |
  | --- | --- |  
  | --- | --- |

### Additional Information
  * xxx

Below are links for our prepared unit tests:

1-) 

# Software Package
## Build Instructions
### Prerequisites

1.  Ensure Docker and Docker Compose are installed on your machine.
    
2.  Clone the repository:
    
    ```
    git clone https://github.com/bounswe/bounswe2024group10.git
    cd bounswe2024group10
    ```
    

### Configuration
1.  Edit `docker-compose.yaml` to update the database credentials if needed:
    
    ```
    MYSQL_ROOT_PASSWORD=rootpassword
    MYSQL_DATABASE=tradeverse
    MYSQL_USER=tradeuser
    MYSQL_PASSWORD=tradepassword
    ```
    

### Building and Running with Docker

1.  Build and run the application:
    
    ```
    docker-compose up --build
    ```
    
    This command will:
    
    -   Build the backend and frontend applications.
        
    -   Start the MySQL database.
        
2.  Once running:
    
    -   Access the main application at `http://localhost:3000/`.
        
    -   Access the backend API at `http://localhost:8080/api/`.
        
    -   Access the database at `http://localhost:3306/`.
        

### Mobile Application Setup

1.  Clone the mobile project repository:
    
    ```
    git clone <your-mobile-repo-url>
    cd mobile/tradeverse
    ```
    
2.  Install dependencies:
    
    ```
    npm install
    ```
    
3.  Start the development server:
    
    ```
    npm start
    ```
    
4.  Run the mobile application on an emulator or physical device:
    
    -   For Android: Use Android Studio or scan the QR code with the Expo Go app.
        

### Building the Mobile APK

1.  Install the EAS CLI:
    
    ```
    npm install -g eas-cli
    ```
    
2.  Build the APK:
    
    ```
    eas build --platform android
    ```
    
3.  Download and install the APK on your Android device.



