This option lets you integrate a bar of providers in your app as shown below :

![ShareBar](images/sharebar.png)

  * Load main.xml and create bar using LinearLayout. You can modify the bar using main.xml for your app.
   ```
    setContentView(R.layout.main);
    LinearLayout bar = (LinearLayout)findViewById(R.id.linearbar);
    bar.setBackgroundResource(R.drawable.bar_gradient);
   ```
  * Create SocialAuthAdapter object.
  * Add providers to object.
  * Pass bar object as argument to enable() method. This method will create the bar and enable providers.
  * Receive the response in ResponseListener, A Dialoglistener to listen responses.
  * Call update() to share the status.

Here is the code snippet :
```
    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.main);
      
        TextView textview = (TextView)findViewById(R.id.text);
        textview.setText("Welcome to SocialAuth Demo. We are sharing text SocialAuth Android by Share Bar.");
        
        LinearLayout bar = (LinearLayout)findViewById(R.id.linearbar);
        bar.setBackgroundResource(R.drawable.bar_gradient);
        
        // Add Bar to library
        adapter = new SocialAuthAdapter(new ResponseListener());
        
        // Add providers
        adapter.addProvider(Provider.FACEBOOK, R.drawable.facebook);
        adapter.addProvider(Provider.TWITTER, R.drawable.twitter);
        adapter.addProvider(Provider.LINKEDIN, R.drawable.linkedin);
        adapter.addProvider(Provider.MYSPACE, R.drawable.myspace);

        // Add email and mms providers
        adapter.addProvider(Provider.EMAIL, R.drawable.email);
        adapter.addProvider(Provider.MMS, R.drawable.mms);

        // For twitter use add callback method. Put your own callback url here.
        adapter.addCallBack(Provider.TWITTER, "http://socialauth.in/socialauthdemo/socialAuthSuccessAction.do");
        
        adapter.enable(bar);
    }
```



You can also use share-bar to load profile , contacts , images and feeds.

To see the functionality, view share-bar example from socialauth-android-sdk-2.6 zip on Download Page.