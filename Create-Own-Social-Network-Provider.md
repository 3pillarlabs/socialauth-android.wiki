This articles describes how you can create your own social network provider. In SocialAuth Android 3.0 we have introduced GenericProvider that can help you to achieve this task.

Steps
1. You first need to have following things with you :
   * See the provider you are looking to create support OAuth2 or OAuth1. 
   * Note down Authorization URL, Request URL(for oAUTH1 only), Access Token URL , Any custom permissions 
     require to access data(optional,some social client define it as scope also ex : full_profile for 
     linkedin). You can get it from the documentation on developer website of provider.
   * Create consumer key and consumer secret.
   
