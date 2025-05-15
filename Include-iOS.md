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

- [Automatically configure project](#automatically-configure-project)
- [Import the CAS framework](#import-the-cas-framework)
***

| Prerequisites      |       |
|--------------------|-------|
| XCode              | 16.1+ |
| Target Minimum iOS | 13.0  |

## Automatically configure project
Your project requires additional configurations that can be performed automatically by a special script.
1. Download the [casconfig.rb](https://github.com/cleveradssolutions/CAS-iOS/releases/download/3.9.9/casconfig.rb)
2. Place the script in directory with the app `.xcodeproj`
3. Open the terminal window and run command:
   ```
   cd into/your/project/folder/ios
   ```
4. Run ruby script:
   ```
   ruby casconfig.rb <CAS_ID>
   ```

<details>
<summary>What is CAS ID?</summary>

In most cases, a CASID is the same as your app store ID.  
You can find an app store ID in the URL of your app’s Apple App Store URL. For example, the URL is `apps.apple.com/us/app/id123456789` then app store ID is `123456789`.

If you haven't created an CAS account and registered an app yet, now's a great time to do so at https://cas.ai  
If you just want to experiment or test the SDK, you can skip the configuration your project.

</details>

<details>
<summary>What does the script do?</summary>

The script automatically performs the following integration steps:
- [x] SKAdNetwork Support
- [x] App Transport Security
- [x] Link the CAS project
- [X] Set User Tracking usage description
- [x] Set Google Ads App ID
- [x] Set Delay app measurement

</details>

> [!NOTE]  
> Repeat the script before every update of the application to make sure you are using up-to-date configurations.

Check the additional features of the script by running the command:
```
ruby casconfig.rb --help
```
The source code for the script can be found in the repository [here](https://github.com/cleveradssolutions/CAS-iOS/tree/master/Script%20XCodeConfig).

> [!TIP]  
> Instead of using the `casconfig.rb` script, you can manually complete [additional steps to configure your project](Manually-configure-project). (Not recommended)

#### Swift Package Manager
The CAS framework are not yet available on Swift Package Manager.

#### Swift Package Manager
The CAS framework are not yet available on Swift Package Manager.

#### Manual download
For projects where you cannot use CocoaPods during Xcode build, you need to manually collect all frameworks from the CAS Pod dependencies and add them to the project. Our script, which can be found in the repository [here](https://github.com/cleveradssolutions/CAS-iOS/tree/master/Script%20PodFrameworks), will assist you with this process.

## CocoaPods
Follow these steps to integrate CAS.AI framework with [CocoaPods](http://guides.cocoapods.org/using/getting-started.html).  CocoaPods is a dependency manager for Objective-C and Swift; it automates and simplifies the SDK integration process.
#### Open your project's Podfile
The `Podfile` is a specification that describes the dependencies of the targets of one or more Xcode projects. You could use a `pod init` command to create the `Podfile` with smart defaults.

#### Add CAS pods source url to the beginning of the file:
```ruby
source 'https://github.com/cleveradssolutions/CAS-Specs.git'
```

### Mediated Networks
CAS.AI SDK offers three integration paths. Choose one based on your app’s target audience.
If you're unsure which solution best fits your application, please contact your account manager.

Add one of the following lines of Clever Ads Solutions to your apps's target build configuration.

> [!NOTE]  
> To receive release updates [![Subscribe](https://img.shields.io/github/watchers/cleveradssolutions/CAS-iOS?label=Subscribe&style=social)](https://github.com/cleveradssolutions/CAS-iOS/subscription)

#### Optimal Ads Solution
Recommended for **most applications** targeting a **general or mixed audience**. Includes a broad set of stable, high-performance networks:   
[Google Ads], [Unity Ads], [IronSource], [LiftoffMonetize], [InMobi], [Yandex Ads], [Mintegral], [Pangle], [Chartboost], [DTExchange], [AppLovin], [AudienceNetwork], [Bigo], CASExchange.
```ruby
pod 'CleverAdsSolutions-SDK/Optimal', '4.0.2'
```

#### A Families Ads Solution
Required for applications **directed exclusively at children** and fully compatible with the [Children’s Online Privacy Protection Act (COPPA)](https://www.ftc.gov/tips-advice/business-center/privacy-and-security/children%27s-privacy). Networks included:  
[Google Ads], [Unity Ads], [IronSource], [LiftoffMonetize], [InMobi], [Yandex Ads], [Mintegral], [Chartboost], [DTExchange], [Kidoz], [SuperAwesome].
```ruby
pod 'CleverAdsSolutions-SDK/Families', '4.0.2'
```

The families ads solution is NOT intended for apps in [Apple Kids Category](Apple-Kids-Category).

### Check project’s build settings
- Open Xcode `<Project>.xcodeproj`
- Go to the Build Settings section for the app target
- Find the `OTHER_LDFLAGS` property, if customized.
- Make sure the `$(inherited)` flag is at the beginning of the list.

### Install pods to the project
Open the terminal window and run:
```
cd into/your/project/folder
```
Run pod install with repo update:
```
pod update
```

Make sure that after `Pod installation complete` in the terminal, there are no issues that need to be fixed. Repeat the installation after resolving issues.

> [!NOTE]  
> Read more about [Cocoapods troubleshooting](https://guides.cocoapods.org/using/troubleshooting.html#using-the-cocoapods-project).

### Open XCode Workspace
Make sure to always open the Xcode workspace instead of the project file when building your project:
```
open <Project>.xcworkspace
```


## User Tracking usage description
To display the App Tracking Transparency authorization request for accessing the IDFA, update your `Info.plist` to add the [NSUserTrackingUsageDescription](https://developer.apple.com/documentation/bundleresources/information_property_list/nsusertrackingusagedescription) key with a custom message describing your usage. Below is an example description text:
```xml
<key>NSUserTrackingUsageDescription</key>
<string>Your data will remain confidential and will only be used to provide you a better and personalised ad experience</string>
```
Some examples include:
- Your data will remain confidential and will only be used to provide you a better and personalised ad experience
- Your data will be used to provide you a better and personalised ad experience
- Your data will be used to create a customized experience tailored to your interests
- Allowing tracking will enable more personalized ads for you
- We try to show ads for apps and products that will be most interesting to you based on the apps you use
- This identifier will be used to deliver personalized ads to you
- This only uses device info for more interesting and relevant ads

> [!NOTE]  
> Name in Xcode Property List Editor: Privacy - Tracking Usage Description

#### (optional) Localizing User Tracking usage description
To optimize performance and to improve the user experience, you can localize the `NSUserTrackingUsageDescription` string. Please follow the [Documentation > Xcode > Localization](https://developer.apple.com/documentation/xcode/localization) instructions to learn how to localize your app.  
The table below gives you a variety of localizations that you can use at your discretion.

| Locale          | Description                                                                                                                                   |
|-----------------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| English (en)    | Your data will remain confidential and will only be used to provide you a better and personalised ad experience                               |
| German (de)     | Ihre Daten bleiben vertraulich und werden nur dazu verwendet, Ihnen ein besseres und personalisiertes Werbeerlebnis zu bieten                 |
| French (fr)     | Vos données resteront confidentielles et seront utilisées uniquement pour vous offrir une expérience publicitaire meilleure et personnalisée  |
| Spanish (es)    | Sus datos permanecerán confidenciales y solo se utilizarán para brindarle una experiencia publicitaria mejor y personalizada                  |
| Ukrainian (uk)  | Ваші дані залишатимуться конфіденційними та використовуватимуться лише для надання вам кращої та персоналізованої реклами                     |
| Russian (ru)    | Ваши данные останутся конфиденциальными и будут использоваться только для предоставления вам более качественной и персонализированной рекламы |
| Portuguese (pt) | Seus dados permanecerão confidenciais e serão usados apenas para lhe proporcionar uma experiência publicitária melhor e personalizada         |
| Japanese (ja)   | お客様のデータは機密として保持され、より優れたパーソナライズされた広告エクスペリエンスを提供するためにのみ使用されます                                                                                   |
***
> 🔗 **Next**  
>  [Initialization](Initialize-CAS)