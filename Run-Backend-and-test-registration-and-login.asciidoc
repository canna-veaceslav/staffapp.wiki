At this stage, all the required models for the application have been implemented. These are tables for users, which are used by Spring Security, for authorization and registration. This is a table with tokens that are also used for security. These are tables by an employee, locations (for layout), items, and their historical duplicates.

At the moment, only registration and authorization in the application have been implemented. The rendering of the views is for example purposes ONLY. The visualization of the login page uses the standard view provided by the security. Other views are not set yet.
To test the current functionality you need:

    Copy code from the source repo( https://github.com/canna-veaceslav/staffapp.git )
    Must be oracle installed with database = DBINT, user=staffapp, password=staffapp
    Must be Postman installed.
    Rum Backend application from IDEA
    Open localhost:8080 in your browser.
    You can use admin/admin to login as the default user for administrator.
    To register standard user send a post http request via Postman like this: HTTP address: http://localhost:8080/registration/ request body: { "firstName":"firstname", "lastName":"lastname", "email":"yourmail@mail.com", "password":"password" }
    If the user with such email is not active yet you will get an email on indicated mailbox with link for activation. Use that link in order to activate user. The sender must be '[staffapp.service@gmail.com](mailto:staffapp.service@gmail.com)'
    After activation you can use your email from request as login and password as password in order to login to application. Here we go, now you have a user to log in.