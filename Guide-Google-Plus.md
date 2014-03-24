###Step by Step Guide to Get GooglePlus (Google OAuth 2.0) consumer key and secrets.

1.  Login with your Gmail user id and password and click [https://code.google.com/apis/console#access]. You will view below screen after clicking API&auth - Credentials

   ![GooglePlus](images/googleplus.png)

1. Click Create New Client ID and choose Web Application and enter you callbackurl and domain name. For example : domain - http:\\socialauth.in and callback url http:\\socialauth.in\success

   ![GooglePlus](images/googleplus2.png)

1. Note ClientID and Clientsecret and add in oauth_consumer.properties file.You need to provide callback url in code. Check custom-ui example for use.

  