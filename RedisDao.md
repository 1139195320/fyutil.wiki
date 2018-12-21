It's simple util to operate redis with java;

if you want to create a connection instance for localhost:6379
``` java
RedisDao dao = RedisDao.newInstance();
```
if you want to create a connection instance with your address and port
``` java
RedisDao dao = newInstance(yourUrl , yourPort);
```
The opeartion is simple, you can refer to the notes;
Tip:
  you should release resources when you use finished！
``` java
dao.close();
```