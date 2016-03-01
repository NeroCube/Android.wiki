功能說明
--
對特定的URL發送POST或GET請求

[23以上版本](http://stackoverflow.com/questions/32153318/httpclient-wont-import-in-android-studio)

Implement
--

AndroidManifest
--
- `<uses-permission android:name="android.permission.INTERNET"/>`

Dependencies 
-- 
- `compile 'org.apache.httpcomponents:httpclient:4.5'`

Issues
-- 
- [POST requests can be submitted twice if the server closes a connection after the request is already sent](https://github.com/nahi/httpclient/issues/142)
- [Can't import org.apache.http.HttpResponse in android studio](http://stackoverflow.com/questions/32340629/cant-import-org-apache-http-httpresponse-in-android-studio)