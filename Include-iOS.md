[Advanced integration]: Advanced-integration

[CAS Base]: https://cleveradssolutions.com
[casNotes]: https://github.com/cleveradssolutions/CAS-iOS/releases
[Google Ads]: https://admob.google.com/home
[amNotes]: https://developers.google.com/admob/ios/rel-notes
[Unity Ads]: https://unity.com/solutions/unity-ads
[unNotes]: https://github.com/Unity-Technologies/unity-ads-ios/releases
[IronSource]: https://www.ironsrc.com
[isNotes]: https://developers.ironsrc.com/ironsource-mobile/ios/sdk-change-log/
[Kidoz]: https://kidoz.net
[kzNotes]: https://github.com/Kidoz-SDK/KIDOZ_iOS_SDK_New_Example
[SuperAwesome]: https://www.superawesome.com
[saNotes]: https://github.com/SuperAwesomeLTD/sa-mobile-sdk-ios
[LiftoffMonetize]: https://liftoff.io
[vunNotes]: https://github.com/Vungle/iOS-SDK/blob/master/CHANGELOG.md
[AppLovin]: https://www.applovin.com
[alNotes]: https://github.com/AppLovin/AppLovin-MAX-SDK-iOS/releases
[InMobi]: https://www.inmobi.com
[imNotes]: https://github.com/InMobi/sdk-sample-code-ios/blob/master/CHANGELOG.md
[AudienceNetwork]: https://www.facebook.com/business/marketing/audience-network
[metaNotes]: https://developers.facebook.com/docs/audience-network/setting-up/platform-setup/ios/changelog
[MyTarget]: https://target.my.com
[mtNotes]: https://target.my.com/help/partners/mob/ioshistory/en
[Mintegral]: https://www.mintegral.com
[minNotes]: http://cdn-adn.rayjump.com/cdn-adn/v2/markdown_v2/index.html?file=sdk-m_sdk-ios&lang=en
[Pangle]: https://www.pangleglobal.com
[Yandex Ads]: https://yandex.com/dev/mobile-ads
[yaNotes]: https://github.com/yandexmobile/yandex-ads-sdk-ios/blob/master/changelog/mobileads/CHANGELOG.md
[Chartboost]: https://www.chartboost.com
[cbNotes]: https://answers.chartboost.com/en-us/child_article/ios-ios-swift
[DTEchange]: https://www.digitalturbine.com
[dtNotes]: https://developer.fyber.com/hc/en-us/articles/360010922578-Marketplace-iOS-Changelog
[Bigo]: https://www.adsbigo.com
[bigoNotes]: https://www.bigossp.com/guide/sdk/ios/version
[BidMachine]: https://bidmachine.io
[bmNotes]: https://docs.bidmachine.io/docs/ios-changelog

| Prerequisites       |       |
|---------------------|-------|
| iOS Minimum version | 13+   |
| XCode               | 15.1+ |

## Automatically configure project
Your project requires additional configurations that can be performed automatically by a special script. Just download the script and run the command.  Repeat the script before every update of the application to make sure you are using up-to-date configurations.
1. Download the [casconfig.rb](https://github.com/cleveradssolutions/CAS-iOS/releases/download/3.4.1/casconfig.rb)
   > Script version 1.1 dated November 10, 2023
2. Place the script in the directory with the app `.xcodeproj` file
3. Open the terminal window and run command:
```
ruby casconfig.rb CASID
```

> [!NOTE]  
> In most cases, a CASID is the same as your app store ID.  
> You can find an app store ID in the URL of your app’s Apple App Store URL. For example, the URL is `apps.apple.com/us/app/id123456789` then app store ID is `123456789`.
>
> If you haven't created an CAS account and registered an app yet, now's a great time to do so at https://cleveradssolutions.com  
> If you just want to experiment or test the SDK, you can skip the configuration your project.

Check the additional features of the script by running the command:
```
ruby casconfig.rb --help
```

#### Configure project without the script
Instead of using a script, you can manually complete [additional steps to configure your project](Manually-configure-project).

## Integration frameworks
Follow these steps to integrate CleverAdsSolutions with CocoaPods. CocoaPods is a dependency manager for Objective-C and Swift; it automates and simplifies the SDK integration process. See the CocoaPods Guide on [Getting Started](http://guides.cocoapods.org/using/getting-started.html) and [Using CocoaPods](http://guides.cocoapods.org/using/using-cocoapods.html) for more information.

### 1. Open Podfile
The Podfile is a specification that describes the dependencies of the targets of one or more Xcode projects. The file should simply be named `Podfile`.

### 2. Add podfile header
Add the following lines to the beginning of podfile:
```ruby
source 'https://cdn.cocoapods.org/'
source 'https://github.com/cleveradssolutions/CAS-Specs.git'

platform :ios, '13.0'
use_frameworks! :linkage => :static
$casVersion = '~> 3.9.7'
```

> [!NOTE]  
> To receive release updates [![Subscribe](https://img.shields.io/github/watchers/cleveradssolutions/CAS-Flutter?label=Subscribe&style=social)](https://github.com/cleveradssolutions/CAS-Flutter/subscription)

### 3. Add pods to your app's target
```ruby
target 'YourProjectName' do
  # There should be `pod` on ready-made solutions and/or separate adapters.
  # pod 'CleverAdsSolutions-SDK/[Solution|Adapter]', $casVersion
end
```

### 4.  Add Ads Solution
Clever Ads Solutions provide ready-made solutions for you to choose from.  
Such solutions do not require you to add each network adapter separately in dependencies. One dependency per solution is enough.
- An **Optimal Ads Solutions** contains a number of stable partner networks that are recommended for use in most applications.
```ruby
pod 'CleverAdsSolutions-SDK/Optimal', $casVersion
```
- A **Families Ads Solutions** designed for applications tagged at a children's audience.  
  The solution is NOT intended for apps in [Apple Kids Category](Apple-Kids-Category), read more below.
```ruby
pod 'CleverAdsSolutions-SDK/Families', $casVersion
```
- A **Base SDK** of CleverAdsSolutions only without dependencies on third party adapters. Using only the base SDK, you can add any adapters separately.
```ruby
pod 'CleverAdsSolutions-Base', $casVersion
```

In the following table, you can see all the ad networks supported by Clever Ads Solutions. And a list of partners that are included in the Optimal and Families Ads solutions.

|      Network      |         Optimal         |        Families         |       Notes        |
|:-----------------:|:-----------------------:|:-----------------------:|:------------------:|
|   [Google Ads]    | :ballot_box_with_check: | :ballot_box_with_check: |  [Notes][amNotes]  |
|    [Unity Ads]    | :ballot_box_with_check: | :ballot_box_with_check: |  [Notes][unNotes]  |
|   [IronSource]    | :ballot_box_with_check: | :ballot_box_with_check: |  [Notes][isNotes]  |
| [LiftoffMonetize] | :ballot_box_with_check: | :ballot_box_with_check: | [Notes][vunNotes]  |
|     [InMobi]      | :ballot_box_with_check: | :ballot_box_with_check: |  [Notes][imNotes]  |
|   [Yandex Ads]    | :ballot_box_with_check: | :ballot_box_with_check: |  [Notes][yaNotes]  |
|    [Mintegral]    | :ballot_box_with_check: | :ballot_box_with_check: | [Notes][minNotes]  |
|     [Pangle]      | :ballot_box_with_check: |   :heavy_minus_sign:    | :heavy_minus_sign: |
|   [Chartboost]    | :ballot_box_with_check: | :ballot_box_with_check: |  [Notes][cbNotes]  |
|    [DTEchange]    | :ballot_box_with_check: | :ballot_box_with_check: |  [Notes][dtNotes]  |
|    [AppLovin]     | :ballot_box_with_check: |   :heavy_minus_sign:    |  [Notes][alNotes]  |
| [AudienceNetwork] | :ballot_box_with_check: |   :heavy_minus_sign:    | [Notes][metaNotes] |
|      [Bigo]       | :ballot_box_with_check: |   :heavy_minus_sign:    | [Notes][bigoNotes] |
|      [Kidoz]      |   :heavy_minus_sign:    | :ballot_box_with_check: |  [Notes][kzNotes]  |
|  [SuperAwesome]   |   :heavy_minus_sign:    | :ballot_box_with_check: |  [Notes][saNotes]  |
|    [MyTarget]     |   :heavy_minus_sign:    |   :heavy_minus_sign:    |  [Notes][mtNotes]  |

### 5. Install pods to project
Open the terminal window and run:
```
cd into/your/project/folder/iOS
```
Run pod install with repo update:
```
pod update
```
### 6. Open XCode Workspace
Open XCode `.xcworkspace` to use cocoapods in your project.

## Advanced integration

Advanced integration makes it possible to choose any variations of mediation networks. Feel free not to use ready-made (`Optimal` or `Families`) solutions, and choose which mediated ad networks you want to integrate by copy following `dependencies` to `Podfile`:

> [!WARNING]
> - When you are not using a ready-made solution, you must add a `CleverAdsSolutions-Base` dependency.
> - Adapters pod always have a version that matches the CAS Base version for compatibility.

All adapters for supported networks are found in the `CleverAdsSolutions-SDK` pod group, and do not require additional SDK dependencies to be added.
```ruby
  pod 'CleverAdsSolutions-Base', $casVersion
  
  # The following ad pods are available for monetization to everyone
  pod 'CleverAdsSolutions-SDK/GoogleAds', $casVersion
  pod 'CleverAdsSolutions-SDK/UnityAds', $casVersion
  pod 'CleverAdsSolutions-SDK/IronSource', $casVersion
  pod 'CleverAdsSolutions-SDK/LiftoffMonetize', $casVersion
  pod 'CleverAdsSolutions-SDK/InMobi', $casVersion
  pod 'CleverAdsSolutions-SDK/Kidoz', $casVersion
  pod 'CleverAdsSolutions-SDK/SuperAwesome', $casVersion
  pod 'CleverAdsSolutions-SDK/Mintegral', $casVersion
  pod 'CleverAdsSolutions-SDK/Chartboost', $casVersion
  pod 'CleverAdsSolutions-SDK/DTExchange', $casVersion

  # The following ad pods do NOT provide monetization 
  # for Children audience.
  pod 'CleverAdsSolutions-SDK/AppLovin', $cas_version
  pod 'CleverAdsSolutions-SDK/YandexAds', $cas_version
  pod 'CleverAdsSolutions-SDK/Pangle', $cas_version
  pod 'CleverAdsSolutions-SDK/AudienceNetwork', $cas_version
  pod 'CleverAdsSolutions-SDK/Bigo', $cas_version
  pod 'CleverAdsSolutions-SDK/CASExchange', $cas_version
  pod 'CleverAdsSolutions-SDK/StartIO', $cas_version
  pod 'CleverAdsSolutions-SDK/HyprMX', $cas_version
```
After any change to `Podfile`, you need to run a terminal command to apply the changes:
```
pod update
```

> [!NOTE]
> - The Yandex Ads do NOT provide monetization in COPPA protected regions.
> - The HyprMX is focused on the USA and Canada regions only and your apps must be approved for monetization.

## Closed beta ad SDKs
> [!WARNING]  
> Access to the monetization of the beta ad sources is closed.  
> If you would like to monetize by one of these ad sources, please contact your account manager.

```ruby
  pod 'CleverAdsSolutions-SDK/Ogury', $cas_version
  pod 'CleverAdsSolutions-SDK/LoopMe', $cas_version
  pod 'CleverAdsSolutions-SDK/Madex', $cas_version
  pod 'CleverAdsSolutions-SDK/Smaato', $cas_version
```

> [!NOTE]
> - The Madex is focused on the CIS region only.
> - The Smaato is support Banner ads only.

***
> 🔗 **Done! What’s Next?**
>
> - Follow additional steps to integrate some ad networks if used:
    >   - [Meta AudienceNetwork](Additional-Meta-AudienceNetwork-steps)
> - Get started implementation with [Initialize CAS](Initialize-CAS)