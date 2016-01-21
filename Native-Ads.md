## Using the Native Ad API in Android
The Native Ad API allows you to build a customized experience for the ads you show in your app. When using the Native Ad API, instead of receiving an ad ready to be displayed, you will receive a group of ad properties such as a title, an image, a call to action, and you will have to use them to construct a custom view where the ad is shown.

There are three actions you will need to take to implement this in your app:

- Request an ad
- Use the returned ad metadata to build a custom native UI
- Register the ad's view with the AdManager instance

#### Implementation
Now, add the following code at the top of your activity class in order to import the PingStartSDK:  

		import com.pingstart.adsdk.AdManager;
		import com.pingstart.adsdk.NativeListener;
		import com.pingstart.adsdk.model.Ad;
Next, instantiate an AdManager object and make a request to load an ad.

        private AdManager mAdsManager;
        @Override
        public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        //YOUR_PLACEMENTID1 is cpm first, YOUR_PLACEMENTID2 is fill-rate first
        mAdsManager = new AdManager(this, YOUR_PUBLISHERID, YOUR_SLOTID, YOUR_PLACEMENTID1, YOUR_PLACEMENTID2);
        mAdsManager.setListener(new NativeListener() {

        @Override
        public void onAdError() {
			// Ad failed to load. 
			// Add code to hide the ad's view
        }

        @Override
         public void onAdLoaded(Ad ad) {
			// Ad was loaded. 
			// Add code to show the ad's view
			TextView titleView = new TextView(this);
			TextView bodyView = new TextView(this);
			ImageView iconView = new ImageView(this);
			ImageView converView = new ImageView(this);
			Button adButton = new Button(this);
			if(ad != null){
				titleView.setText(ad.getTitle());
				bodyView.setText(ad.getDescription());
				ad.displayIcon(iconView);
				ad.displayCoverImage(converView);
				adButton.setText(ad.getAdCallToAction());
				mAdsManager.registerNativeView(adButton);
			}
        }

        @Override
        public void onAdOpened() {
			// Use this function to detect when an ad was opened.
        }

        @Override
        public void onAdClicked() {
			// Use this function to detect when an ad was clicked.
        }
        });
        mAdsManager.loadAd();
        }
	
Please note that you must register the ad's view with the AdManager instance to enable that. To make the whole view clickable register the view using:

		mAdsManager.registerNativeView(adButton);
		
In cases where you re-use the view to show different ads over time, make sure to call unregisterView() and reLoadAd() before registering the same view with a different instance of AdManager.

> Note: If your SDK version is less than 3.1.0, instantiate the AdManager object like this:

		mAdsManager = new AdManager(this, YOUR_PUBLISHERID, YOUR_SLOTID, YOUR_PLACEMENTID, true);
	
> Note: When an ad is loaded, the following properties will include some value: title, description, icon, coverImage and callToAction. Other properties might be null or empty. Make sure your code is strong enough to handle these cases.	
	
> Note: Use the publisherId and slotId you obtained on the [Getting Started](https://github.com/Trisaa/PingStartSDK_Sample/wiki/PingStartSDK-Intergration) guide.

> Note: The callback onAdClicked may not be called sometimes, it's called only when the type of the ad is "app", but the callback onAdOpened will be called whenever the ad is openned in market or browser.Make sure your code is strong enough to deal with this situation.

> Note: Ad metadata that you receive can be cached and re-used for up to 1 hours. If you plan to use the metadata after this time period, make a call to load a new ad.

Lastly, add the following code to your activity's onDestroy() function to release resources the AdManager use:

		@Override
		public void onDestroy() {
			super.onDestroy();
            if(mAdsManager != null){
			    mAdsManager.destroy();
			}
		}