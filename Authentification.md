

    User registering. He sends his username (email) and password from the Registration page. authenticationService.register method is invoked then.
    Then authenticationService.register makes a call to the backend to '/registration' endpoint with user credential from the previous step.
    New record added to database. But user is still disabled.
    After pushing submit button user receives an email to indicated address from step 1. Email contains inside a link with a token. Token is available only 5 minutes from creating. User has to click on the link from email in order to confirm registration. After request /registration/confirm?token=" + token from link user becomes enabled and co further.
    /login component has method 'checkLogin'. Inside the method authenticate from authenticationService invokes. Method makes a call to backend using next parameters:

    URL: /login/validateLogin
    options: headers, where headers = const headers = new HttpHeaders({Authorization: 'Basic ' + btoa(username + ':' + password)})

    Spring security get a call from frontend. If user exists in Database and user is ENABLED=TRUE then previous call from step6 is success and user is redirected to /home page. Else alertService.error(error) is invoked.

