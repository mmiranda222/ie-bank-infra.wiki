# 9.0 Software Modeling
## 9.1 Use Case and Sequential Model
| Use Case Name | Register User |
| --- | --- |
| Summary | To create a new account, the user must fill out a form with the required account details, including name, currency, and country. |
| Basic Flow | 1. User initiates the account creation process. 2. System requests and collects user input for name, currency, and country. 3. User submits the form. 4. System initializes the account with a balance of 0. |
| Alternative Flow | Step 3: If the user encounters an issue with the form, the system displays an error message and prompts the user to re-submit. |
| Extension Points | None |
| Preconditions | User has access to the account creation form and required fields are present. |
| Business Rules | - Account currency is limited to € or $. - All accounts must be initialized with a balance of 0. |
## 9.2 Class Model
![class diagram](https://github.com/mmiranda222/ie-bank-infra/assets/102475436/66a18f5d-2342-4f51-8158-577d89da4f65)


