###Design Notes  

1. Acquire twitter feeds and filter by particular text (like company name, product name)
2. Analyze/Filter the feeds based on natural processing language
3. Persist the prominent information in the database  

The above steps will keep on polling every few minutes (decide on time interval) - this should be configurable by properties file.  

Technology -  
1. Postgres  
2. MongoDB  
3. hbc library for Twitter Streaming  
4. Spring Data