[Google Ads]: https://admob.google.com/home
[Unity Ads]: https://unity.com/solutions/unity-ads
[IronSource]: https://www.ironsrc.com
[Kidoz]: https://kidoz.net
[SuperAwesome]: https://www.superawesome.com
[LiftoffMonetize]: https://liftoff.io
[AppLovin]: https://www.applovin.com
[InMobi]: https://www.inmobi.com
[AudienceNetwork]: https://www.facebook.com/business/marketing/audience-network
[MyTarget]: https://target.my.com
[Mintegral]: https://www.mintegral.com
[Pangle]: https://www.pangleglobal.com
[Yandex Ads]: https://yandex.com/dev/mobile-ads
[Chartboost]: https://www.chartboost.com
[DTExchange]: https://www.digitalturbine.com
[Bigo]: https://www.adsbigo.com

> :zap: Before you start  
> Make sure you have correctly [setup the project](Home).
***

- [Add Ads Solution](#add-ads-solution)
- [Advanced integration](#advanced-integration)
***

| Prerequisites       |    |
|---------------------|----|
| Minimum SDK version | 23 |
| Compile SDK version | 34 |

## Add CAS SDK
The CAS SDK provide a Gradle Plugin to simplify and automate certain integration steps.
Our plugin will automatically add mediated network dependencies to your project, which you configure in an `cas` block.

In your Android module Gradle file (usually `<project>/android/app/build.gradle`), add the CAS services plugin inside the `plugins` block.
```groovy
plugins {
    id("com.cleveradssolutions.gradle-plugin") version "3.9.7"
}

cas {
    // Plugin configuration
}
```

> [!NOTE]  
> To receive release updates [![Subscribe](https://img.shields.io/github/watchers/cleveradssolutions/CAS-Android?label=Subscribe&style=social)](https://github.com/cleveradssolutions/CAS-Android/subscription)

## Add Ads Solution
CAS is a mediation platform that requires selecting desired ad networks for monetizing your application.

You can choose one of the ready-made solutions or integrate each adapter separately. Such solutions do not require you to add each network adapter separately.

If you already know what to expect from ad networks and are ready to select the set of adapters yourself, after completing the steps on this page, please refer to the Advanced Integration page. Or consult your account manager for assistance.

Add one of the following lines of the standard Clever Ads Solution to module `build.gradle` file.
### An Optimal Ads Solution
Contains a number of stable ads networks that are recommended for use in most applications:  
[Google Ads], [Unity Ads], [IronSource], [LiftoffMonetize], [InMobi], [Yandex Ads], [Mintegral], [Pangle], [Chartboost], [DTExchange], [AppLovin], [AudienceNetwork], [Bigo], CASExchange.

```groovy
cas {
    includeOptimalAds = true
}
```

> [!WARNING]  
> Please note that some ad networks require you to do Additional integration steps: [Google AdMob](Additional-Google-AdMob-steps), [Meta AudienceNetwork](Additional-Meta-AudienceNetwork-steps), [Yandex Mobile Ads](Additional-Yandex-Mobile-Ads-steps).

### A Families Ads Solution
Designed for applications tagged at a children's audience and fully compatible with the [Google Play Families Policies](https://support.google.com/googleplay/android-developer/answer/12918983?hl=en). Contains:  
[Google Ads], [Unity Ads], [IronSource], [LiftoffMonetize], [InMobi], [Chartboost], [DTExchange], [Kidoz], [SuperAwesome].

```groovy
cas {
    includeFamiliesAds = true
}
```

## Google Advertising Identifier
The [Advertising ID](https://support.google.com/googleplay/android-developer/answer/6048248?hl=en) is a unique, user-resettable, and user-deletable ID for advertising, provided by Google Play services.

```groovy
cas {
    useAdvertisingId = true
}
```

> [!NOTE]  
> Your must define `cas.useAdvertisingId = false`
> - If the target audience for app only includes children as described in the [Families Policy](https://support.google.com/googleplay/android-developer/answer/9893335?sjid=10683822576513227860-EU)
> - If app are building for devices that do not utilize Google Play Services, skip this step. For example Amazon or Huawei.

## Optional permissions
The following permissions are not required for our SDK or 3rd-party SDKs to function, but including them in your `AndroidManifest.xml` may result in improved eCPM and user experience.
```xml
<uses-permission android:name="android.permission.READ_PHONE_STATE" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
```

***
> 🔗 **Done! What’s Next?**  
>
> - [Link the project](Link-the-project) with CAS service
> - Get started implementation with [Privacy Regulations](Privacy-Regulations)
> - Follow additional steps to integrate some ad networks if used:
  >   - [Google AdMob](Additional-Google-AdMob-steps)
  >   - [Meta AudienceNetwork](Additional-Meta-AudienceNetwork-steps)
  >   - [Yandex Mobile Ads](Additional-Yandex-Mobile-Ads-steps)
> - Don’t forget to implement [app-ads.txt](https://github.com/cleveradssolutions/App-ads.txt#cleveradssolutions-app-adstxt)
> - Start your [Cross promotion](Cross-promotion) campaign with Clever Ads Solutions.