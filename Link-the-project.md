> :zap: Before you start  
> Make sure you have correctly [setup project settings](Home).
***

To link your project with the mediation settings, you need to have a registered account and an application in the CAS system.

> <img alt="Info" src="https://github.com/cleveradssolutions/.github/blob/main/badge/info.svg"><br>
> If you haven't created an CAS account and registered the app yet, now's a great time to do so.

If you just want to experiment or test the SDK, you can skip link your project.

1. Sign In https://cleveradssolutions.com.
2. Select the Applications section on the right panel.
3. Click the plus(**+**) button and follow the instructions on the form. It may take up to 30 minutes to register the app in the CAS system.
4. After the registration completed, click the **Action** button in the row of your application

![dashboardcasapps](https://user-images.githubusercontent.com/22005013/225905839-6b494a90-a400-49d9-a070-ae930e4ff225.jpg)  

## Add CAS settings resources
CAS uses a mediation configuration caching system to handle unexpected situations. 
1. Click **Download CAS settings** button.
2. A `cas_settings[settings_id].json` file will be downloaded.
3. Move your config file into the `android/app/src/res/raw/` directory of your app.  

### What do you need to know about this config file?
- The CAS config file contains unique, but non-secret identifiers for your project. 
- The configuration file is updated frequently, so we recommend that you regularly download the latest file for each new release.
- Please do not change the name of the file. Make sure the config file name is not appended with additional characters, like `(2)`.
- The `[settings_id]` is the internal unique identifier of the resource.  
- If you have multiple CAS manager IDs in your project, you must associate each CAS ID with a registered app in the CAS console so that each app can have its own `cas_settings[settings_id].json` file.

***
> 🔗 **Done! What’s Next?**  
> 
> - Follow additional steps to integrate some ad networks if used:
  >   - [Google AdMob](Additional-Google-AdMob-steps)
  >   - [Meta AudienceNetwork](Additional-Meta-AudienceNetwork-steps)
  >   - [Yandex Mobile Ads](Additional-Yandex-Mobile-Ads-steps)