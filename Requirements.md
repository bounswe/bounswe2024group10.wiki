# Domain:
Animal sightings.

# Glossary:

- **Alert**: The special notification that is sent from verified users to other users when a rare animal is sighted.
- **Verified Users**: Users who have provided the necessary evidence for being experts in fields that are related to animals.
- **"Unknown" Nametag**: The special name that is given to the animal's name in the post when it is unknown and the poster requires information.    
- **Group**: A network of authenticated users who have a feed exclusive to them.
- **Moderator**: The authenticated users who are responsible for inviting, accepting other authenticated users and checking the to their groups and checking the posts. 
- **Guest users**: Users who do not have an account.
- **Authenticated User** : Users which have opened an account.  

# 1. Functional Requirements:
* ### 1.1. User Requirements

 * 1.1.1. Account
    * 1.1.1.1. Users shall be able to open an account.
        * 1.1.1.1.1. Users shall enter their e-mail, username, and password to open an account.  
        * 1.1.1.1.2. Users shall be able to put up a profile picture.
        * 1.1.1.1.3. Users shall be able to write their personal information.
    * 1.1.1.2. Guest users shall be able to use the application.
        * 1.1.1.2.1. System shall disable some functions for the guests.
    * 1.1.1.3. Users shall enter their e-mail or username and password to re-enter their account if they are logged out.,
    * 1.1.1.4. System shall offer the choice to keep to user logged in 

* 1.1.2. Posts 
    * 1.1.2.1. Authorized users shall be able to post pictures of animals.
        * 1.1.2.1.1. Authorized users shall be able to put captions to posts.
        * 1.1.2.1.2. Authorized users shall be able to add a location to the post.
        * 1.1.2.1.3. Authorized users shall be able to add a date to the post.
        * 1.1.2.1.4. Verified users shall be able to send alerts for a post.
            * 1.1.2.1.4.1. Guest users shall not see the alerts. 
            * 1.1.2.1.4.2. Authenticated users shall be able to filter which animals they wish to see the alerts of.
            * 1.1.2.1.4.3. Authenticated users shall be able to filter which accounts they wish to see the alerts from.
        * 1.1.2.1.5. Authenticated users shall be able to put the animal's name to the post.
            * 1.1.2.1.5.1. Authenticated users shall be able to put the "Unknown" nametag if they do not know the animal's name.
                * 1.1.2.1.5.1.1. Verified users shall be able to put the animal's correct name. 
    * 1.1.2.2. Authenticated users shall be able to like posts.
       * 1.1.2.2.1. Users shall be able to see which users have liked a post. 
    * 1.1.2.3. Authenticated users shall be able to comment on posts.
       * 1.1.2.3.1. Users shall be able to see which users have commented on a post.
    * 1.1.2.4. Authenticated users shall be able to bookmark posts.
       * 1.1.2.4.1. User shall not be able to see which users have bookmarked a post.
    * 1.1.2.5. Users shall be able to find information about the animal in the post.
    * 1.1.2.6. Users shall be able to find information about the location in the post.

* 1.1.3. Groups
    * 1.1.3.1. Authenticated users shall be able to form groups.
    * 1.1.3.2. Authenticated users shall be able to join a group if a moderator from that group sends them an invite.
        * 1.1.3.2.1. Authenticated users shall be able to refuse the invite.
        * 1.1.3.2.2. Authenticated users shall be able to send a request to the moderators to join the group.
    * 1.1.3.3. Authenticated users shall be able to send posts only the users* in that group can see.
        * 1.1.3.3.1. Authenticated users shall be able to see the these posts in their feed.
        * 1.1.3.3.2. Authenticated users shall be able to see all of the posts in a group by searching the group and entering the group's page. 
    * 1.1.3.4. Authenticated users can send group-exclusive alerts.
* ### 1.2. System Requirements
 * 1.2.1. Feed
    * 1.2.1.1.1. System shall refresh the feed page to show the latest posts when it is first booted.
    * 1.2.1.1.2. Users shall be able to refresh the feed page at will.
    * 1.2.1.1.3. Users shall be able to sort the feed page to show the latest posts or the most liked ones.
 * 1.2.2. Search
    * 1.2.2.1. System shall implement semantic search. 
        * 1.2.2.1.1. Users shall be able to look for information about a particular animal. 
            * 1.2.2.1.1.1. System shall recommend similar types of animals if the initial animal is not found.
            * 1.2.2.1.1.2. System shall show the posts featuring that animal.
        * 1.2.2.1.2. Users shall be able to search locations.
            * 1.2.2.1.2.1. System shall give information about the location i.e. which animal types live there.
            * 1.2.2.1.2.2. System shall show the posts located in that location. 
        * 1.2.2.1.3. System shall fetch the information from Wikidata.
     * 1.2.2.2. System shall implement basic text search.
        * 1.2.2.2.1. Users shall be able to search another user by their username.
        * 1.2.2.2.2. Users shall be able to find groups by their name.
        * 1.2.2.2.3. Users shall be able to find "Unknown" name tagged posts.
     * 1.2.2.3. System shall keep a history of the searches of authenticated users.
        * 1.2.2.3.1. Authenticated users shall be able to delete their history at will. 

# 2. Non-Functional Requirements:

* ### 2.1. Performance
    * 2.1.1. System response time should be low.
        * 2.1.1.1. The feed page's refresh time should be low.  
        * 2.1.1.2. The search's fetching time should be low. 
    
    * 2.1.2. System should allow users* to join multiple groups.
        * 2.1.2.1. System shall allow many users* to join a group.
    * 2.1.3. System should be scalable.
    * 2.1.4. System should be regularly maintained.

* ### 2.2. Security
     * 2.2.1. System shall abide by the rules dictated by GDPR.
         * 2.2.1.1. Developers shall closely follow the news about GDPR.
     * 2.2.2. System shall store the information about the users in a proper, efficient and secure manner.

* ### 2.3. Usability
     * 2.3.1. System should have a user-friendly interface.
