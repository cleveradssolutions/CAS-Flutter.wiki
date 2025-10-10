Native templates are code-complete views for your native ads, designed for fast implementation and easy modification. With native templates, the plugin provides prebuilt Android and iOS layouts for you, and you can customize the style of the native assets using a Dart API.

By default, if no `factoryId` is specified when loading a native ad, the standard CAS Template will be used to display the native ad content. Below is an example of how the CAS Template appears depending on the size of the `CASWidget`.

1. If the height is greater than 500, a large native ad layout is used.
<img height="500" alt="Image" src="https://github.com/user-attachments/assets/d4f60024-d821-464b-8b7f-5fd13fa92053" />

2. If the height is greater than 200, a medium layout is used.
<img width="300" alt="Image" src="https://github.com/user-attachments/assets/5794176e-7f94-424e-8b73-67f8c71a5abb" />

3. Otherwise, a banner layout is used.
<img width="300" alt="Image" src="https://github.com/user-attachments/assets/056947cd-e7ac-4eb5-920a-5b20025a5b1e" />

## Customize ad
The CAS Template can be customized by changing the colors of individual components and the font style using `NativeTemplateStyle` parameters when loading a native ad in Dart code.

- The background color.  
- The primary color for "Call to action" button background.  
- The text color for "Call To Action" button.  
- The Headline text color.  
- The Headline text font style.  
- The Secondary (other) text color.  
- The Secondary (other) text font style.  

## Load ad content
The following example loads a native ad using the `NativeTemplateStyle` with the default configuration:
```dart
class NativeAdExampleState extends State<NativeAdExample> {
  AdViewInstance? _nativeAd;
  
  void _loadAd() {
    CASNativeContent.load( 
      factoryId: 'nativeFactoryIdExample',  
        templateStyle: NativeTemplateStyle(  
        backgroundColor: Colors.white,  
        primaryColor: Colors.blueAccent,  
        primaryTextColor: Colors.white,  
        headlineTextColor: Colors.black,  
        headlineFontStyle: NativeTemplateFontStyle.bold,  
        secondaryTextColor: Colors.black12,  
        secondaryFontStyle: null,  
      ),
      onAdLoaded: (AdViewInstance ad) { 
        // Called when an ad is successfully loaded. 
        print('$ad loaded'); 
        setState(() { 
          _nativeAd = ad;
        });
      },  
    );
  }
}
```


***
> 🔗 **Next**  
> Use native ads as described on the [Get Started page](Native-Ads).