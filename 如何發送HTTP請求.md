功能說明
--
按下按鈕後對特定的URL發送POST或GET請求

AndroidManifest
--
- `<uses-permission android:name="android.permission.INTERNET"/>`

Dependencies 
-- 
### Gradle
- `compile 'org.apache.httpcomponents:httpclient:4.5'`

Issues
-- 
* [POST requests can be submitted twice if the server closes a connection after the request is already sent](https://github.com/nahi/httpclient/issues/142)