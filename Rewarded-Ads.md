> :zap: Before you start  
> Make sure you have correctly [Initialize CAS](Initialize-CAS). 

- [Load an ad](#load-an-ad)
- [Check the ad availability](#check-the-ad-availability)
- [Ad Callback](#ad-callback)
- [Show the ad](#show-the-ad)
- [Allow Interstitial ads](#allow-interstitial-ads)
- [Muted Ad sounds](#muted-ad-sounds)
***
 
This guide explains how to integrate rewarded video ads into an Android app.  

## Load an ad
> <img alt="Info" src="https://github.com/cleveradssolutions/.github/blob/main/badge/info.svg"><br>
> By default, the **auto-load ads mode is used** and a load method does not need to be called.
> Call manual load ad before each show if you use `LoadingManagerMode.Manual` only.

Manual load Rewarded ads.   
```dart
manager.loadRewarded();
```

You can get a callback for the successful loading of the ads:  
```dart
manager.setAdLoadCallback(LoadCallback());

class LoadCallback extends AdLoadCallback {
  @override
  void onAdFailedToLoad(AdType adType, String? error) {
    if (adType == AdType.Rewarded) {
       // Rewarded failed to load with error 
    }
  }

  @override
  void onAdLoaded(AdType adType) {
    if (adType == AdType.Rewarded) {
       // Rewarded loaded 
    }
  }
}
```

## Check the ad availability
You can ask for the ad availability directly by calling the following function:
```dart
bool adLoaded = manager.isRewardedAdReady();
```

## Ad Callback
The `AdCallback` handles events related to displaying your Rewarded ad.
```dart
class InterstitialListener extends AdCallback {
  @override
  void onClicked() {
    // Called when ad is clicked
  }

  @override
  void onClosed() {
    // Called when ad is dismissed
  }

  @override
  void onComplete() {
    // Called when ad is completed
  }

  @override
  void onImpression(AdStatusHandler? adStatusHandler) {
    // Called when ad is paid.
  }

  @override
  void onShowFailed(String? message) {
     // Called when ad fails to show. 
  }

  @override
  void onShown() {
      // Called when ad is shown.
  }
}
```

> <img alt="Warning" src="https://github.com/cleveradssolutions/.github/blob/main/badge/warning.svg"><br>
> When an error occurs during ad impression, executed the `onShowFailed()` only.  
`onClosed()` in this case will not be executed, since the impression is not considered successful.

> <img alt="Info" src="https://github.com/cleveradssolutions/.github/blob/main/badge/info.svg"><br>
> Read more about event `onShown` with [Impression level data](Impression-Level-Data).

## Show the ad
Before displaying a rewarded ad to users, you must present the user with an explicit choice to view rewarded ad content in exchange for a reward. Rewarded ads must always be an opt-in experience.  

The `showRewardedAd()` method requires `AdCallback` instances as arguments. 
- `callback` The callback for Rewarded ad events.  
When you show a rewarded ad, you will use an `AdCallback` object to handle reward events `onComplete()`.
```dart
manager.showRewarded(callback);
```

## Allow Interstitial ads
Sometimes a situation occurs when filling Rewarded ads is not enough, in this case, you can allow the display of Interstitial ads to receiving a reward in any case. This option will compare ad cost and serve regular interstitial ads when rewarded video ads are expected to generate less revenue.  
Interstitial Ads does not require to watch the video to the end, but the `AdCallback.onComplete()` event will be invoked in any case.  
Disabled by default.  
```dart
manager.allowInterstitialAdsWhenVideoCostAreLower(true);
```

## Muted Ad sounds
Indicates if the application’s audio is muted. Affects initial mute state for all ads.  
Use this method only if your application has its own volume controls.  
```dart
CAS.setMutedAdSounds(true);
```

***
>  🔗 **Done! What’s Next?**  
>  
> - Try another ad format:
>   - [Banner Ads](Banner-Ads)
>   - [Interstitial Ads](Interstitial-Ads)
>   - [App Open Ads](App-Open-Ads)
> - Read more about [Impression level data](Impression-Level-Data).