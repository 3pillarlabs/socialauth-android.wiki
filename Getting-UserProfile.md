
SocialAuth Android lets you you get user profile after authentication. All the providers support this functionality.


https://socialauth-android.googlecode.com/svn/wiki/images/profile.png


###Implementation
```
private final class ResponseListener implements DialogListener 
{
   public void onComplete(Bundle values) {
   
      adapter.getUserProfileAsync(new ProfileDataListener());			
   }
}

// To receive the profile response after authentication
private final class ProfileDataListener implements SocialAuthListener<Profile> {

@Override
public void onExecute(Profile t) {

   Log.d("Custom-UI", "Receiving Data");
   Profile profileMap = t;
   Log.d("Custom-UI",  "Validate ID         = " + profileMap.getValidatedId());
   Log.d("Custom-UI",  "First Name          = " + profileMap.getFirstName());
   Log.d("Custom-UI",  "Last Name           = " + profileMap.getLastName());
   Log.d("Custom-UI",  "Email               = " + profileMap.getEmail());
   Log.d("Custom-UI",  "Gender  	         = " + profileMap.getGender());
   Log.d("Custom-UI",  "Country  	         = " + profileMap.getCountry());
   Log.d("Custom-UI",  "Language  	         = " + profileMap.getLanguage());
   Log.d("Custom-UI",  "Location 	         = " + profileMap.getLocation());
   Log.d("Custom-UI",  "Profile Image URL  = " + profileMap.getProfileImageURL());
}
```