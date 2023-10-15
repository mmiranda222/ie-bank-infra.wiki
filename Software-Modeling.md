# 9.0 Software Modeling
## 9.1 Use Case and Sequential Model
| Use Case Name | Register User |
| ---- | ---- |
| **Summary** | In order to get personalized or restricted information, place orders, or perform other specialized transactions, a new user must register a username and password. |
| **Basic Flow** | 1. The use case starts when a user indicates that they want to register. 2. The system requests a username and password. 3. The user enters a username and password. 4. The system checks that the username does not duplicate any existing registered usernames. 5. The system requests a name (*), street, city, state, zipcode(*), phone, and email address. Items marked by (*) are required. 6. The user enters the information. 7. The system determines the user's location and access level and stores all user information. 8. The system executes the use case Register Preferences. 9. The system starts a login session and displays a welcome message based on the user's preferences. |
| **Alternative Flows** | - Step 4: If the username duplicates an existing username, the system displays a message and the use case goes back to step 2. - Step 5: If the user does not enter a required field, a message is displayed, and the use case repeats step 4. |
| **Extension Points** | Register Preferences |
| **Preconditions** | None |
| **Postconditions** | The user can now obtain data and perform functions according to their registered access level. |
| **Business Rules** | - A registered user's location is the SBE location nearest to their zip code. - Access levels are:   0: A user can access only data classification 0   1: The user can access data classification <= 1   2: The user can access data classification <= 2 The default access level is 0. |
