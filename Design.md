###Design Notes  

1. Acquire twitter feeds and filter by particular text (like company name, product name)
2. Analyze/Filter the feeds based on natural processing language
3. Persist the prominent information in the database  

The above steps will keep on polling every few minutes (decide on time interval) - this should be configurable by properties file.  

Technology -  
1. Spring Framework  
2. Postgres  
3. MongoDB  

Twitter Documentation that can be used-  
https://dev.twitter.com/streaming/overview  
We have 3 kind of streamings -  
1. Public Streams - Streams of the public data flowing through Twitter. Suitable for following specific users or topics, and data mining.  
2. User streams - Single-user streams, containing roughly all of the data corresponding with a single user’s view of Twitter.  
3. Site Streams - The multi-user version of user streams. Site streams are intended for servers which must connect to Twitter on behalf of many users.  
As from above explainations, we can use public streams and use its POST API -  
https://dev.twitter.com/streaming/reference/post/statuses/filter  