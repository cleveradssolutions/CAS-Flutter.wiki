Rewarded ad units enable users to play games, take surveys, or watch videos to earn in-app rewards, such as coins, extra lives, or points.

This guide explains how to integrate rewarded video ads into an Android app.

```mermaid
flowchart TD

A[isAutoloadEnabled] -->|auto| L((load))
L -->|success| R([onAdLoaded])
L -->|fail| F([onAdFailedToLoad])
F -->|delay| A
R --> RL[isLoaded]
S((show)) --> RL
RL -->|success| SR([onAdShowed])
RL -->|fail| SF([onAdFailedToShow])
SR --> I([onAdImpression])
SR --> C([onAdClicked])
I --> UR([onUserEarnedReward])
UR --> D([onAdDismissed])
D --> A
SF --> A
```


## Create Ad instance
Ad instance can be initialized along with the widget state before `initState`.
```dart
import 'package:clever_ads_solutions/clever_ads_solutions.dart';

class _HomeScreenState extends State<HomeScreen> {

  final _rewarded = CASRewarded.create(_casId);

  @override
  void initState() {
    ...
  }
```

The SDK provides the capability to create and precache multiple ad instances, enabling uninterrupted sequential ad display. CAS SDK will load mediation ads in order for each created instance.

## Create Ad Content callback
The `com.cleveradssolutions.sdk.screen.ScreenAdContentCallback` handles events related to displaying your `CASRewarded`. Callbacks are called on the main thread. Before showing ad, make sure to `setContentCallback()`.

```dart
final ScreenAdContentCallback _adContentCallback = ScreenAdContentCallback(
  onAdLoaded: (ad) {
    // (Optional) Called when the ad content has been successfully loaded.
  },
  onAdFailedToLoad: (ad, error) {
    // (Optional) Called when the ad content fails to load.
  },
  onAdShowed: (ad) {
    // (Optional) Called when the ad content is successfully shown.  
  },
  onAdFailedToShow: (ad, error) {
    // (Optional) Called when the ad content fails to show.  
  },
  onAdClicked: (ad) {
    // (Optional) Called when the ad content is clicked by the user.  
  },
  onAdDismissed: (ad) {
    // (Optional) Called when the ad content is dismissed.  
  },
);
```

> [!NOTE]
> - Read more about `AdContentInfo` structure in [Impression Level Data](Impression-Level-Data).
> - Attempting to load a new ad from the `onAdFailedToLoad()` method is strongly discouraged. Limit ad load retries to avoid continuous failed ad requests in situations such as limited network connectivity.
> - When an error occurs during ad impression, executed the `onAdFailedToShow` only.  In this case the `onAdDismissed` will not be executed, since the impression is not considered successful.

## Load Ad
The next step is to fill out the `load()` method and handle the ad load callbacks.
```dart
@override
void initState() {
  _rewarded.contentCallback = _adContentCallback;
  _rewarded.load();
}
```

You can use ad load calls to build up a cache of preloaded ads before you intend to show them, so that ads can be shown with zero latency when needed. Since ads expire after an hour, you should clear this cache and reload with new ads every hour.

### Autoload mode
If enabled, the ad will automatically load new content when the current ad is dismissed or completed. Additionally, it will automatically retry loading the ad if an error occurs during the loading process.

```dart
@override
void initState() {
  _rewarded.contentCallback = _adContentCallback;
  _rewarded.setAutoloadEnabled(true);
}
```
By default autoload disabled.

## Show Ad
When you show a rewarded ad, you will use an `OnRewardEarnedListener` object to handle reward for the user.

```dart
_rewarded.show(OnRewardEarnedListener(onUserEarnedReward: (ad) {
  // Called when a user earns a reward from the ad.
  // TODO: Reward the user
}));
```

## Extra fill Interstitial Ad
Controls whether interstitial ads are shown as a fallback when a rewarded video ad has no available fill. Interstitial ads do not require the user to watch the entire ad to completion. However, the `OnRewardEarnedListener` will still be triggered as if the user completed the rewarded video.
This option is enabled by default. You can disable extra fill by following line:
```dart
_rewarded.setExtraFillInterstitialAdEnabled(false);
```

## Mute Ad sounds
Indicates if the application’s audio is muted. Affects initial mute state for all ads.  
Use this method only if your application has its own volume controls.
```dart
CAS.settings.setMutedAdSounds(true);
```

## Release ad resource
It is important to `destroy()` loaded but not displayed ads.
```dart
@override
void dispose() {
  _rewarded.destroy();
  super.dispose();
}
```

***
> 🔗 **Next**  
> [Targeting options](Targeting-options)
