## TEST CASE 1
##### Test ID: 1
##### Title: Sign Up Mobile (SUCCESS)
##### Designed By: Gülşen Sabak
##### Related Requirements: 1.1.1.1. and 1.1.1.1.1.
##### Pre-Conditions:
1.	This is a not registered user.

| Steps | Actions | Input Data| Expected Output| Actual Output | Result| 
| --- | --- | --- | --- | --- | --- |
| 1 | User presses Sign-Up button | - | Sign-Up page appears. | Sign-Up page appears. | Success| 
| 2 | User fills the information parts in sign up page with appropriate information| name: Gulsen Sabak, email: [gulsen.sabak@boun.edu.tr](mailto:gulsen.sabak@boun.edu.tr), password: 1234, username: gsabak | - | Success | 
| 3 | User presses the Sign_Up button | - | User is a member of application. | Success | 

##### Post-Conditions:









## TEST CASE 2
##### Test ID: 2
##### Title: Comment Creation
##### Designed By: Nazlıcan Aka
##### Related Requirements: 1.1.1.1.1.1, 1.1.2.6.
##### Pre-Conditions:
1.	User is signed-in to the system.
2.	User is currently on a Post page

| Steps | Actions | Input Data| Expected Output| Actual Output | Result|
| --- | --- | --- | --- | --- | --- | 
| 1 | Click "Add Comment" button on comment section| - |An error message is displayed. | An error message is displayed. | Success| 
| 2 | Write a comment in "Comment" text input. | How big cheetah | In UI comment is displayed| In UI comment is displayed | Success | 
| 3 | Click the button to add the comment | - | In UI comment is displayed| In UI comment is displayed | Success | 

##### Post-Conditions:
1.	Comment is saved to database.
2.	Information that holds the count of comments for that Post is updated (increased by 1).














## TEST CASE 3
##### Test ID: 3.1
##### Title: Search user
##### Designed By: Gülşen Sabak
##### Related Requirements: 1.1.1.1.1.1, 1.1.3.2.
##### Pre-Conditions:
1.	User is signed-in to the system.
2.	User is currently on a Search Page

| Steps | Actions | Input Data| Expected Output| Actual Output | Result| 
| --- | --- | --- | --- | --- | --- |
| 1 | Click search icon from bottom bar | gulsen | - | - | Success| 
| 2 | Click search button on search bar. | - | Search page will be displayed. The user which has username “gulsen” will be shown | The user “gulsen” is shown | Success | 

##### Post-Conditions:

--------------------------------------------------------------------

##### Test ID: 3.2
##### Title: Search species
##### Designed By: Gülşen Sabak
##### Related Requirements: 1.1.1.1.1.1, 1.1.3.1.
##### Pre-Conditions:
1.	User is signed-in to the system.
2.	User is currently on a Search Page

| Steps | Actions | Input Data| Expected Output| Actual Output | Result| 
| --- | --- | --- | --- | --- | --- |
| 1 | Click search icon from bottom bar | Egyptian Goose | - | - | Success| 
| 2 | Click the search button on the search bar. | - | Search page will be displayed. The same family members with the species are shown. Also, the properties of the species is shown. | Search page will be displayed. The same family members with the species are shown. Also, the properties of the species is shown. | Success | 

##### Post-Conditions:

----------------------------------------------------------------------

##### Test ID: 3.3
##### Title: Search by family
##### Designed By: Oğuzhan Tuncer
##### Related Requirements: 1.1.1.1.1.1, 1.1.3.2.
##### Pre-Conditions:
1.	User is signed-in to the system.
2.	User is currently on a Search Page

| Steps | Actions | Input Data| Expected Output| Actual Output | Result| 
| --- | --- | --- | --- | --- | --- |
| 1 | Click search icon from bottom bar | house cat | - | - | Success| 
| 2 | Click the search button on the search bar. | - | Search page will be displayed. The same family members with the species are shown. | Search page will be displayed. The same family members with the species are shown. | Success | 

##### Post-Conditions:





