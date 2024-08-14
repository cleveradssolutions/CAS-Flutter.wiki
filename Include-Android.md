> :zap: Before you start  
> Make sure you have correctly [setup the project](Home).
***

- [Add Ads Solution](#add-ads-solution)
- [Advanced integration](#advanced-integration)

## Add Ads Solution
Clever Ads Solutions provide ready-made solutions for you to choose from.  
Such solutions do not require you to add each network adapter separately in dependencies.  
Add one of the following `dependencies` of the standard Clever Ads Solution to your `android/app/build.gradle` file.
- An **Optimal Ads Solutions** contains a number of stable partner networks that are recommended for use in most applications.  
```gradle
implementation("com.cleveradssolutions:cas:3.9.2")
```
- A **Families Ads Solutions** designed for applications tagged at a children's audience.  
The solution is fully compatible with apps in the [Google Families Ads Program], read more below.
```gradle
implementation("com.cleveradssolutions:cas-families:3.9.2")
```
- A **Base SDK** of CleverAdsSolutions only without dependencies on third party adapters. Using only the base SDK, you can add any adapters separately.
```gradle
implementation("com.cleveradssolutions:cas-sdk:3.9.2")
```

In the following table, you can see all the ad networks supported by Clever Ads Solutions. And a list of partners that are included in the Optimal and Families Ads solutions.  

> <img alt="Info" src="https://github.com/cleveradssolutions/.github/blob/main/badge/info.svg"><br>
> To receive release updates [![Subscribe](https://img.shields.io/github/watchers/cleveradssolutions/CAS-Flutter?label=Subscribe&style=social)](https://github.com/cleveradssolutions/CAS-Flutter/subscription)   

| Network | Banner | Interstitial | Rewarded | Optimal | Families  | Notes |
|:-------:|:------:|:------------:|:--------:|:-------:|:---------:|:-----:|
| [CAS Base] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | [Notes][casNotes] |
| [Google Ads] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | [Notes][amNotes] |
| [Unity Ads] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | [Notes][unNotes] |
| [IronSource] | :heavy_minus_sign: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | [Notes][isNotes] |
| [AdColony] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | [Notes][acNotes] |
| [Kidoz] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :heavy_minus_sign: | :ballot_box_with_check: | [Notes][kzNotes] |
| [SuperAwesome] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :heavy_minus_sign: | :ballot_box_with_check: | [Notes][saNotes] |
| [Vungle] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | [Notes][vunNotes] |
| [InMobi] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | [Notes][imNotes] |
| [AppLovin] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :heavy_minus_sign: | [Notes][alNotes] |
| [Meta AN] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :heavy_minus_sign: | [Notes][metaNotes] |
| [Mintegral] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :heavy_minus_sign: | [Notes][minNotes] |
| [Pangle] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :heavy_minus_sign: | :heavy_minus_sign: |
| [Tapjoy] | :heavy_minus_sign: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :heavy_minus_sign: | [Notes][tjNotes] |
| [Yandex Ads] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :heavy_minus_sign: | [Notes][yaNotes] |
| [Chartboost] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :heavy_minus_sign: | :heavy_minus_sign: | [Notes][cbNotes] |
| [DigitalTurbine] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :heavy_minus_sign: | :heavy_minus_sign: | [Notes][dtNotes] |

> <img alt="Warning" src="https://github.com/cleveradssolutions/.github/blob/main/badge/warning.svg"><br>
> Please note that some ad networks require you to do Additional integration steps: [Google AdMob](Additional-Google-AdMob-steps), [Meta AudienceNetwork](Additional-Meta-AudienceNetwork-steps), [Yandex Mobile Ads](Additional-Yandex-Mobile-Ads-steps). 

## Advanced integration
Advanced integration makes it possible to choose any variations of mediation networks.  
Feel free not to use ready-made (`cas` or `cas-families`) solutions, and choose which mediated ad networks you want to integrate by copy following `dependencies` to `android/app/build.gradle` file.  
> <img alt="Warning" src="https://github.com/cleveradssolutions/.github/blob/main/badge/warning.svg"><br>
> When you are not using a ready-made solution, you must add a CAS Base (`cas-sdk`) dependency.  

> <img alt="Info" src="https://github.com/cleveradssolutions/.github/blob/main/badge/info.svg"><br>
> Adapter versions are updated frequently and you should use the latest versions.  
> To receive release updates [![Subscribe](https://img.shields.io/github/watchers/cleveradssolutions/CAS-Flutter?label=Subscribe&style=social)](https://github.com/cleveradssolutions/CAS-Flutter/subscription) 

All adapters for supported networks are found in the `com.cleveradssolutions` dependency group, and do not require additional SDK dependencies to be added.
## Certified ad SDKs of Google Designed for Families
The ad SDKs listed below are available for monetization to everyone.  
Also, these SDKs are certified for use in [Designed for Families](Google-Plays-Families-Policy) apps.
```groovy
  implementation("com.cleveradssolutions:ironsource:8.2.1.1")   // IronSource
  implementation("com.cleveradssolutions:google:23.0.0.0")      // Google Ads | Admob
  implementation("com.cleveradssolutions:unity:4.12.1.0")       // Unity Ads
  implementation("com.cleveradssolutions:kidoz:9.1.2.0")        // Kidoz
  implementation("com.cleveradssolutions:superawesome:9.4.0.0") // SuperAwesome
  implementation("com.cleveradssolutions:vungle:7.4.0.1")       // LiftoffMonetize
  implementation("com.cleveradssolutions:inmobi:10.7.5.0")      // InMobi
  implementation("com.cleveradssolutions:chartboost:9.7.0.0")   // Chartboost
  implementation("com.cleveradssolutions:fyber:8.3.0.0")        // DT Exchange
```

> [!NOTE]  
>  - The Google AdMob requires [Additional implementations](Additional-Google-AdMob-steps).
>  - To increase revenue from Google Ads or Unity Ads monetization, you need to add a dependency on the IronSource adapter.

## Other ad SDKs 
The ad SDKs listed below are available for monetization to everyone.
```groovy
  implementation("com.cleveradssolutions:mintegral:16.8.11.0")  // Mintegral
  implementation("com.cleveradssolutions:applovin:12.6.0.0")    // AppLovin
  implementation("com.cleveradssolutions:facebook:6.17.0.1")    // Meta Audience Network
  implementation("com.cleveradssolutions:pangle:6.1.0.7")       // Pangle
  implementation("com.cleveradssolutions:yandex:27.2.0.2")      // Yandex Ads
  implementation("com.cleveradssolutions:bigo:4.9.0.0")         // Bigo
  implementation("com.cleveradssolutions:startio:5.0.2.0")      // StartIO
  implementation("com.cleveradssolutions:hyprmx:6.4.1.0")       // HyprMX
```

> [!NOTE]  
> - The Meta Audience Network requires [Additional implementations](Additional-Meta-AudienceNetwork-steps).
> - The Yandex Ads requires [Additional implementations](Additional-Yandex-Mobile-Ads-steps), also do NOT provide monetization in COPPA protected regions.
> - The MyTarget is focused only on the CIS region.
> - The HyprMX is focused on the USA and Canada regions only. Your apps must be approved for monetization.

## Closed beta ad SDKs

> [!WARNING]  
> Access to the monetization of the beta ad sources is closed.  
> If you would like to monetize by one of these ad sources, please contact your account manager.

```groovy
  implementation("com.cleveradssolutions:ogury:5.8.0.0")        // Ogury
  implementation("com.cleveradssolutions:loopme:9.0.5.0")       // LoopMe
  implementation("com.cleveradssolutions:madex:1.5.1.1")        // Madex
  implementation("com.cleveradssolutions:smaato:22.0.2.1")      // Smaato
```

> [!NOTE]  
> - The Madex is focused on the CIS region only. Permission to access geolocation is already enabled in the SDK. Read more about [Geolocation data collection](https://madex.gitbook.io/madex-documentation/android-sdk/installing-and-configuring-the-sdk#geolocation-data-collection)
> - The Smaato is support Banner ads only.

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