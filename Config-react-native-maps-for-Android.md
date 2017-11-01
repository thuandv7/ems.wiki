
In your **android/app/build.gradle** file make sure you have this dependency:
`dependencies {`
   `compile project(':react-native-maps')`
   `...`
`}`
In your **android/settings.gradle** file make sure you have these lines of code:
`include ':react-native-maps'`
`project(':react-native-maps').projectDir = new File(rootProject.projectDir, '../node_modules/react-native-maps/lib/android')`
And finally in your `android/app/src/main/AndroidManifest.xml` file you will need to insert your API key inside the **<application>**.
`<application>`
    `<meta-data`
       `android:name="com.google.android.geo.API_KEY"`
       `android:value="INSERT GOOGLE MAPS API KEY HERE!!!!!!!"/>`
 `</application>`
And that’s it for the set-up…much easier than for iOS development! You can now include a <MapView> in your index.js file. Open up your Android Studio and make sure you have an emulator running before you run `**react-native run-android**`. But now you should have a map rendering on an Android, hooray!
If you get an error regarding Google play services then you need to make sure you chose an AVD that supports Google APIs.

Now for some real fun we can customize the styling of the map through the Google style generator. Select the style you like and then copy the json object into your code and then you can use those styles by customMapStyle.

Having fun yet?! Let’s show your current location on the map by using the built in Geolocation when you create a project with react-native init. And don’t worry if it shows that you’re in San Francisco that’s the default current location. If you run the simulator through your personal device it will show your actual current location.