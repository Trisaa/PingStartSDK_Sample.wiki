## Adding Interstitial Ads to your Android app 
The PingStartSDK allows you to monetize your Android apps with both PingStart ads and Facebook ads. This guide explains how to add interstitial ads to your app.An interstitial ad is a full screen ad that you can show in your app.
#### Implementation
Now, add the following code at the top of your activity class in order to import the PingStartSDK:  

		import com.pingstart.adsdk.AdManager;
		import com.pingstart.adsdk.InterstitialListener;
		import com.pingstart.adsdk.model.Ad;
Next, instantiate an AdManager object and make a request to load an ad.

        private AdManager mAdsManager;
        @Override
        public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        //YOUR_PLACEMENTID1 is cpm first, YOUR_PLACEMENTID2 is fill-rate first
        mAdsManager = new AdManager(this, YOUR_PUBLISHERID, YOUR_SLOTID, YOUR_PLACEMENTID1, YOUR_PLACEMENTID2);
        mAdsManager.setListener(new InterstitialListener() {
		
		@Override
        public void onAdClosed() {
            // Ad was closed           
        }

        @Override
        public void onAdError() {
			// Ad failed to load. 
        }

        @Override
         public void onAdLoaded(Ad ad) {
			// Ad was loaded. 
			// You can now display the full screen ad using this code: 
			mAdsManager.showInterstitial();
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
		
> Note: If your SDK version is less than 3.1.0, instantiate the AdManager object like this:

		mAdsManager = new AdManager(this, YOUR_PUBLISHERID, YOUR_SLOTID, YOUR_PLACEMENTID, true);
		
> Also,register the InterstitialAdActivity on the AndroidManifest file:
	
		<activity
            android:name="com.facebook.ads.InterstitialAdActivity"
            android:configChanges="keyboardHidden|orientation|screenSize" />
			
  Or if you don't want to register this activity, you can instantiate the AdManager object like this, then we will show interstitial ad in our own way:

		mAdsManager = new AdManager(this, YOUR_PUBLISHERID, YOUR_SLOTID, YOUR_PLACEMENTID1, YOUR_PLACEMENTID2, true);

> Note: The parameter "this" must be an instance of Activity, because we need it to construct a interstitial view.
		
> Note: Use the publisherId and slotId you obtained on the [Getting Started](https://github.com/Trisaa/PingStartSDK_Sample/wiki/PingStartSDK-Intergration) guide.

> Note: The callback onAdClicked() may not be called sometimes, it's called only when the type of the ad is "app", but the callback onAdOpened() will be called whenever the ad is openned in market or browser.Make sure your code is strong enough to handle these cases.

Lastly, add the following code to your activity's onDestroy() function to release resources the AdManager use:

		@Override
		public void onDestroy() {
			super.onDestroy();
			if(mAdsManager != null){
			    mAdsManager.destroy();
			}
		}