## Network security configuration
The Audience Network Android SDK use `127.0.0.1` (localhost) as a caching proxy to cache media files in the SDK. Since Android 9, cleartext traffic (unencrypted HTTP) will be blocked by default, which will affect the functionality of media caching of the SDK and could affect user experience and ads revenue.  
> <img alt="Info" src="https://github.com/cleveradssolutions/.github/blob/main/badge/info.svg"><br>
> Read more on [Meta developers documentation](https://developers.facebook.com/docs/audience-network/android-network-security-config/)  

1. Create `android/app/src/main/res/xml/network_security_config.xml` file, add `domain-config` tag with sets `cleartextTrafficPermitted` attribute to `true`:
```xml
<?xml version="1.0" encoding="utf-8"?>
<network-security-config>
    <domain-config cleartextTrafficPermitted="true">
        <domain includeSubdomains="true">127.0.0.1</domain>
    </domain-config>
</network-security-config>
```
2. Add the `network_security_config.xml` file to your **android/app/src/main/AndroidManifest.xml**:
```xml
<manifest>
    <application 
		...
        android:networkSecurityConfig="@xml/network_security_config">
    </application>
</manifest>
```