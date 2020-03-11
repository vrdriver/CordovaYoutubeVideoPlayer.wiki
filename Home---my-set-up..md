I hope this helps you.

It's an ionic v3 app and it was painful to get this working.

What I am running with this:

`ionic --version`
`6.2.1`

`node -v`
`v10.15.3`




**This is my package.json**



`{`
  `"name": "package",`
  `"author": "Blue Tomato Media",`
  `"homepage": "http://mywebsite.org/",`
  `"private": true,`
  `"scripts": {`
    `"build": "ionic-app-scripts build",`
    `"serve": "ionic-app-scripts serve"`
  `},`
  `"dependencies": {`
    `"@angular/animations": "5.2.11",`
    `"@angular/common": "5.2.11",`
    `"@angular/compiler": "5.2.11",`
    `"@angular/compiler-cli": "5.2.11",`
    `"@angular/core": "^5.2.11",`
    `"@angular/forms": "5.2.11",`
    `"@angular/http": "5.2.11",`
    `"@angular/platform-browser": "5.2.11",`
    `"@angular/platform-browser-dynamic": "5.2.11",`
    `"@hapi/hoek": "^8.5.1",`
    `"@ionic-native/android-permissions": "~4.11.0",`
    `"@ionic-native/app-version": "~4.11.0",`
    `"@ionic-native/core": "~4.11.0",`
    `"@ionic-native/document-viewer": "~4.11.0",`
    `"@ionic-native/file": "~4.11.0",`
    `"@ionic-native/file-opener": "~4.11.0",`
    `"@ionic-native/file-transfer": "4.1.0",`
    `"@ionic-native/geolocation": "~4.11.0",`
    `"@ionic-native/globalization": "~4.11.0",`
    `"@ionic-native/in-app-browser": "~4.11.0",`
    `"@ionic-native/native-audio": "~4.11.0",`
    `"@ionic-native/network": "~4.11.0",`
    `"@ionic-native/onesignal": "^4.20.0",`
    `"@ionic-native/splash-screen": "~4.11.0",`
    `"@ionic-native/sqlite": "~4.11.0",`
    `"@ionic-native/status-bar": "~4.11.0",`
    `"@ionic-native/themeable-browser": "~4.11.0",`
    `"@ionic-native/toast": "~4.11.0",`
    `"@ionic-native/youtube-video-player": "^4.20.0",`
    `"@ionic/core": "4.0.0-beta.12",`
    `"@ionic/storage": "^2.2.0",`
    `"@ngx-translate/core": "^9.1.1",`
    `"@ngx-translate/http-loader": "^2.0.1",`
    `"angular-progress-http": "^1.0.0",`
    `"browserslist": "^4.8.7",`
    `"cordova": "^8.1.2",`
    `"cordova-android": "^7.1.4",`
    `"cordova-browser": "^5.0.4",`
    `"cordova-plugin-advanced-http": "^1.11.1",`
    `"cordova-plugin-android-permissions": "^1.0.2",`
    `"cordova-plugin-app-version": "^0.1.9",`
    `"cordova-plugin-document-viewer": "^0.9.13",`
    `"cordova-plugin-file": "^6.0.2",`
    `"cordova-plugin-file-opener2": "^3.0.0",`
    `"cordova-plugin-file-transfer": "^1.7.1",`
    `"cordova-plugin-globalization": "~1.11.0",`
    `"cordova-plugin-inappbrowser": "^3.2.0",`
    `"cordova-plugin-ionic-webview": "^1.2.0",`
    `"cordova-plugin-nativeaudio": "^3.0.9",`
    `"cordova-plugin-network-information": "^2.0.2",`
    `"cordova-plugin-splashscreen": "^5.0.3",`
    `"cordova-plugin-statusbar": "^2.4.3",`
    `"cordova-plugin-themeablebrowser": "^0.2.18",`
    `"cordova-plugin-whitelist": "git+https://github.com/apache/cordova-plugin-whitelist.git",`
    `"cordova-plugin-x-toast": "^2.7.2",`
    `"cordova-plugin-youtube-video-player": "git+https://github.com/christopherafbjur/CordovaYoutubeVideoPlayer.git",`
    `"cordova-sqlite-storage": "^4.0.0",`
    `"hoek": "^5.0.4",`
    `"intl": "^1.2.5",`
    `"ionic-angular": "^3.9.2",`
    `"ionic-audio": "3.2.2",`
    `"ionicons": "3.0.0",`
    `"ios-deploy": "^1.9.2",`
    `"linkifyjs": "^2.1.9",`
    `"loud-rejection": "^2.2.0",`
    `"onesignal-cordova-plugin": "^2.8.3",`
    `"rxjs": "^5.5.12",`
    `"signal-exit": "^3.0.2",`
    `"socks": "^2.3.3",`
    `"sw-toolbox": "3.6.0",`
    `"wp-api-angular": "^3.0.0-beta8",`
    `"zone.js": "0.8.10"`
  `},`
  `"devDependencies": {`
    `"@ionic/app-scripts": "^3.2.4",`
    `"typescript": "2.4.2"`
  `},`
  `"cordovaPlugins": [`
    `"cordova-plugin-whitelist",`
    `"cordova-plugin-statusbar",`
    `"cordova-plugin-device",`
    `"cordova-plugin-splashscreen",`
    `"ionic-plugin-keyboard"`
  `],`
  `"cordovaPlatforms": [`
    `"ios",`
    `{`
      `"platform": "ios",`
      `"version": "",`
      `"locator": "ios"`
    `}`
  `],`
  `"description": "Christians for Israel International",`
  `"cordova": {`
    `"plugins": {`
      `"cordova-plugin-x-toast": {},`
      `"cordova-plugin-whitelist": {},`
      `"cordova-plugin-splashscreen": {},`
      `"cordova-plugin-android-permissions": {},`
      `"cordova-plugin-statusbar": {},`
      `"cordova-plugin-ionic-webview": {},`
      `"cordova-plugin-advanced-http": {},`
      `"cordova-sqlite-storage": {},`
      `"cordova-plugin-globalization": {},`
      `"cordova-plugin-nativeaudio": {},`
      `"cordova-plugin-file": {},`
      `"cordova-plugin-file-opener2": {},`
      `"cordova-plugin-file-transfer": {},`
      `"cordova-plugin-inappbrowser": {},`
      `"cordova-plugin-network-information": {},`
      `"cordova-plugin-themeablebrowser": {},`
      `"cordova-plugin-app-version": {},`
      `"onesignal-cordova-plugin": {},`
      `"cordova-plugin-youtube-video-player": {}`
    `},`
    `"platforms": [`
      `"browser",`
      `"android"`
    `]`
  `},`
  `"optionalDependencies": {`
    `"bufferutil": "^4.0.1"`
  `}`
`}`






