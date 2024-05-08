# Regression Checklist
## Signup Functionality
### Test Objective: 
To ensure that the signup functionality of the application works as expected after any changes or updates.

<details>
<summary>Preconditions:</summary>

The application is accessible.
The user has internet connectivity.
The user is not logged into the application.
</details>

<details>
<summary>Test Steps:</summary>

* Open the web browser and navigate to the signup page of the application.
* Verify that the signup page contains the following input fields:
  * a. Full Name
  * b. Email Address
  * c. Password
  * d. Confirm Password
* Enter valid data into all input fields.
* Click on the "Sign Up" button.
* Verify that the user is redirected to the login page after successful signup.
* Attempt to login using the credentials used during signup.
* Verify that the login is successful and the user is redirected to the application's home page.
* Log out from the application.
* Attempt to signup again using the same email address used in step 3.
* Verify that the application displays an error message indicating that the email address is already in use.
* Attempt to signup without filling in any of the required fields.
* Verify that the application displays appropriate error messages for each empty field.
* Attempt to signup with an invalid email format.
* Verify that the application displays an error message indicating that the email format is invalid.
</details>

<details>
<summary>Expected Results</summary>

- [X] The signup process should be completed successfully without any errors.
- [ ] After successful signup, the user should be able to login using the same credentials.
* [ ] The application should prevent signup with an email address that is already registered.
* [ ] The application should display appropriate error messages for empty input fields and invalid email format during signup.
- [x] #739
- [ ] https://github.com/octo-org/octo-repo/issues/740
- [ ] Add delight to the experience when all tasks are complete :tada:
</details>

***
- [x] #739
- [ ] https://github.com/octo-org/octo-repo/issues/740
- [ ] Add delight to the experience when all tasks are complete :tada: