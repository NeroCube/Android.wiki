功能說明
--
按下按鈕後對特定的URL發送POST或GET請求

AndroidManifest
--
- `<uses-permission android:name="android.permission.INTERNET"/>`
- `<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>`
- `<uses-permission android:name="android.permission.ACCESS_WIFI_STATE"/>`

Dependencies 
-- 
### Gradle
- `compile 'com.android.support:appcompat-v7:22.2.0'`
- `compile 'org.apache.httpcomponents:httpclient:4.5'`
- `compile 'com.mcxiaoke.volley:library:1.0.+'`

Issues
-- 
* [POST requests can be submitted twice if the server closes a connection after the request is already sent](https://github.com/nahi/httpclient/issues/142)