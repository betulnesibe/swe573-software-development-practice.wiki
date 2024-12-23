# Software Requirements Specification

-----

## 1. Introduction

### 1.1 Purpose

The purpose of this project is to develop Eureka Nexus, a web-based platform where users can post unknown human-made objects and seek community assistance in identifying them through interaction. By detailed object creation and fostered collaboration, the platform enables detailed discussions, multimedia uploads, semantic tagging, and community-driven identification of objects.

### 1.2 Scope

The platform includes features for user registration and profile management, object creation, community engagement (commenting and voting), moderation, search (basic and advanced), and a reputation system. The system integrates with external APIs (Wikidata and location), and it is built for scalability and usability. The system emphasizes community-driven identification through threaded discussions, with features like anonymous posting, semantic tagging, and reputation incentives.

-----

## 2. Functional Requirements

This section describes the functionalities that the system will support.

### 2.1 Account Registration Management

2.1.1 User accounts must be created with a name, surname, date of birth, email address, and password.

2.1.2 Passwords must be at least 8 characters long and include numbers, letters, and special characters.

2.1.3 Password verification must be enforced during account creation.

2.1.4 After creating an account, users should be directed to an Edit Profile page where they can optionally add a profile picture, bio, and tags. If users choose not to add anything:

2.1.4.1 A default profile picture will be assigned.

2.1.4.2 The bio will default to: "Hello, I am a member of this platform."

2.1.4.3 No tags will be assigned unless the user explicitly adds them.

2.1.5 Password recovery options must be provided.

### 2.2 User Management

2.2.1 Users must be able to log in and log out securely using their email address and password.

2.2.2 Users must be able to delete their accounts.

2.2.3 A Profile screen should be provided where it displays:

2.2.3.1 Posts, comments, and upvotes/downvotes.

2.2.3.2 Profile picture, bio, tags, badges, and an edit profile button.

2.2.4 Users must be able to edit their profile information, including passwords, emails, profile pictures, bios, and tags, through an Edit Profile screen accessible via their profile.

2.2.5 Users must be able to view other users' profile screens displaying their posts and comments.

### 2.3 Posting System

2.3.1 Posts must include:

2.3.1.1 Title: Text field.

2.3.1.2 Description: Text field.

2.3.1.3 Image: Upload field supporting gif, jpeg, jpg, png, svg, webp, and heic formats.

2.3.1.4 Attributes: A dynamic list allowing users to select 0, 1, many, or all attributes. Selected attributes reveal input fields as following:

2.3.1.4.1 Condition, Shape, Colour, Material, Texture, Smell, Taste, Pattern, Functionality, Time Period, Object Domain, Hardness, Elasticity, and Transparency: Dropdown with "Other" option enabling manual input.

2.3.1.4.2 Origin, Value, Origin of Acquisition, Image Description, Icon Description, Print Description, Markings, and Brand: Text fields.

2.3.1.4.3 Size: Text fields for height, width, depth and a dropdown for approximate/exact and metrics.

2.3.1.4.4 Weight: Text field and a dropdown for approximate/exact.

2.3.1.4.5 Location: Text field that searches for locations.

2.3.1.5 Other Multimedia: Upload field.

2.3.1.6 Semantic Tags: Text field that searches on Wikidata to add tags.

2.3.1.7 Status: Defaulted to "Unknown" (editable post-creation).

2.3.1.8 Post owner: Anonymous or the user.

2.3.2 Posts must be viewable by all users, including non-registered users.

2.3.3 Post owners can update the status from "Unknown" to "Solved."

2.3.4 Users cannot edit their posts but can delete them.

2.3.5 Deleted user accounts leave posts in the database as "anonymous."

2.3.6 Posts include upvote and downvote counters, initialized at zero.

### 2.4 Commenting and Interaction

2.4.1 Users can comment on posts.

2.4.2 Comments can be tagged as "question" or "hint" (optional). Tagged comments display markers. 

2.4.3 Post owners can tag a comment as “answer.”

2.4.4 Threaded discussions allow users to respond to comments.

2.4.5 Users can upvote/downvote posts and comments.

2.4.6 Comments cannot be edited but can be deleted. Deleted comments display as "[Deleted]."

2.4.7 Posts and comments can be reported. Reporting opens a modal dialog where users must specify the reason (required) before submitting.

### 2.5 Moderation

2.5.1 Moderators ensure content adheres to platform policies.

2.5.2 Moderators review grouped reports (e.g., all reports for a post are grouped).

2.5.3 Actions include issuing warnings after up to three valid reports or removing content after three valid reports.

2.5.4 Moderators can update post statuses to "Solved" or "Unknown."

### 2.6 Search and Query

2.6.1 Basic search filters posts by keywords in titles.

2.6.2 Advanced search filters posts by attributes or semantic tags.

2.6.3 Search results can be sorted by date or alphabetically.

### 2.7 Reputation System

2.7.1 Users earn badges based on activity (posting, commenting, upvotes). Example badges: "First/Fifth Post”, "First/Fifth Comment", "First/Tenth Upvote”.

### 2.8 Feed and Notifications

2.8.1 Users can follow other users and semantic tags for a personalized feed.

2.8.2 Feed displays posts from followed users or tags.

2.8.3 Notifications alert users to comments, votes, and new posts.

2.8.4 Notification preferences can be customized (e.g., email, in-app notifications, or on posts, replies, or votes).

### 2.9 Data Management and Integration

2.9.1 Integration with Wikidata for semantic tagging.

2.9.2 Attributes (e.g., dates, weights) must be stored in standardized formats for computational processing.

------

## 3. Non-Functional Requirements

### 3.1 Performance
The system must handle concurrent users, multimedia uploads, and real-time interactions without significant latency.

### 3.2 Scalability
The system must support growth in users, posts, and multimedia.

### 3.3 Security
The system must encrypt sensitive data and prevent unauthorized access.

### 3.4 Accessibility
The system should acknowledge partial accessibility for visually impaired users.

### 3.5 Usability
The system should ensure intuitive navigation for all functionalities.

### 3.6 Data Integrity
The system should maintain reliable data storage for profiles, posts, and interactions.

### 3.7 Compliance
The system should adhere to regulations like GDPR.

------

## 4. Constraints and Assumptions

### 4.1 Constraints
The system relies on an external API (for image search) and Wikidata integration, which might affect system availability if these services are down.

### 4.2 Assumptions
4.2.1 Moderators and original posters are responsible for the accuracy and credibility of information provided.

4.2.2 Posts remain publicly accessible even after account deletion, ensuring the continuity of the knowledge base.

4.2.3 There is no multilingual support and descriptions will be limited to specific languages that the post owner uses.

-------

## 5. System Architecture

### 5.1 Architecture

5.1.1 Frontend and Backend: Python with Django framework.

5.1.2 Database: PostgreSQL.

5.1.3 Containerization: Docker.

5.1.4 Deployment: Render.com.

5.1.5 Version Control: Git and GitHub.

### 5.2 Integration

External APIs for location search and Wikidata.

### 5.3 Data Processing

Computational handling for advanced filtering.
