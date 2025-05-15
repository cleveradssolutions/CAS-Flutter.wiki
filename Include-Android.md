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
> Make sure you have correctly [set up the project](Home).
***

- [Integration CAS SDK](#Integration-CAS-SDK)
- [Google Advertising Identifier](#Google-Advertising-Identifier)
- [Mediated Networks](#Mediated-Networks)
- [Optional permissions](#Optional-permissions)
***

| Prerequisites       |    |
|---------------------|----|
| Minimum SDK version | 23 |
| Compile SDK version | 34 |

## Integration CAS SDK
The CAS SDK provide a Gradle Plugin to simplify and automate certain integration steps.
Our plugin will automatically add mediated network dependencies to your project, which you configure in an `cas { }` block.

In your module **(app-level)** Gradle file (usually `<project>/<app-module>/build.gradle`), add the CAS services plugin inside the `plugins` block.
```groovy
plugins {
  id("com.android.application") // before CAS plugin
  id("com.cleveradssolutions.gradle-plugin") version "4.0.2"
}

cas {
  // Plugin configuration
}
```

> [!NOTE]  
> To receive release updates [![Subscribe](https://img.shields.io/github/watchers/cleveradssolutions/CAS-Flutter?label=Subscribe&style=social)](https://github.com/cleveradssolutions/CAS-Flutter/subscription)

### Google Advertising Identifier
The [Advertising ID](https://support.google.com/googleplay/android-developer/answer/6048248?hl=en) is a unique, user-resettable, and user-deletable ID for advertising, provided by Google Play services.

```groovy
cas {
    useAdvertisingId = true
}
```

> [!NOTE]  
> An application must not use an advertising identifier if **at least one** of the following conditions is true:
> - The app’s target audience includes **only children**, as defined in the [Families Policy](https://support.google.com/googleplay/android-developer/answer/9893335?sjid=10683822576513227860-EU).
> - The app is being built for **devices that do not use Google Play Services** (e.g. Amazon or Huawei devices).

## Mediated Networks
CAS.AI SDK offers three integration paths. Choose one based on your app’s target audience.
If you're unsure which solution best fits your application, please contact your account manager.

#### Optimal Ads Solution
Recommended for **most applications** targeting a **general or mixed audience**. Includes a broad set of stable, high-performance networks:
[Google Ads], [Unity Ads], [IronSource], [LiftoffMonetize], [InMobi], [Yandex Ads], [Mintegral], [Pangle], [Chartboost], [DTExchange], [AppLovin], [AudienceNetwork], [Bigo], CASExchange

```groovy
cas {
    includeOptimalAds = true
}
```

> [!WARNING]  
> Please note that some ad networks require you to do Additional integration steps: [Google AdMob](Google-Plays-Families-Policy.md), [Meta AudienceNetwork](Additional-Meta-AudienceNetwork-steps), [Yandex Mobile Ads](Additional-Yandex-Mobile-Ads-steps).

#### Families Ads Solution
Required for applications **directed exclusively at children**, in accordance with the [Google Play Families Policy](https://support.google.com/googleplay/android-developer/answer/12918983?hl=en). Networks included:
[Google Ads], [Unity Ads], [IronSource], [LiftoffMonetize], [InMobi], [Chartboost], [DTExchange], [Kidoz], [SuperAwesome]

```groovy
cas {
    includeFamiliesAds = true
}
```

> [!WARNING]  
> Please note that some ad networks require you to do Additional integration steps: [Google AdMob](Google-Plays-Families-Policy.md)

#### Choice networks
Advanced publishers who are familiar with ad network integrations can choose their own set of adapters. If you have any questions or need assistance, please contact your account manager.

Follow the instructions on the [Include Android Advanced](Include-Android-Advanced) page.

### Optional permissions
The following permissions are not required for our SDK or 3rd-party SDKs to function, but including them in your `AndroidManifest.xml` may result in improved eCPM and user experience.

```xml
<uses-permission android:name="android.permission.READ_PHONE_STATE" />  
```


***
> 🔗 **Next**  
>  [Initialization](Initialize-CAS)