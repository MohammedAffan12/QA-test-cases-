# QA-test-cases-
QA test cases 
Happy Flow Scenarios

TC_001 – Login with valid credentials

Precondition:
User has a registered account and is on the login page

Steps:

Enter a valid email and password
Click on login

Expected:
User should successfully log in and be redirected to the dashboard

TC_002 – Show/Hide password functionality

Precondition:
User is on the login page

Steps:

Enter a password
Click on the “show password” option

Expected:
Password should be visible when enabled and hidden when disabled

TC_003 – Login using Google

Precondition:
User is on login page and has a valid Google account

Steps:

Click on “Login with Google”
Select account and continue

Expected:
User should be logged in successfully

Edge Case Scenarios

TC_004 – Empty input fields

Precondition:
User is on login page

Steps:

Leave email and password empty
Click login

Expected:
Validation messages should be displayed

TC_005 – Very long input values

Precondition:
User is on login page

Steps:

Enter very long email and password
Attempt login

Expected:
System should handle input without crashing

TC_006 – Special characters in input

Precondition:
User is on login page

Steps:

Enter special characters in email/password
Submit

Expected:
System should validate input correctly

TC_007 – Email case sensitivity

Precondition:
User account exists

Steps:

Enter email in uppercase
Enter correct password
Click login

Expected:
Login should be successful (email should be case-insensitive)

Error Handling Scenarios

TC_008 – Invalid email format

Precondition:
User is on login page

Steps:

Enter invalid email (e.g., abc@com)
Enter password
Click login

Expected:
Proper validation error should be displayed

TC_009 – Incorrect password

Precondition:
User account exists

Steps:

Enter valid email
Enter wrong password
Click login

Expected:
User should see an “Invalid credentials” message

TC_010 – API / network failure

Precondition:
User is on login page and network is unstable or disconnected

Steps:

Attempt login

Expected:
System should show a proper error message instead of crashing

TC_011 – Input field not accepting data

Precondition:
User is on login page
