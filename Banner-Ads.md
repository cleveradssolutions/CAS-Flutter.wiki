> :zap: Before you start  
> Make sure you have correctly [Initialize SDK](Initialize-CAS). 

- [Ad size](#ad-size)
  - [Adaptive Banners](#adaptive-banners)
- [Load an Ad](#load-an-ad)
- [Ad Availability](#ad-availability)
- [Display the Ad](#display-the-ad)
- [Ad events](#ad-events)
- [Ad position](#ad-position)
- [Current rect in pixels](#current-rect-in-pixels)
- [Ad refresh rate](#ad-refresh-rate)
- [Free ad memory](#free-ad-memory)
***

Banner ads are rectangular image or text ads that occupy a spot on screen. They stay on screen while users are interacting with the app, and can refresh automatically after a certain period of time. If you're new to mobile advertising, they're a great place to start.  

This guide shows you how to integrate banner ads from CAS into a Flutter app. In addition to code snippets and instructions, it also includes information about sizing banners properly.  

## Ad size
| Size in dp (WxH) |      Description     |    Availability    |  AdSize |
|:----------------:|:--------------------:|:------------------:|:----------------:|
|      320x50      |    Standard Banner   | Phones and Tablets |      Banner      |
|      728x90      |    IAB Leaderboard   |       Tablets      |    Leaderboard   |
|      300x250     | IAB Medium Rectangle | Phones and Tablets | MediumRectangle |
| Adaptive | Adaptive banner | Phones and Tablets | AdaptiveBanner |
| 320x50 or 728x90 | Smart Banner | Phones and Tablets | SmartBanner |

>❕ Typically, Smart Banners on phones have a `Banner` size. Or on tablets a `Leaderboard` size.

# Declarative way

Since 3.6.0 version, you could use Banner Ad as widget in your tree:

```dart
@override
Widget build(BuildContext context) {
    return BannerView(
      key: _bannerViewKey,
      size: AdSize.Banner,
      isAutoloadEnabled: true,
      refreshInterval: 20,
      listener: new BannerListener(size: AdSize.Banner),
    );
}
```

To get ad availability or force load next add, you could pass key to widget and call `key.currentState.loadNextAd()` or `key.currentState.isAdReady()`.

To get lifecycle events of ad, you could extend `AdViewListener` class and pass it to `listener` prop.

To disable autoload, simply pass `false` to `isAutoloadEnabled` prop.

If you want to use custom refresh interval, just pass seconds to `refreshInterval` prop.

To change size, set value of `AdSize` enum to widget `size` property.

# Imperative way

Get the ad view interface for specific `AdSize`:
```dart
CASBannerView view = manager.getAdView(AdSize.Banner);
```

> <img alt="Info" src="https://github.com/cleveradssolutions/.github/blob/main/badge/info.svg"><br>
> If a view for specific size has already been created then a reference to it will be returned without creating a new one.  


### Adaptive banners 
Adaptive banners are the next generation of responsive ads, maximizing performance by optimizing ad size for each device.  
To pick the best ad size, adaptive banners use fixed aspect ratios instead of fixed heights. This results in banner ads that occupy a more consistent portion of the screen across devices and provide opportunities for improved performance.
- The height of adaptive banners cannot be less than 50 dp and more than 250 dp.  
- The width of adaptive banners cannot be less than 300 dp.  
- The adaptive banners use fixed aspect ratios instead of fixed heights.

> ⭐ After changing the screen orientation, the width of the banner changes automatically to the current screen width. This will destroy the current ad content and load a new one.

## Load an Ad
**:star:** By default, the auto-load ads mode is used and a load method does not need to be called.  
If you use `LoadingManagerMode.Manual` then please call load after `manager.GetAdView()`.  
Also you can use the load for cancel current impression and load next ad.
```dart
view.loadBanner();
```

## Ad Availability
You can ask for the ad availability directly by calling the following function:
```dart
bool bannerLoaded = view.isBannerReady();
```
> <img alt="Issue" src="https://github.com/cleveradssolutions/.github/blob/main/badge/issue.svg"><br>

## Display the Ad
The newly created `AdView` has an inactive state.  
When you are ready to show the ad on the screen, simply call the following method:
```dart
view.showBanner();
```
When you need to hide AdView from the user, just deactivate it:
```dart
view.hideBanner();
```
> <img alt="Info" src="https://github.com/cleveradssolutions/.github/blob/main/badge/info.svg"><br>
> You can change the banner's activity even if it is not ready to be shown yet. When the ad is ready, banner will shown automatically.

## Ad events
To further customize the behavior of your ad, you can hook into a number of events in the ad's lifecycle: loading, opening, closing, and so on. Listen for these events by registering a delegate for the appropriate event, as shown below.

```dart
view.setAdListener(BannerListener());

class BannerListener extends AdViewListener {
  @override
  void onAdViewPresented() {
    // Called when the ad presented.
  }

  @override
  void onClicked() {
    // Called when the user clicks on the Ad
  }

  @override
  void onFailed(String? message) {
    // Сalled when an error occurred with the ad.
  }

  @override
  void onImpression(AdImpression? adImpression) {
    // Called when the ad view did present for user with `AdMetaData` about the impression.
  }

  @override
  void onLoaded() {
    // Called when the ad loaded and ready to present.
  }
}
```
> ⭐ Read more about event `OnImpression` with [Impression Level Data](Impression-Level-Data) and `AdMetaData`.  

## Ad position
The position where the banner ad should be placed. The `CAS.AdPosition` enum lists the valid ad position values.  
By default, the banner ad is centered at the bottom.  
Changing the position of a banner ad **does not destroy** the current banner or load a new one.  

Change the banner position on screen using the following method:
```dart
view.setBannerPosition(AdPosition.TopCenter);
```

Use the `setBannerPosition(offsetX, offsetY)` for greater control over where a AdView is placed on screen than what's offered by `AdPosition` values.
```dart
adView.setBannerPositionWithOffset(xOffsetInDP, yOffsetInDP);
```
> <img alt="Info" src="https://github.com/cleveradssolutions/.github/blob/main/badge/info.svg"><br>
> The top-left corner of the AdView will be positioned at the `x` and `y` values passed to the method, where the origin is the top-left of the screen.  
The coordinates on the screen are determined not in pixels, but in Density-independent Pixels(DP).  
> When the ad view is positioned using coordinates, the `adView.position` == `AdPosition.TopLeft`.

## Ad Refresh rate
An ad unit’s automatic refresh rate (in seconds) determines how often a new ad request is generated for that ad unit.  
We recommended using refresh rate 30 seconds. However, you can choose any value you want longer than 10 seconds.  

> <img alt="Info" src="https://github.com/cleveradssolutions/.github/blob/main/badge/info.svg"><br>
> Ad requests should not be made when the device screen is turned off.  

Change the banner automatic refresh rate using the following method:
```dart
view.setBannerAdRefreshRate(refreshIntervalInSeconds);
```
Or disable automatic refresh ads with method:
```dart
view.disableBannerRefresh();
```

## Free ad memory
If you no longer need the `AdView` with specific size, please call `IDisposable.Dispose()` to free memory.
```cs
view.disposeBanner();
```

After calling `Dispose()`, you can use [getAdView()](#ad-size) method to create a new view.

> <img alt="Example" src="https://github.com/cleveradssolutions/.github/blob/main/badge/example.svg"><br>
> - [HelloWorld example](https://github.com/cleveradssolutions/CAS-Unity-Sample/blob/master/Assets/SampleCSharp/CSharpSampleController.cs) — a minimal implementation of all ad formats 

***
>  🔗 **Done! What’s Next?**  
>
> - Try another ad format:
>   - [Interstitial Ads](Interstitial-Ads)
>   - [Rewarded Ads](Rewarded-Ads)
> - Read more about [Impression level data](Impression-Level-Data).