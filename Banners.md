## Adding Ad Banners to your Android app
The PingStartSDK allows you to monetize your Android apps with both PingStart ads and Facebook ads. This guide explains how to add banner ads to your app.
#### Implementation
Now, add the following code at the top of your activity class in order to import the PingStartSDK:  

		import com.pingstart.adsdk.AdManager;
		import com.pingstart.adsdk.BannerListener;
		import com.pingstart.adsdk.model.Ad;
Next, instantiate an AdManager object and make a request to load an ad.

        private AdManager mAdsManager;
        @Override
        public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
		//YOUR_PLACEMENTID1 is cpm first, YOUR_PLACEMENTID2 is fill-rate first
        mAdsManager = new AdManager(this, YOUR_PUBLISHERID, YOUR_SLOTID, YOUR_PLACEMENTID1, YOUR_PLACEMENTID2);
        mAdsManager.setListener(new BannerListener() {

        @Override
        public void onAdError() {
			// Ad failed to load. 
			// Add code to hide the ad's view
        }

        @Override
         public void onAdLoaded(Ad ad) {
			// Ad was loaded. 
			// Add code to show the ad's view
			LinearLayout bannerContainer = new LinearLayout(this);
			bannerContainer.addView(mAdsManager.getBannerView());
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
	
> Note: The parameter "this" must be an instance of Activity, because we need it to construct a banner view.
		
> Note: Use the publisherId and slotId you obtained on the [Getting Started](https://github.com/Trisaa/PingStartSDK_Sample/wiki/PingStartSDK-Intergration) guide.

> Note: The callback onAdClicked may not be called sometimes, it's called only when the type of the ad is "app", but the callback onAdOpened will be called whenever the ad is openned in market or browser.Make sure your code is strong enough to handle these cases.

Lastly, add the following code to your activity's onDestroy() function to release resources the AdManager use:

		@Override
		public void onDestroy() {
			super.onDestroy();
            if(mAdsManager != null){
			    mAdsManager.destroy();
			}
		}