# Auth Website
* Created a website that registers, logs in and logs out users. Some pages can only be viewed when a user has been logged in. We use sessions are used to track the logged in user.

<kbd><img alt="Account" src="https://github.com/tanyaanisimova/490-web-mobile/blob/master/Lab%202/documentation/auth-login-screen.png"/></kbd>

* When logging a user in, first the inputs are checked, then database is queried to make sure the email address isn't already in use. Finally, it creates a user in the database and stores the information to the session. 
<kbd><img alt="Account" src="https://github.com/tanyaanisimova/490-web-mobile/blob/master/Lab%202/documentation/login.png"/></kbd>

<kbd><img alt="Account" src="https://github.com/tanyaanisimova/490-web-mobile/blob/master/Lab%202/documentation/auth-registration-screen.png"/></kbd>

* The user information is stored in a MySQL database. 
<kbd><img alt="Account" src="https://github.com/tanyaanisimova/490-web-mobile/blob/master/Lab%202/documentation/schema.png"/></kbd>

* Authorization function is used to make sure a user is logged in to see the courses and account pages. 
<kbd><img alt="Account" src="https://github.com/tanyaanisimova/490-web-mobile/blob/master/Lab%202/documentation/unath-code.png"/></kbd>

* If there is no user logged in, we display a message. 
<kbd><img alt="Account" src="https://github.com/tanyaanisimova/490-web-mobile/blob/master/Lab%202/documentation/unath.png"/></kbd>

* Logging out a user requires destroying the session and removing the user variable. 
<kbd><img alt="Account" src="https://github.com/tanyaanisimova/490-web-mobile/blob/master/Lab%202/documentation/logout.png"/></kbd>

* Once logged in, the user can see all the courses and their status for each course. 
<kbd><img alt="Account" src="https://github.com/tanyaanisimova/490-web-mobile/blob/master/Lab%202/documentation/courses.png"/></kbd>

* Users can also view their account which shows their user details and the courses they have passed or are currently enrolled in. 
<kbd><img alt="Account" src="https://github.com/tanyaanisimova/490-web-mobile/blob/master/Lab%202/documentation/account.png"/></kbd>

# Android Login Application
* Created an android application that registers, logs in and logs out users. The user information is stored in a MySQLLite database on the phone. 

* The log in screen gives feedback such as "Invalid credentials".
<kbd><img alt="Account" src="https://github.com/tanyaanisimova/490-web-mobile/blob/master/Lab%202/documentation/login-error.png"/></kbd>

* If a user does not have an account they can register. 
<kbd><img alt="Account" src="https://github.com/tanyaanisimova/490-web-mobile/blob/master/Lab%202/documentation/registration-screen.png"/></kbd>

* The registration screen has guidelines to help the user register. 
<kbd><img alt="Account" src="https://github.com/tanyaanisimova/490-web-mobile/blob/master/Lab%202/documentation/registration-errors.png"/></kbd>

* Users can upload a picture.
<kbd><img alt="Account" src="https://github.com/tanyaanisimova/490-web-mobile/blob/master/Lab%202/documentation/upload-pic.png"/></kbd>

* Once logged in, the user can see their user details and profile picture. 
<kbd><img alt="Account" src="https://github.com/tanyaanisimova/490-web-mobile/blob/master/Lab%202/documentation/main.png"/></kbd>
