# Domain:
Rare animal sightings.

# Glossary:

- Alert: The special notification that is sent from verified users to other users when a rare animal is sighted.
- Verified Users: Users who have provided the necessary evidence for being
- Emergency Case: When an animal needs emergency care.
- Group: A network of users ... 
- Guest users: Users who do not have an account.  

# Requirements:
 ### Account
 1. Users shall be able to open an account. 
    * 1.1. Users shall be able to put up a profile picture.
    * 1.2. Users shall be able to write their personal information.
 2. 
 ### Searching
 2. Users shall be able to look for information about a particular animal.
    * 2.1. Users shall be able to search other profiles.
 ### Posts 
 3. Users shall be able to post pictures of animals.
    * 3.1. Users shall be able to put captions to posts.
    * 3.2. Users shall be able to comment to posts.
    * 3.2. Users shall be able to like posts.
    * 3.3. Users shall be able to label the rarity of the animal.
    * 3.4. Users shall be able to add a location to the post.
    * 3.5. Users shall be able to bookmark posts.
    * 3.6. Users shall be able to find information about the animal in the post.
    * 3.7. Users shall be able to mark the post as "Emergency Case".
    * 3.8. Users shall be able to send alerts.
      * 3.8.1. Users shall be able to filter which animals they wish to see the alerts of.
      * 3.8.2. Users shall be able to filter which accounts they wish to see the alerts from. 

4. Users shall be able to see what other users have liked. 

5. Users shall be able to form and join groups.

6. System shall fetch the information about the animals from Wikidata.

7. System shall store the information about the users in a proper, 
efficient and secure manner.

8. System shall abide by the rules dictated by KVKK.

9. System should be regularly maintained.  

10. System response time should be low. 

11. System should be scalable.

12. System should have a user-friendly interface.

# Topics Which Should Be Clarified:

1. Is "connection of different users" possible, if yes how would this be implemented? Will these connections be mutual (e.g. "friendship" in Facebook) or one-sided (e.g. "following" in Instagram)
   * 1.1.  Depending on the users' personal settings, can there be differences 
in the abovementioned "connection" mechanism? (e.g. (Instagram) directly 
following an open account vs sending a follow request to a private account)
   * 1.2.  Can users "block" or "suspend" each other? If yes, how would the 
connection rules change depending on blockedness/suspendedness factors?
   * 1.3. How would the connected users see each other's 
shared contents (different then 5.3, which does not include posts 
of people, but rather their personal information stored inside their profile), depending on their 
connection and possible cases in 1.2

2. Will there be ads ?

3. Will there be cookies in the web version ? 

4. Should there be a subscription system in which a user 
can post pictures which only the subscribers can see ?

5. What will be the contents of each person's personal profiles?
   * 5.1.  Can these information be changed, if yes, would the number of possible 
changes have an upper limit, if yes what would be that upper limit? 
(e.g. changing the username at most once)
   * 5.2. How will these personal information be stored? Should the administrators 
be able to see private information of users 
(like their passwords, (if exists) credit card numbers, etc.)
   * 5.3.  Which of these information can be seen by other users of the system, 
can this visibility be changed by the user, if yes what would be the 
possible visibility options and what will they show to other profiles 
(and of course, what they will not)?

7. Will the users be able to send each other messages ?  

8. Will there be Turkish language support ?
   * 8.1. In which languages can the users search the animals (Latin, English, Turkish...)  