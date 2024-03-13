# Domain:
Animal sightings.

# Glossary:

- **Alert**: The special notification that is sent from verified users to other users when a rare animal is sighted.
- **Verified Users**: Users who have provided the necessary evidence for being experts in fields that are related to animals.
- **"Unknown" Nametag**: The special name that is given to the animal's name in the post when it is unknown and the poster requires information.    
- **Group**: A network of users* who have a feed exclusive to them.
- **Moderator**: The users* who are responsible for inviting, accepting other users* to their groups. 
- **Guest users**: Users who do not have an account.
- **Users*** : Users which have opened an account.  

# 1. Functional Requirements:
* ### 1.1. User Requirements

 * 1.1.1. Account
    * 1.1.1.1. Users shall be able to open an account.
        * 1.1.1.1.1. Users shall enter their e-mail, username, and password to open an account.  
        * 1.1.1.1.2. Users shall be able to put up a profile picture.
        * 1.1.1.1.3. Users shall be able to write their personal information.
    * 1.1.1.2. Guest users shall be able to use the application.
        * 1.1.1.2.1. System shall disable some functions for the guests.
    * 1.1.1.3. Users shall enter their e-mail or username and password to re-enter their account if they are logged out. 

* 1.1.2. Posts 
    * 1.1.2.1. Users* shall be able to post pictures of animals.
        * 1.1.2.1.1. Users* shall be able to put captions to posts.
        * 1.1.2.1.2. Users* shall be able to add a location to the post.
        * 1.1.2.1.3. Verified users shall be able to send alerts for a post.
            * 1.1.2.1.3.1. Guest users shall not see the alerts. 
            * 1.1.2.1.3.2. Users* shall be able to filter which animals they wish to see the alerts of.
            * 1.1.2.1.3.3. Users* shall be able to filter which accounts they wish to see the alerts from.
        * 1.1.2.1.4. Users* shall be able to put the animal's name to the post.
            * 1.1.2.1.4.1. Users* shall be able to put the "Unknown" nametag if they do not know the animal's name.
                * 1.1.2.1.4.1.1. Verified users shall be able to put the animal's correct name. 
    * 1.1.2.2. Users* shall be able to like posts.
       * 1.1.2.2.1. Users shall be able to see which users have liked a post. 
    * 1.1.2.3. Users* shall be able to comment on posts.
       * 1.1.2.3.1. Users shall be able to see which users have commented on a post.
    * 1.1.2.4. Users* shall be able to bookmark posts.
       * 1.1.2.4.1. User shall not be able to see which users have bookmarked a post.
    * 1.1.2.5. Users shall be able to find information about the animal in the post.

* 1.1.4. Groups
    * 1.1.4.1. Users* shall be able to form groups.
    * 1.1.4.2. Users* shall be able to join a group if a moderator from that group sends them an invite.
        * 1.1.4.2.1. Users* shall be able to refuse the invite.
        * 1.1.4.2.2. Users* shall be able to send a request to the moderators to join the group.
    * 1.1.4.3. Users* shall be able to send posts only the users* in that group can see.
        * 1.1.4.3.1. Users* shall be able to see the these posts in their feed.
        * 1.1.4.3.2. Users* can see the all of the posts in a group by searching the group and entering the group's page. 
    * 1.1.4.4. Users* can send group-exclusive alerts.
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
     * 1.2.2.3. System shall keep a history of the searches of users*.
        * 1.2.2.3.1. Users* shall be able to delete their history at will. 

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

# Topics Which Should Be Clarified:

* ### 1. User Interactions
   * 1.1. Is "connection of different users" possible, if yes how would this be implemented? Will these connections be mutual (e.g. "friendship" in Facebook) or one-sided (e.g. "following" in Instagram)
      * 1.1.1.  Depending on the users' personal settings, can there be differences 
in the abovementioned "connection" mechanism? (e.g. (Instagram) directly 
following an open account vs sending a follow request to a private account)
      * 1.1.2.  Can users "block" or "suspend" each other? If yes, how would the 
connection rules change depending on blockedness/suspendedness factors?
      * 1.1.3. How would the connected users see each other's shared contents, depending on their connection and possible cases in 1.2
          * 1.1.3.1. Should there be a separate feed to see the connected users' posts ?
   * 1.2. Should there be a report option for users ?
   * 1.3. Will the users be able to send each other messages ? 

* ### 2. Subscription
   * 2.1. Should there be a subscription system in which a user can post pictures which only the subscribers can see ?
      * 2.1.1. If yes should there be a way to pay inside the system, or with methods outside of the system's control ?

* ### 3. Profile contents
   * 3.1. What will be the contents of each person's personal profiles?
      * 3.1.1.  Can these information be changed, if yes, would the number of possible changes have an upper limit, if yes what would be that upper limit? (e.g. changing the username at most once)
      * 3.1.2. How will these personal information be stored? Should the administrators 
be able to see private information of users 
(like their passwords, (if exists) credit card numbers, etc.)
      * 3.1.3.  Which of these information can be seen by other users of the system, 
can this visibility be changed by the user, if yes what would be the 
possible visibility options and what will they show to other profiles 
(and of course, what they will not)?

* ### 4. Posts
   * 4.1. How specific should the dates be for the posts ?
      * 4.1.1. Can the date be different from the moment the post has been sent ?
      * 4.1.2. Should it be mandatory to put dates on posts ?  
   * 4.2. How specific should the location be for the posts ?
      * 4.2.1. Can the location on the post be different from the location where the post has been sent ?
      * 4.2.2. Should it be mandatory to put locations on posts ?
   * 4.3. Can the number of bookmarks be seen ?
   * 4.4. Should the users* be able to hide the number of likes and comments on their posts ? 

* ### 5. Search
   * 5.1. Which information should we give for an animal ?
   * 5.2. Will there be Turkish language support ?
      * 5.2.1. In which languages can the users search the animals (Latin, English, Turkish...) 

* ### 6. Alerts
   * 6.1. Should there be a limit for alerts even though those who can send alerts are verified users ?
      * 6.1.1. If there should, should it be daily, weekly or monthly ?

* ### 7. Verification
   * 7.1. How can we make sure a user is an expert ?

* ### 8. Accounts
   * 8.1. Can there be white spaces in a username ?
   * 8.2. Will there be certain password requirements ?

* ### 9. Advertisements
   * 9.1. Will the users be able to advertise ?