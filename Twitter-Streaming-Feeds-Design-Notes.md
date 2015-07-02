Twitter Documentation that can be used-  
https://dev.twitter.com/streaming/overview  
We have 3 kind of streamings -  
1. Public Streams - Streams of the public data flowing through Twitter. Suitable for following specific users or topics, and data mining.  
2. User streams - Single-user streams, containing roughly all of the data corresponding with a single user’s view of Twitter.  
3. Site Streams - The multi-user version of user streams. Site streams are intended for servers which must connect to Twitter on behalf of many users.  
As from above explainations, we can use public streams and use its POST API -  
https://dev.twitter.com/streaming/reference/post/statuses/filter  

Twitter Libraries -  
1. hbc - https://github.com/twitter/hbc  
2. Twitter4J - http://twitter4j.org/en/index.html  
3. java-twitter - https://code.google.com/p/java-twitter/  
4. JTwitter - http://www.winterwell.com/software/jtwitter.php  
5. Create our own Apache Http Client to use Twitter Streaming APIs  