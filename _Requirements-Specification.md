# Introduction

**Purpose:** The project aims to provide a platform where users can post unknown man-made objects and seek help from the community to identify them through interaction.

**Scope:** The platform includes features for user registration, posting and commenting on objects, moderation, multimedia upload, a voting system, search functionalities, and a reputation system. The system integrates with external APIs (Wikidata and image search), and it is built for scalability and usability. The system emphasizes community-driven identification through threaded discussions, with features like anonymous posting, semantic tagging, and reputation incentives.

---

# 1. Functional Requirements

This section describes the functionalities that the system will support.

## 1.1. User Management

1.1.1. Users must be able to register and create an account.  
1.1.2. Users must be able to log in and log out securely.  
1.1.3. Users must be able to update profile information, including a profile picture, bio, and tags related to their expertise.  
1.1.4. Users must be able to delete their accounts. Their posts remain as anonymous.  
1.1.5. Users must be able to view other users' profiles, including their posts, answers, badges, and ranks.
1.1.6. Users must have password recovery options.

## 1.2. Posting System

1.2.1. Users can create new posts with all kinds of multimedia support (images, audio files, etc.).  
1.2.2. Users can provide descriptions including attributes like material, size (both approximate and exact values), color, shape, weight, time period, texture, origin, value, condition, etc.  
1.2.3. Users can post as anonymous or using their profile.  
1.2.4. Users can use suggestions for attributes while filling out the description fields.  
1.2.5. Posts must have at least one multimedia file.  
1.2.6. Posts must be tagged with relevant semantic tags related to object domain like history, geography, art, science, etc.  
1.2.7. Posts must be accessible to all users, including non-registered users (view-only).  
1.2.8. The post owner and moderators can update the status of the post.  
1.2.9. The post owner can track the resolution status of their post and can change the status of posts as needed (e.g., “Solved” or “Under Review”).
1.2.10. Users cannot edit their posts but can delete them.

## 1.3. Commenting and Interaction

1.3.1. Users can comment on posts, ask questions, or provide hints.  
1.3.2. Users can respond to comments, following a threaded discussion format.  
1.3.3. Users can vote on comments, questions, and posts (upvotes/downvotes).  
1.3.4. Users can tag comments as a way of giving hints or for questions and expert answers.
1.3.5. Users cannot edit their comments but delete them.

## 1.4. Moderation

1.4.1. Moderators can manage content and ensure adherence to platform policies.  
1.4.2. Moderators can review reports on users or comments; take actions include issuing warnings or removing content.  
1.4.3. Moderators can change the status of posts as needed (e.g., “Solved” or “Under Review”).  
1.4.4. Users can report inappropriate content. After three reports, comments can be removed.

## 1.5. Search and Query

1.5.1. Users can perform basic searches based on keywords.  
1.5.2. Users can use advanced search options to filter posts by specific attributes like material, size, or domain.  
1.5.3. Users can search for posts using an image search API.  
1.5.4. The system should have tag-based searching features.
1.5.5. The system should have search result sorting options (e.g., by date, relevance, etc.)

## 1.6. Reputation System

1.6.1. Users earn points and badges based on their activity (e.g., posting, commenting, answering questions) to incentivize user participation.

## 1.7. Feed and Notifications

1.7.1. Users can follow other users and categories to customize their feed.  
1.7.2. Users can see a feed containing posts, and optionally, comments from followed users or categories.  
1.7.3. The system should have notification system to alert users of replies, votes, and post updates to their posts.
1.7.4. Users can customize notification preferences (e.g., email, in-app notifications).

## 1.8 Data Management and Integration

1.8.1. The system should have integration with Wikidata for object information and context.  
1.8.2. The attributes such as dates, weights, and other values are computationally processable (e.g., storing dates in a standard format for comparison), if applicable.  
1.8.3. The system should have support for absolute and approximate values (e.g., 5 cm or 3-5 cm).



# 2. Non-Functional Requirements

This section outlines the system’s non-functional requirements.

## 2.1. Performance

The system should be able to handle concurrent users, all kinds of multimedia uploads, and real-time interactions without significant latency.

## 2.2. Scalability

The system should be scalable to support growth in the user base and increase in posts and multimedia.

## 2.3. Security

2.3.1. The system should protect user data with secure login methods (e.g., encryption).  
2.3.2. The system should have measures to prevent unauthorized access.

## 2.4. Accessibility

Acknowledge that the system is not fully accessible for visually impaired users.

## 2.5. Usability

The system is intuitive, with simple navigation for posting, searching, and interacting with content.

## 2.6. Data Integrity

The system should store posts, user profiles, and interactions reliably, ensuring the database structure supports efficient queries and updates.

## 2.7. Compliance

The system should comply with data privacy regulations (e.g., GDPR) when handling user information.



# 3. Constraints and Assumptions

## 3.1. Constraints

The system relies on an external API (for image search) and Wikidata integration, which might affect system availability if these services are down.

## 3.2. Assumptions

Moderators and original posters are responsible for the accuracy and credibility of the information provided.  
System limitations include lack of full accessibility for visually impaired users.  
Posts remain publicly accessible even after account deletion, ensuring the continuity of the knowledge base.  
There is no multilingual support and descriptions will be limited to specific languages that the post owner uses.



# 4. System Architecture

## 4.1. Architecture

4.1.1. The website will use a web application framework (Django for Python or Spring Boot for Java).  
4.1.2. The system will use a relational database (MySQL or PostgreSQL) to store user profiles, posts, comments, multimedia links, and interactions.  
4.1.3. An API layer for mobile application integration and additional functionalities like image search.

## 4.2. Integration

The system will have connection with external APIs (image search and Wikidata).

## 4.3. Data Processing

Computational handling of dates, numerical values, and text for advanced filtering and querying.