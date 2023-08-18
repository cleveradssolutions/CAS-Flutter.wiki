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
implementation 'com.cleveradssolutions:cas:3.2.4'
```
- A **Families Ads Solutions** designed for applications tagged at a children's audience.  
The solution is fully compatible with apps in the [Google Families Ads Program], read more below.
```gradle
implementation 'com.cleveradssolutions:cas-families:3.2.4' 
```
- A **Base SDK** of CleverAdsSolutions only without dependencies on third party adapters. Using only the base SDK, you can add any adapters separately.
```gradle
implementation 'com.cleveradssolutions:cas-sdk:3.2.4' 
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
| [MyTarget] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :heavy_minus_sign: | [Notes][mtNotes] |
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
```gradle
  implementation 'com.cleveradssolutions:google:22.1.0.0'      // Google Ads | Admob
  implementation 'com.cleveradssolutions:unity:4.7.1.0'        // Unity Ads
  implementation 'com.cleveradssolutions:ironsource:7.3.0.1'   // IronSource
  implementation 'com.cleveradssolutions:adcolony:4.8.0.10'    // AdColony
  implementation 'com.cleveradssolutions:kidoz:8.9.7.4'        // Kidoz
  implementation 'com.cleveradssolutions:superawesome:9.0.2.0' // SuperAwesome
  implementation 'com.cleveradssolutions:vungle:6.12.1.3'      // Vungle
  implementation 'com.cleveradssolutions:applovin:11.10.0.0'    // AppLovin
  implementation 'com.cleveradssolutions:inmobi:10.1.4.0'      // InMobi
  implementation 'com.cleveradssolutions:chartboost:9.3.0.0'   // Chartboost
```

## Not certified ad SDKs of Google Designed for Families
```gradle
  implementation 'com.cleveradssolutions:facebook:6.14.0.0'    // Meta Audience Network
  implementation 'com.cleveradssolutions:mytarget:5.16.5.0'    // MyTarget
  implementation 'com.cleveradssolutions:mintegral:16.4.41.2'  // Mintegral
  implementation 'com.cleveradssolutions:pangle:5.1.1.0'       // Pangle
  implementation 'com.cleveradssolutions:tapjoy:13.0.1.0'      // Tapjoy
  implementation 'com.cleveradssolutions:yandex:25.7.0.0'      // Yandex Ads
  implementation 'com.cleveradssolutions:fyber:8.2.3.1'        // DT Exchange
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