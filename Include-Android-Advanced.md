> :zap: Before you start  
> Make sure you have correctly [setup the project](Home).
***

Advanced integration makes it possible to choose any variations of mediation networks.  

> [!NOTE]  
> You may choose not to integrate ad network adapters separately and skip this page. 
> Instead, integrate only ready-made Clever Ads Solutions.

## Mediation adapters
Just specify `true` for the adapters you want to use and all the necessary dependencies will be included in your application automatically.

```groovy
cas {  
    adapters {  
        casExchange = true
        ironSource = true  
        googleAds = true  
        unityAds = true  
        liftoffMonetize = true  
        chartboost = true  
        dtExchange = true  
        inMobi = true  
        kidoz = true  
        superAwesome = true    
        mintegral = true  
        appLovin = true  
        audienceNetwork = true  
        pangle = true  
        yandexAds = true  
        bigoAds = true  
        startIO = true  
        hyprMX = true  
    }  
}
```

> [!NOTE]  
>  - To increase revenue from Google Ads or Unity Ads monetization, you need to include the IronSource adapter.
>  - The Meta Audience Network requires [Additional implementations](Additional-Meta-AudienceNetwork-steps).
> - The Yandex Ads requires [Additional implementations](Additional-Yandex-Mobile-Ads-steps), also do NOT provide monetization in COPPA protected regions.
> - The HyprMX is focused on the USA and Canada regions only. Your apps must be approved for monetization.

## Closed beta ad adapters

> [!WARNING]  
> Access to the monetization of the beta ad sources is closed.  
> If you would like to monetize by one of these ad sources, please contact your account manager.

```groovy
cas {  
    adapters {
        ogury = true
        loopMe = true
        madex = true  
        smaato = true  
    }  
}
```

> [!NOTE]  
> - Please note that you may need to add additional [maven repositories](Home) for your project.
> - The Madex is focused on the CIS region only. Permission to access geolocation is already enabled in the SDK. Read more about [Geolocation data collection](https://madex.gitbook.io/madex-documentation/android-sdk/installing-and-configuring-the-sdk#geolocation-data-collection)
> - The Smaato is support Banner ads only.

## Cross-promotion
Cross promotion is an app marketing strategy in which app developers promote one of their titles on another one of their titles. Cross promoting is especially effective for developers with large portfolios of games as a means to move users across titles and use the opportunity to scale each of their apps. This is most commonly used by hyper-casual publishers who have relatively low retention, and use cross promotion to keep users within their app portfolio.

```groovy
cas {  
    adapters {  
        crossPromo = true  
    }  
}
```

> [!NOTE]  
> Contact our account manager if you are interested in cross-promotion.

***
> 🔗 **Done! What’s Next?**  
>
> - Follow additional steps to integrate some ad networks if used:
  >   - [Meta AudienceNetwork](Additional-Meta-AudienceNetwork-steps)
  >   - [Yandex Mobile Ads](Additional-Yandex-Mobile-Ads-steps)
> - Get started implementation with [Initialize CAS](Initialize-CAS)