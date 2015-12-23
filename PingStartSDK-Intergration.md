## Getting Started
#####1. You need to register on [PingStart](http://pingstart.com).
#####2. Get your own publisherId and create your Ads slotId.  
![step1](http://7xoww9.com1.z0.glb.clouddn.com/pingstart_step1.png)
#####3. Download the latest PingStartSDK_x.x.x and copy all jars to the "lib" directory of your project.  
![step2](http://7xoww9.com1.z0.glb.clouddn.com/pingstart_step2.png)

## Update your AndroidManifest file
#####Declare the INTERNET and ACCESS_NETWORK_STATE permissions:       
		<uses-permission android:name="android.permission.INTERNET" />
		<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
#####Register the OptimizeService and OptimizeReceiver:  
		<service android:name="com.pingstart.adsdk.OptimizeService"/> 
		<receiver android:name="com.pingstart.adsdk.OptimizeReceiver" >   
				<intent-filter> 
				<action android:name="android.net.conn.CONNECTIVITY_CHANGE" />   
				</intent-filter>  
		</receiver>  
## Implementation
[Banners](https://github.com/Trisaa/PingStartSDK_Sample/wiki/Banners)  
[Interstitial Ads](https://github.com/Trisaa/PingStartSDK_Sample/wiki/Interstitial-Ads)  
[Native Ads](https://github.com/Trisaa/PingStartSDK_Sample/wiki/Native-Ads)  
[Multiple Native Ads](https://github.com/Trisaa/PingStartSDK_Sample/wiki/Multiple-Native-Ads)  

> Note: There are features in the PingStartSDK which are not supported on Android API less than Levels 15, if you have extra needs, just contact us.

> Note: When testing your application, try to check whether your mobile's network is effective to open GooglePlay or Google.

## More
[changelog](https://github.com/Trisaa/PingStartSDK_Sample/wiki/Change-Log)  
[FAQ]()  
If you still have any question, please feel free to contact us at: developer@pingstart.com :)