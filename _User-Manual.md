# User Manual

## User Manual Titles Overview

| **Section**                   | **Link**                                       |
|-------------------------------|------------------------------------------------|
| Guest Home Page              | [Guest Home Page](https://github.com/betulnesibe/swe573-software-development-practice/wiki/_User-Manual#guest-home-page) |
| Sign Up Page                 | [Sign Up Page](https://github.com/betulnesibe/swe573-software-development-practice/wiki/_User-Manual#sign-up-page) |
| Login Page                   | [Login Page](https://github.com/betulnesibe/swe573-software-development-practice/wiki/_User-Manual#login-page) |
| User Home Page               | [User Home Page](https://github.com/betulnesibe/swe573-software-development-practice/wiki/_User-Manual#user-home-page) |
| Profile Page                 | [Profile Page](https://github.com/betulnesibe/swe573-software-development-practice/wiki/_User-Manual#profile-page) |
| Other User's Profile Page    | [Other User's Profile Page](https://github.com/betulnesibe/swe573-software-development-practice/wiki/_User-Manual#the-other-users-profile-page) |
| Creating a Post              | [Creating a Post](https://github.com/betulnesibe/swe573-software-development-practice/wiki/_User-Manual#creating-a-post) |
| User's Own Post Page         | [User's Own Post Page](https://github.com/betulnesibe/swe573-software-development-practice/wiki/_User-Manual#users-own-post-page) |
| Other User's Post Page       | [Other User's Post Page](https://github.com/betulnesibe/swe573-software-development-practice/wiki/_User-Manual#other-users-post-page) |
| Basic Search                 | [Basic Search](https://github.com/betulnesibe/swe573-software-development-practice/wiki/_User-Manual#basic-search) |
| Advanced Search              | [Advanced Search](https://github.com/betulnesibe/swe573-software-development-practice/wiki/_User-Manual#advanced-search) |

-----

## Guest Home Page

![resim](https://github.com/user-attachments/assets/5f4a15fb-ca31-447a-81f7-8cea32a9472f)

When visiting eurekanexus.onrender.com, the Home Page welcomes visitors with an overview of the platform's purpose and recent discoveries.

### Purpose

The Home Page serves as the entry point for all users, providing an overview of recent discoveries and a way to explore or contribute to the platform.

### Key Features
#### 1. Welcome Banner:
-	Displays a welcoming message: "Welcome to Eureka Nexus."
-	Encourages users to "Share and Discover Objects."
-	Includes a "Login to Post" button for quick access to the login page.
#### 2. Navigation Bar:
-	Located at the top of the page, offering links to:
    - Home: Redirects users to this main page.
    - Posts: Allows browsing or creating posts.
    - Search Bar: Enables users to search for specific objects.
    - Login/Signup: Links for user authentication.
#### 3. Recent Discoveries Section:
-	Displays a list of the latest posts made by users.
-	Each card includes:
    - Image: A preview of the object.
    - Title and Description: A brief description of the object.
    - Posted By: The username of the contributor redirecting to the contributor’s profile.
    - Metadata: Provides additional details on voting, comments.

### How to Use
1)	Explore Recent Discoveries: Scroll through the recent posts. Click on any post to view detailed information and interact.
2)	Search for Content: Use the search bar in the navigation bar to find specific items by title or use the advanced search button on the search field to conduct advanced search.
3)	Login to Post: Use the "Login to Post" button to access the login page. 

### Features for Guests
#### 1. A guest can:
-	View Posts: Browse through posts shared by other users.
-	Access Comments and Voting Counts: View comments and the total votes on posts.
-	Perform Searches: Use both basic and advanced search functionalities.
#### 2. Guests cannot:
-	Create posts.
-	Interact with posts (e.g., by commenting or voting).
-	Follow users or posts.

----

## Sign Up Page

![resim](https://github.com/user-attachments/assets/1a275735-6859-458f-92e8-94df3d34a34b)

### Purpose
The Sign-Up Page allows new users to create an account on the Eureka Nexus platform. This page is essential for accessing all platform features, such as creating posts, commenting, voting, and following users or posts.

### Fields and Validation Rules
#### 1. Required Fields:
-	Username: Must be unique. If the username is already taken, an error message will prompt: "This username is already taken. Please choose a different one.".
-	Email: Must be unique and a valid email address. If the email is already taken, an error message will prompt: "This email address is already in use."
-	Password: Must be at least 8 characters long and include a combination of numbers, letters, and special characters.
-	Confirm Password: Must match the password entered in the "Password" field. If the passwords do not match, an error message will prompt: "Passwords do not match."

#### 2. Optional Fields:
-	First Name and Last Name.

### How to Create an Account
1)	Enter your Username and ensure it is unique.
2)	Provide a valid Email address.
3)	Optionally, fill in your First Name and Last Name.
4)	Create a secure Password that meets the criteria.
5)	Re-enter the password in the Confirm Password field. Ensure both passwords match.
6)	Click the Sign Up button to create your account.
7)	Redirect to the Profile Page.

### Additional Options
- Log in: If there is an account, click the login link to redirect to Login Page.
- Navigation Bar: Use the navigation bar to return to the Home Page or explore posts as a guest.

----

## Login Page

![resim](https://github.com/user-attachments/assets/1163e427-2f48-4861-b0d1-88dc17afce8d)

### Purpose
The Login Page allows registered users to access their accounts on the Eureka Nexus platform. By logging in, users can interact with posts, comment, vote, follow other users or posts, and create new content.

### Fields and Validation Rules
-	Username: Enter the unique username associated with the account. It cannot be left blank.
-	Password: Enter the password created during account registration. It must match the password associated with the provided username and cannot be left blank.
-	If the above credentials are incorrect or missing, the following error message will appear: "Invalid credentials."

### How to Log In
1)	Enter Username in the designated field.
2)	Enter Password in the designated field.
3)	Click the Login button to access your account.

### Additional Options
- Create an Account: If there is no account, click the Create an account link to redirect to Sign Up Page.
- Navigation Bar: Use the navigation bar to return to the Home Page or explore posts as a guest.

----

## User Home Page

![resim](https://github.com/user-attachments/assets/5e78a316-77f2-4556-8897-2e0c48a2146a)

### Purpose
The logged-in Home Page serves as the primary dashboard for registered users, offering full platform functionality such as creating posts, interacting with content, and accessing user-specific features.

### Key Features
#### 1. Welcome Banner:
-	Displays the welcoming message. 
-	Includes the Create New Post button for quick access to the post creation page.
#### 2. Success Notification:
-	A green success message confirms a successful login: "Logged in successfully!"
#### 3. Navigation Bar:
-	Located at the top of the page, offering links to:
    - Home: Redirects users to this main page.
    - Posts: Allows browsing all posts.
    - Create Post: Directly opens the post creation form.
    - Search Bar: Enables users to search for specific objects.
    - Profile Icon: Displays the logged-in user's profile picture and username.
    - Logout Button: Logs the user out of their account.
#### 4. Recent Discoveries Section:
-	Displays a list of the latest posts made by users.
-	Each card includes:
    - Image: A preview of the object.
    - Title and Description: A brief description of the object.
    - Posted By: The username of the contributor redirecting to the contributor’s profile.
    - Metadata: Provides additional details on voting, comments.
    - Follow Button: Indicates if the post is followed or not.

### How to Use
1)	Create a Post: Click the Create New Post button in the banner or the "Create Post" link in the navigation bar.
2)	Explore Recent Discoveries: Scroll through the recent posts. Click on any post to view detailed information and interact. Follow/unfollow, upvote/downvote posts by clicking on the relevant field on their cards. 
3)	Search for Content: Use the search bar in the navigation bar to find specific items by title or use the advanced search button on the search field to conduct advanced search.
4)	Profile Options: Click your profile icon to navigate to your user profile or other account-specific settings.
Logout: Click the Logout button to securely log out of your account.

----

## Profile Page

![resim](https://github.com/user-attachments/assets/9e0335c4-6f2d-4243-9c33-ae93b34ec977)

### Purpose
The Profile Page allows logged-in users to view and manage their account details, posts, reactions, interactions, and follow status. It provides options for editing the profile, deleting the account, and accessing specific activity metrics.

### Key Features
#### 1. User Information: Displays the user’s profile picture, username, bio, and membership information.
#### 2. Account Actions:
-	Edit Profile: Opens the profile editing form where users can update their bio, profile picture, and other personal details.
-	Delete Account: Permanently deletes the user’s account and all associated data (requires confirmation).
#### 3. Activity Metrics:
-	Your Posts: Displays the number of posts created by the user. Includes a View All Posts button to access a detailed list of all posts.
-	Your Reactions: Displays the number of reactions (votes) the user has made. Includes a View All Reactions button for detailed information.
-	Your Interactions: Displays the number of interactions (e.g., comments) the user has made. Includes a View All Interactions button for further details.
-	Following: Shows the number of users or posts the user is following. Includes a View Following button for detailed information.
#### 4. Follow Status:
-	Displays the number of users the profile owner is following and their followers.
#### 5. Activity Details:
-	Each card includes:
    - Image: A preview of the object.
    - Title and Description: A brief description of the object.
    - Posted By: The username of the contributor redirecting to the contributor’s profile.
    - Metadata: Provides additional details on voting, comments.

### How to Use
1)	Edit Profile: Click the Edit Profile button to modify your profile information or update your profile picture. Save changes once edits are completed.
2)	Delete Account: Click the Delete Account button to permanently remove your account. Enter the password and confirm the action when prompted. This action is irreversible, and all user data will be permanently removed. All the posts of the account become anonymous after the deletion.
3)	View Metrics: Click View All Posts, View All Reactions, or View All Interactions or scroll down to explore detailed data about your activity.
4)	Manage Follow Status: View the number of users you are following and your followers. Click View Following to see a detailed list.
5)	Interact with Posts: Scroll down to the Your Posts section to view or interact with individual posts.

-----

## The Other User's Profile Page

![resim](https://github.com/user-attachments/assets/d3a0e0ae-3502-459c-bcfd-c38e6c76d95d)

### Purpose
The Other User's Profile Page allows users to view the posts and comments of another community member. This page is accessible by clicking on the username displayed on posts or post cards.

### Key Features
#### 1. User Information:
-	Displays the selected user's username and membership details.
-	Shows the user's follower count, including the number of followers and users they are following.
#### 2. Follow/Unfollow Button:
-	Allows you to follow or unfollow the user for updates on their activity.
#### 3. Content Tabs:
-	Posts Tab: Displays all posts created by the user.
-	Comments Tab: Displays all comments made by the user (accessible by switching to the "Comments" tab).
#### 4. Post Previews:
-	Displays a list of the posts made by the user. Each card includes:
    - Image: A preview of the object.
    - Title and Description: A brief description of the object.
    - Posted By: The username of the contributor redirecting to the contributor’s profile.
    - Metadata: Provides additional details on voting, comments.
    - Follow Button: Indicates if the post is followed or not.

### How to Use
1)	Follow/Unfollow the User: Click the Follow button to start following the user. If you are already following the user, the button will display Unfollow. Click it to unfollow the user.
2)	Explore User Content: Navigate between the Posts and Comments tabs to view the user's contributions. Click the View Details button on any post preview to see the full post.
 
----

## Creating a Post

![resim](https://github.com/user-attachments/assets/33f52f68-993c-4259-af33-fcb157d66a05)
![resim](https://github.com/user-attachments/assets/fa6cb88a-baad-4eb1-a690-b94b1f06b37c)

### Purpose
The Create New Post Page allows logged-in users to share their objects with the Eureka Nexus community. Users can add detailed descriptions, multimedia, and semantic tags to enhance their posts.

### Fields and Validation Rules
#### 1. Required Fields
-	Title: Provide a concise and descriptive title for your post.
-	Description: Add a detailed description of the object.
-	Main Image: Upload an image representing the object.
-	Error messages are displayed below the respective fields if required fields are not filled.
#### 2. Optional Fields
-	Additional Multimedia: Upload additional images or files to provide more context about the discovery.
-	Post Anonymously: Check this box to hide username on the post.
-	Optional Attributes: Use the dropdown menu to select and add attributes such as size, weight, color, or other object characteristics. An optional attribute can be added as much as user wants. They can be removed by a remove button next to them.
-	Semantic Tags: Use the Search Wikidata field to add semantic tags that enhance discoverability and context for the post.

### How to Create a Post
1)	Fill in the Title and Description fields.
2)	Upload the Main Image.
3)	Optionally, add Additional Multimedia and select Optional Attributes.
4)	Enter any relevant Semantic Tags by searching Wikidata.
5)	Check the Post Anonymously box if you do not wish to display your username.
6)	Click the Create Post button to publish your post.

### Tips for Creating a Successful Post
-	Use a clear and descriptive title to attract attention.
-	Provide detailed information in the description to help the community understand your object.
-	Ensure the uploaded image is showing the object properly.
-	Utilize semantic tags to make your post more searchable and semantic.

-----

## User's Own Post Page

![resim](https://github.com/user-attachments/assets/c96d3770-fa8f-4169-b3a0-d4b99a5b7a7f)


### Purpose
The User's Own Post Page allows the post creator to manage their post, interact with comments, and update the post status. It provides options to tag comments as answers, update the post status, and delete the post if necessary.

### Key Features
#### 1. Post Information:
-	Displays the post's title, description, and multimedia (e.g., images).
-	Shows filled optional attributes, such as size, weight, brand, colour, and location.
#### 2. Status Management:
-	The post's status can be set to either:
    - Unknown: The default status when the post is created.
    - Solved: Indicates the object has been identified or resolved.
-	Requirement for Solved Status: At least one comment must be tagged as an Answer before the post status can be updated to Solved.
#### 3. Comment Management:
-	Users can tag comments as Answer by selecting the "Mark as Answer" option on individual comments.
-	Users can remove the Answer tag from comments if needed.
#### 4. Post Actions:
-	Update Status: Changes the post's status based on the user's selection (Unknown or Solved).
-	Delete Post: Permanently removes the post and all associated comments.
#### 5. Voting and Interaction:
-	View the voting count for the post and interact with it using upvote/downvote buttons.
-	Add new comments using the Post Comment field.
-	Add replies using Reply link under comments. 

### How to Use
1)	Update Post Status:
a.	Select a status from the dropdown (Unknown or Solved).
b.	To mark as Solved, ensure at least one comment is tagged as Answer.
c.	Click the Update Status button to save the change.
2)	Manage Comments:
a.	To mark a comment as Answer, click the "Mark as Answer" option next to the comment.
b.	To remove the Answer tag, click the “Remove the Answer” option next to the comment.
3)	Post a Comment:
a.	Enter the comment in the Write your comment... field.
b.	Optionally, select a tag “Hint” or “Question” for the comment.
c.	Click the Post Comment button to add the input.
4)	Post a Reply:
a.	Click the Reply link to open reply text field.
b.	Click the Post Comment button to add your input.
5)	Delete Comment:
a.	If it is wished to remove the comment, click the trash icon next to the comment. Confirm the action when prompted.
6)	Delete Post:
a.	If it is wished to remove the post, click the Delete Post button. Confirm the action when prompted.

### Error Messages
When clicked on Update Status, if none of the comments is selected as Answer, the following error message will appear: "Cannot mark as solved: No comment has been marked as an answer yet."

-----

## Other User's Post Page

![resim](https://github.com/user-attachments/assets/c013fba0-ac3f-4189-9cf1-bea3dfa25f20)

### Purpose
The Post Page allows the user to vote and interact with comments and the post.

### Key Features
#### 1. Post Information:
-	Displays the post's title, description, and multimedia (e.g., images).
-	Shows filled optional attributes, such as size, weight, brand, colour, and location.
#### 2. Voting and Interaction:
-	View the voting count for the post and interact with it using upvote/downvote buttons.
-	Add new comments using the Post Comment field.
-	Add replies using Reply link under comments. 

### How to Use
1)	Post a Comment:
a.	Enter the comment in the Write your comment... field.
b.	Optionally, select a tag “Hint” or “Question” for the comment.
c.	Click the Post Comment button to add the input.
2)	Post a Reply:
a.	Click the Reply link to open reply text field.
b.	Click the Post Comment button to add your input.
3)	Delete Comment:
a.	If it is wished to remove the comment, click the trash icon next to the comment. Confirm the action when prompted.

----

## Basic Search

![resim](https://github.com/user-attachments/assets/63c85e28-9db8-47b2-92f2-a90ab7242e78)

### Purpose
The Basic Search allows users to quickly find posts on the platform by searching for keywords in the post titles. This feature is accessible from the search bar located in the navigation bar.

### How to Use
1)	Access the Search Bar: Click the search icon in the navigation bar to expand the search input field.
2)	Enter Keywords: Type a keyword or phrase in the search bar that corresponds to the post title you are looking for.
3)	View Search Results: Relevant matches will be displayed as a dropdown list below the search bar. Click on a result to navigate directly to the post.

### Key Features
- Instant Search Results: Matches are displayed dynamically as you type.
- Focused Search: Searches are limited to titles, making it quick and efficient.
- Advanced Search Integration: Users can easily switch to advanced search for more complex queries.

----

## Advanced Search

![resim](https://github.com/user-attachments/assets/c9597a77-d241-4a44-8323-244cc48b48eb)

### Purpose
The Advanced Search feature provides users with a flexible and detailed way to find posts by applying multiple filters and conditions. This allows for more precise searches compared to the Basic Search.

### How to Use
1)	Access Advanced Search: Click the Advanced Search link from the Basic Search dropdown or navigate directly to the Advanced Search page.
2)	Define Search Criteria: Select a field to search from the dropdown menu. Enter a keyword or value in the corresponding field. Choose whether to search for Include or Exact Match the specified value using the dropdown menu.
3)	Add Additional Conditions: Click the Add New Search Field button to include more criteria. Use the AND/OR/DO NOT INCLUDE toggle to define the logical relationship between multiple search fields.

### Key Features
- Multiple Filters: Combine conditions across attributes of a post. 
- Logical Operators: Use AND for narrowing searches, OR for broadening them, and DO NOT INCLUDE for avoiding them.
- Include/Exact Match Options: Specify whether to get included or exact match of the keywords or values in your search.
- Dynamic Field Addition: Add as many fields as needed to refine your search.