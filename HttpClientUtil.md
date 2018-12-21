you can send a get request by just one line code.
``` java
String getDataDoGet(String url)
```
you can send a post request by just one line code too.
``` java
String getDataDoPost(String url, Map<String, String> params)
```
you can update the timeout.
``` java
void setConnectTimeout(Integer connectTimeout)
void setDataTimeout(Integer dataTimeout)
```
you should release resources by one line code when you finished use.
``` java
void closed()
```