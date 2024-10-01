# Software Requirements

---

## 1. Introduction

This document outlines the functional and non-functional requirements for the Stock Forum project as part of the CMPE451: Software Engineering course. The project aims to develop an interactive forum where users can discuss financial assets, view real-time asset values, filter news based on assets, and share their own financial portfolios.

---

## 2. Functional Requirements

### 2.1 User Registration and Authentication

- The system **shall** allow users to register with a unique username and password.
- The system **shall** authenticate users upon login.
- The system **should** support password recovery through email verification.

### 2.2 Forum Topics and Discussions

- The system **shall** allow users to create new topics related to financial assets.
- The system **shall** enable users to post, edit, and delete their own comments.
- The system **should** allow users to like or dislike posts and comments.

### 2.3 Financial Asset Integration

- The system **shall** display the current values of financial assets mentioned in the topics.
- The system **should** update financial asset values in real-time or at regular intervals.
- The system **shall** retrieve financial data from reliable third-party APIs.

### 2.4 News Filtering

- The system **shall** allow users to filter forum news based on associated financial assets.
- The system **should** enable users to set up personalized news feeds for selected assets.
- The system **shall** categorize news articles by asset type and relevance.

### 2.5 Portfolio Sharing

- The system **shall** allow users to create and share their own financial portfolios.
- The system **should** enable users to set privacy levels for their portfolios (public, friends-only, private).
- The system **shall** display portfolio performance metrics and analytics.

### 2.6 Search and Navigation

- The system **shall** provide a search function to find topics, users, and assets.
- The system **should** offer advanced search filters (e.g., date range, asset type).
- The system **shall** allow easy navigation between different sections of the forum.

### 2.7 Notifications

- The system **shall** notify users about replies to their posts and comments.
- The system **should** send alerts for significant changes in selected financial assets.
- The system **should** allow users to customize their notification preferences.

### 2.8 User Profile Management

- The system **shall** allow users to view and edit their profile information.
- The system **should** enable users to upload a profile picture.
- The system **shall** display a user's activity history and contributions.

### 2.9 Moderation Tools

- The system **shall** provide administrators and moderators with tools to manage content.
- The system **should** allow reporting and flagging of inappropriate content by users.
- The system **shall** log moderation actions for accountability.

---

## 3. Non-Functional Requirements

### 3.1 Performance

- The system **shall** load pages within 2 seconds under normal network conditions.
- The system **should** handle up to 1,000 concurrent users without performance degradation.

### 3.2 Security

- The system **shall** encrypt user passwords and sensitive data.
- The system **should** implement measures against common web vulnerabilities (e.g., SQL injection, XSS).
- The system **shall** comply with relevant data protection regulations.

### 3.3 Usability

- The system **shall** have an intuitive and user-friendly interface.
- The system **should** be accessible on various devices (desktop, tablet, mobile).
- The system **should** follow UI/UX best practices for navigation and layout.

### 3.4 Scalability

- The system **should** be designed to accommodate future growth in user base and functionality.
- The system **shall** use scalable technologies and architectures.

### 3.5 Reliability and Availability

- The system **shall** have an uptime of 99.5% excluding scheduled maintenance.
- The system **should** implement data backup and recovery mechanisms.

---

## 4. External Interface Requirements

### 4.1 User Interfaces

- The system **shall** provide a web-based interface accessible via modern browsers.
- The system **should** have a responsive design adapting to different screen sizes.

### 4.2 Hardware Interfaces

- The system **shall** operate on standard web servers without special hardware requirements.

### 4.3 Software Interfaces

- The system **shall** integrate with third-party financial data APIs.
- The system **should** support integration with social media platforms for sharing.

### 4.4 Communication Interfaces

- The system **shall** use HTTPS for secure communication.
- The system **should** support WebSocket or similar technologies for real-time updates.

---

## 5. Other Requirements

### 5.1 Documentation

- The system **shall** include user manuals and help sections.
- The system **should** provide API documentation if applicable.

### 5.2 Testing

- The system **shall** undergo unit testing, integration testing, and user acceptance testing.
- The system **should** implement automated testing for critical components.

### 5.3 Deployment

- The system **shall** be deployable on common hosting environments.
- The system **should** support containerization technologies like Docker.

---

## 6. Acceptance Criteria

- All "shall" requirements must be fully implemented and tested.
- "Should" requirements are desired but not mandatory; their implementation may enhance user experience.

---

## 7. Conclusion

This requirements document serves as a foundation for the development of the Stock Forum project. Meeting these requirements will ensure the creation of a functional, secure, and user-friendly platform that meets the needs of its users.
