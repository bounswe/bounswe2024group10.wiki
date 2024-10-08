# Software Requirements

This document outlines the functional and non-functional requirements for the Stock Forum project as part of the CMPE451: Software Engineering course. The project aims to develop an interactive forum where users can discuss financial assets, view real-time asset values, filter news based on assets, and share their own financial portfolios.

---
# 📕 Glosssary
* **Registered User:** A standard user with basic access to create posts, comments, and portfolios.
* **Guest User:** A standard user with basic access to view posts, comments, and portfolios.
* **Admin:** A high-level user with access to create and delete subforums and ban users.
* **Post:** A user-generated content piece, such as an opinion or question, that can be commented on by others.
* **Subforum:** A dedicated area within the forum for specific topics, such as "Bitcoin" or "Borsa Istanbul," created and managed by admins.
* **Tag:** A keyword or term associated with a post for easier search and categorization.
* **Financial Asset:** An economic resource represented by topics, such as stocks or cryptocurrencies.
* **Portfolio:** A user-created collection of financial assets they wish to monitor or share.
* **Personalized News Feed:** A custom feed of news articles that matches user-selected financial assets.
* **Privacy Levels:** Settings determining the visibility of a user's portfolio, including public, friends-only, and private options.
* **Advanced Search Filters:** Tools to narrow down search results by criteria such as date range or asset type.
* **Content Management:** Tools enabling admins and moderators to monitor, flag, and remove inappropriate content.
* **Concurrent Users:** The number of users the system can support simultaneously without affecting performance.
* **Encryption:** Techniques to secure user passwords and sensitive data from unauthorized access.
* **Scalable Technologies:** Frameworks and architecture designed to handle growth in users and features over time.
* **Uptime:** The percentage of time the system is operational, excluding maintenance periods.
* **Backup and Recovery:** Mechanisms for preserving data and restoring it in case of data loss.

##  🙎🏻‍♂️  👩🏻‍💼  1. Functional Requirements

### 1.1 User Requirements
#### 1.1.1 User Registration and Authentication
- 1.1.1.1 Registered user **shall be able to** log out from the forum.    
- 1.1.1.2 Registered user **shall be able to** log in to the forum. 
- 1.1.1.3 Guest user **shall be able to** register to the forum.    
- 1.1.1.4 Guest user **shall be able to** view the content of the forum. 
- 1.1.1.1 User **shall be able to** allow users to register with a unique username and a password. (properties of password?)
- 1.1.1.2 The user **shall be able to** authenticate users upon login. (how?)
- 1.1.1.3 The user **should be able to** support password recovery through email verification.


#### 1.1.2 Forum Topics and Discussions

- 1.1.2.1 The user **shall be able to ** allow users to create new topics related to financial assets. 
- 1.1.2.2 The user **shall be able to ** enable users to like, unlike, dislike, and undislike posts.
- 1.1.2.3 The user **shall be able to ** enable users to write comments under posts.
- 1.1.2.4 The user **shall be able to ** allow users to share posts. 
- 1.1.2.5 The user **shall be able to ** allow users to delete their own posts and comments. (do we really need this?)
- 1.1.2.6 The user **shall be able to ** allow users to edit their own posts and comments. (do we really need this?)
- 1.1.2.7 The user **shall be able to ** allow users to add a title, description, and public tags while creating a post. 
- 1.1.2.8 The user **shall be able to ** enable users to upload images while creating a post.
- 1.1.2.9 The user **shall be able to ** allow users to comment under posts and reply to comments. (shall we change its place, to somewhere upper?)
- 1.1.2.10 The user **shall be able to ** allow users to create posts to share opinions, questions, etc. 
- 1.1.2.11 The user **shall be able to ** enable users to chat privately with each other.


#### 1.1.3 Subforum Management
- 1.1.3.1 The user **shall be able to ** allow admins to create subforums (e.g., Bitcoin, Borsa Istanbul). 
- 1.1.3.2 The user **shall be able to ** allow admins to delete subforums. (do we really need this?)
- 1.1.3.3 The user **shall be able to ** allow superusers to create news-posts (posts that share official news). 
- 1.1.3.4 The user **shall be able to ** allow superusers to edit (their?) news-posts. 
- 1.1.3.5 The user **shall be able to ** allow subforum moderators to delete posts and comments made by other users. 
- 1.1.3.6 The user **shall be able to ** allow subforum moderators to write and edit a list of FAQ and rules for each subforum. (does it need explanation?)
- 1.1.3.7 The user **shall be able to ** allow admins to ban users. (does it need explanation?)


#### 1.1.5 News Filtering

- 1.1.5.1 The user **shall be able to ** categorize news articles by asset type and relevance.
- 1.1.5.2 The user **shall be able to ** allow users to filter forum news based on desired financial assets.
- 1.1.5.3 The user **should be able to ** enable users to set up personalized news feeds for selected assets.

#### 1.1.6 Portfolio Sharing

- 1.1.6.1 The user **shall be able to ** allow users to create and share their own financial portfolios.
- 1.1.6.2 The user **should be able to ** enable users to set privacy levels for their portfolios (public, friends-only, private). (do we really need this?)
- 1.1.6.3 The user **shall be able to ** display portfolio performance metrics and analytics. (what does this mean?)




### 1.2 System Requirements
#### 1.2.1 Financial Asset Integration

- 1.2.1.1 The system **shall be able to ** display the current values of financial assets mentioned in the topics.
- 1.2.1.2 The system **shall be able to ** retrieve financial data from reliable third-party APIs.
- 1.2.1.3 The system **should be able to ** update financial asset values in real-time or at regular intervals.













### 1.7 Search and Navigation

- 1.7.1 The system **shall be able to ** provide a search function to find topics, users, and assets.
- 1.7.2 The system **should be able to ** offer advanced search filters (e.g., date range, asset type).
- 1.7.3 The system **shall be able to ** allow easy navigation between different sections of the forum.

### 1.8 Notifications

- 1.8.1 The system **shall be able to ** notify users about replies to their posts and comments.
- 1.8.2 The system **should be able to ** send alerts for significant changes in selected financial assets.
- 1.8.3 The system **should be able to ** allow users to customize their notification preferences.

### 1.9 User Profile Management

- 1.9.1 The system **shall be able to ** allow users to view and edit their profile information.
- 1.9.2 The system **should be able to ** enable users to upload a profile picture.
- 1.9.3 The system **shall be able to ** display a user's activity history and contributions.

### 1.10 Moderation Tools

- 1.10.1 The system **shall be able to ** provide administrators and moderators required tools to manage content.
- 1.10.2 The system **should be able to ** allow reporting and flagging of users sharing inappropriate content.
- 1.10.3 The system **shall be able to ** log moderation actions for accountability.

---

##  🛠️ 2. Non-Functional Requirements

### 2.1 Performance

- 2.1.1 The system **shall be able to ** load pages within 2 seconds under normal network conditions. (is this okey?)
- 2.1.2 The system **should be able to ** handle up to 1,000 concurrent users without performance degradation. (can we really do this?)

### 2.2 Security

- 2.2.1 The system **shall be able to ** encrypt user passwords and sensitive data.
- 2.2.2 The system **should be able to ** implement measures against common web vulnerabilities (e.g., SQL injection, XSS).
- 2.2.3 The system **shall be able to ** comply with relevant data protection regulations.

### 2.3 Usability

- 2.3.1 The system **shall be able to ** have an intuitive and user-friendly interface.
- 2.3.2 The system **should be able to ** be accessible on various devices (desktop, tablet, mobile).
- 2.3.3 The system **should be able to ** follow UI/UX best practices for navigation and layout.

### 2.4 Scalability

- 2.4.1 The system **should be able to ** be designed in a sustainable manner in order to accommodate future growth in user base and functionality.
- 2.4.2 The system **shall be able to ** use scalable technologies and architectures.

### 2.5 Reliability and Availability

- 2.5.1 The system **shall be able to ** have an uptime of 99.5% excluding scheduled maintenance.
- 2.5.2 The system **should be able to ** implement data backup and recovery mechanisms.
