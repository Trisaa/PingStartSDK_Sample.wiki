## Using the Multiple Native Ad API in Android
The NativeAdsManager allows you to load a set of Native Ads and then use them within your application.

#### Implementation
Now, add the following code at the top of your activity class in order to import the PingStartSDK:  

		import com.pingstart.adsdk.NativeAdsManager;
		import com.pingstart.adsdk.model.Ad;
Next, instantiate an NativeAdsManager object and make a request to load ads.

		private NativeAdsManager mNativeAdsManager;

		@Override
		protected void onCreate(Bundle savedInstanceState) {
			super.onCreate(savedInstanceState);
			setContentView(R.layout.activity_main);
			mNativeAdsManager = new NativeAdsManager(this, YOUR_PUBLISHERID, YOUR_SLOTID, numAdsRequested);
			mNativeAdsManager.setListener(new NativeAdsManager.AdsListener() {
				@Override
				public void onAdError() {

				}

				@Override
				public void onAdLoaded(ArrayList<Ad> arrayList) {
					//an ad list has loaded, then do your own work
				}

				@Override
				public void onAdClicked() {

				}

				@Override
				public void onAdOpened() {

				}
			});
			mNativeAdsManager.loadAd();
		}
	
Please note that you must register the ad's view with the NativeAdsManager instance to enable that. To make the whole view clickable register the view using:

		mNativeAdsManager.registerNativeView(ad, adButton);

> Note: If you want to use your own facebook placementId, instantiate the NativeAdsManager object like this:

		mNativeAdsManager = new NativeAdsManager(this, YOUR_PUBLISHERID, YOUR_SLOTID, numAdsRequested, YOUR_PLACEMENTID, true);
	
> Note: When an ad is loaded, the following properties will include some value: title, description, icon, coverImage and callToAction. Other properties might be null or empty. Make sure your code is strong enough to handle these cases.	
	
> Note: Use the publisherId and slotId you obtained on the [Getting Started](https://github.com/Trisaa/PingStartSDK_Sample/wiki/PingStartSDK-Intergration) guide.

> Note: The callback onAdClicked() may not be called sometimes, it's called only when the type of the ad is "app", but the callback onAdOpened() will be called whenever the ad is openned in market or browser.Make sure your code is strong enough to deal with this situation.

> Note: The NativeAdsManager can hold at most 10 unique ads at once but the num of ads got back from the server may less than you suppose to get, make sure your code can handle these cases.

Lastly, add the following code to your activity's onDestroy() function to release resources the AdManager use:

		@Override
		public void onDestroy() {
			super.onDestroy();
            if(mNativeAdsManager != null){
			    mNativeAdsManager.destroy();
			}
		}