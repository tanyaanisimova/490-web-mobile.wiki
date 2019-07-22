# Auth Website
* Created a website that registers, logs in and logs out users. Some pages can only be viewed when a user has been logged in. We use sessions are used to track the logged in user.

<kbd><img alt="Login screen" src="https://github.com/tanyaanisimova/490-web-mobile/blob/master/Lab%202/documentation/auth-login-screen.png"/></kbd>

<kbd><img alt="Registation screen" src="https://github.com/tanyaanisimova/490-web-mobile/blob/master/Lab%202/documentation/auth-registration-screen.png"/></kbd>

* When logging a user in, first the inputs are checked, then database is queried to make sure the email address isn't already in use. Finally, it creates a user in the database and stores the information to the session. 
* The login and registration pages show messages when required fields are empty, the login credentials do not match anything in the database or the email being used to register is already in the database. 
<kbd><img alt="Login code" src="https://github.com/tanyaanisimova/490-web-mobile/blob/master/Lab%202/documentation/login.png"/></kbd>

* The user information is stored in a MySQL database. It links users to courses they want to take. 
<kbd><img alt="Schema" src="https://github.com/tanyaanisimova/490-web-mobile/blob/master/Lab%202/documentation/schema.png"/></kbd>

* Authorization function is used to make sure a user is logged in to see the courses and account pages. 
<kbd><img alt="Unauthorized function" src="https://github.com/tanyaanisimova/490-web-mobile/blob/master/Lab%202/documentation/unath-code.png"/></kbd>

* If there is no user logged in, we display a message. 
<kbd><img alt="Unauthorized screen" src="https://github.com/tanyaanisimova/490-web-mobile/blob/master/Lab%202/documentation/unath.png"/></kbd>

* Logging out a user requires destroying the session and removing the user variable. 
<kbd><img alt="Logout ccode" src="https://github.com/tanyaanisimova/490-web-mobile/blob/master/Lab%202/documentation/logout.png"/></kbd>

* Once logged in, the user can see all the courses and their status for each course. 
* The account tab only appears when a user is logged in. 
<kbd><img alt="Courses" src="https://github.com/tanyaanisimova/490-web-mobile/blob/master/Lab%202/documentation/courses.png"/></kbd>

* Users can also view their account which shows their user details and the courses they have passed or are currently enrolled in. 
<kbd><img alt="Account" src="https://github.com/tanyaanisimova/490-web-mobile/blob/master/Lab%202/documentation/account.png"/></kbd>

## Resources: 
* https://www.codexpedia.com/node-js/a-very-basic-session-auth-in-node-js-with-express-js/
* This most difficult part was getting the sessions to store the user information the link above helped point us in the right direction.
* Image source on home page: https://educationaltechnology.net/massive-open-online-courses-moocs-definitions/
* The auth part of the website is good, but the additional features inside the website itself would need work to update the table when a user wants to enroll or drop a course. For security purposes, the passwords should be hashed before being stored in the database and the application should perform the hash on passwords entered in the login page before querying the database. Also there would have to be a system that updates the database when users finish a course. Also this application uses multiple pages and could be converted into a single page application for faster loading. 

# Android Login Application
* Created an android application that registers, logs in and logs out users. The user information is stored in a MySQLLite database on the phone. 

* The log in screen gives feedback such as "Invalid credentials".
<kbd><img alt="Login screen with error" src="https://github.com/tanyaanisimova/490-web-mobile/blob/master/Lab%202/documentation/login-error.png"/></kbd>

* If a user does not have an account they can register. 
<kbd><img alt="Registration screen" src="https://github.com/tanyaanisimova/490-web-mobile/blob/master/Lab%202/documentation/registration-screen.png"/></kbd>

* The registration screen has guidelines to help the user register. 
<kbd><img alt="Registration errors" src="https://github.com/tanyaanisimova/490-web-mobile/blob/master/Lab%202/documentation/registration-errors.png"/></kbd>

* Users can upload a picture.
<kbd><img alt="Upload picture" src="https://github.com/tanyaanisimova/490-web-mobile/blob/master/Lab%202/documentation/upload-pic.png"/></kbd>

* First the errors on the fields are reset, then errors are added if any inputs are invalid. Then we query the database. If there is a result, we start the main activity and pass in the account id. If not account is found, we make a toast.
<kbd><img alt="Login code" src="https://github.com/tanyaanisimova/490-web-mobile/blob/master/Lab%202/documentation/android-login-code.png"/></kbd>

* Once logged in, the user can see their user details and profile picture. 
<kbd><img alt="Main activity" src="https://github.com/tanyaanisimova/490-web-mobile/blob/master/Lab%202/documentation/main.png"/></kbd>

* This android app is a good start. It has functioning login and registration page. The main activity needs to be updated to allow users to change their information stored in the database. Also the passwords should be hashed before being stored in the database and the application should perform the hash on passwords entered in the login page before querying the database. 
