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
| 2 | Write a comment in "Comment" text input. | How an amazing asset | In UI comment is displayed| In UI comment is displayed | Success | 
| 3 | Click the button to add the comment | - | In UI comment is displayed| In UI comment is displayed | Success | 

##### Post-Conditions:
1.	Comment is saved to database.
2.	Information that holds the count of comments for that Post is updated (increased by 1).




### **Test Case 1: Sign-Up Web (SUCCESS)**

- **Test ID**: 1  
- **Title**: Sign-Up Web (SUCCESS)  
- **Designed By**: Oğuzhan Tuncer
- **Related Requirements**: 1.1.1.1 and 1.1.1.1.1  

#### **Pre-Conditions**  
1. This is a new user who is not yet registered in the system.  

#### **Steps**

| **Step No.** | **Actions**                                   | **Input Data**                                             | **Expected Output**                       | **Actual Output**                       | **Result**  |
|--------------|-----------------------------------------------|------------------------------------------------------------|-------------------------------------------|-----------------------------------------|-------------|
| 1            | User navigates to the "Sign-Up" page and presses the "Next" button | -                                                          | The "Sign-Up" page appears.               | The "Sign-Up" page appears.             | Success     |
| 2            | User fills in the required fields in Step 1   | Name: John Doe<br>Email: johndoe@example.com<br>Password: password123<br>Username: johndoe | Fields are filled successfully.           | Fields are filled successfully.         | Success     |
| 3            | User presses the "Next" button               | -                                                          | The user is navigated to Step 2.          | The user is navigated to Step 2.        | Success     |
| 4            | User selects a user type and submits the form | User Type: Beginner                                        | User becomes a member of the application. | User becomes a member of the application.| Success     |

#### **Post-Conditions**  
- The user's information is successfully stored in the system.  
- The user is now a registered member of the application.  

---

### **Test Execution Details**

The above test verifies that the **Sign-Up** process for the web platform works correctly when all the required inputs are provided. It validates the multi-step form's ability to handle user navigation, input validation, and successful completion of the registration process. 