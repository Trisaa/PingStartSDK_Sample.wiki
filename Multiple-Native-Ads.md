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
			//YOUR_PLACEMENTID1 is cpm first, YOUR_PLACEMENTID2 is fill-rate first
			mNativeAdsManager = new NativeAdsManager(this, YOUR_PUBLISHERID, YOUR_SLOTID, numAdsRequested, YOUR_PLACEMENTID1, YOUR_PLACEMENTID2);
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
		
It's recommended that you get ads' data ahead of the time you want to show the ad, here is how you can use it:

        mNativeAdsManager.preLoad();
		
		//Suppose we have a operation lasting for 5000ms before showing the ads
        new Handler().postDelayed(new Runnable() {
            @Override
            public void run() {
                if (mNativeAdsManager.isLoaded()) {
                    ArrayList<Ad> ads = mNativeAdsManager.getNativeAds();
					if(ads == null){
                        return;
                    }
                    for (int i = 0; i < ads.size(); i++) {
                        switch (i) {
                            case 0:
                                ads.get(0).displayCoverImage(icon1);
                                text1.setText(ads.get(0).getTitle());
                                mNativeAdsManager.registerNativeView(ads.get(0), icon1);
                                break;
                            case 1:
                                ads.get(1).displayCoverImage(icon2);
                                text2.setText(ads.get(1).getTitle());
                                mNativeAdsManager.registerNativeView(ads.get(1), icon2);
                                break;
                            case 2:
                                ads.get(2).displayCoverImage(icon3);
                                text3.setText(ads.get(2).getTitle());
                                mNativeAdsManager.registerNativeView(ads.get(2), icon3);
                                break;
                            case 3:
                                ads.get(3).displayCoverImage(icon4);
                                text4.setText(ads.get(3).getTitle());
                                mNativeAdsManager.registerNativeView(ads.get(3), icon4);
                                break;
                        }
                    }
                    mNativeAdsManager.setListener(new NativeAdsManager.AdsListener() {
                        @Override
                        public void onAdError() {

                        }

                        @Override
                        public void onAdLoaded(ArrayList<Ad> ads) {

                        }

                        @Override
                        public void onAdClicked() {
                            LogUtils.i("NativeAdsManager", " onAdClicked");
                        }

                        @Override
                        public void onAdOpened() {
                            LogUtils.i("NativeAdsManager", " onAdOpened");
                        }
                    });
                }
            }
        }, 5000);
 

> Note: If your SDK version is less than 3.1.0, instantiate the NativeAdsManager object like this:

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