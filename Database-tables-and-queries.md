URLs:    
   { *uID -> URL text }

Tokens:
   { *tID -> Token text }

Postings:   
   _For each token, a list of URLs where it occurs with some attributes (location on the page etc.)_    
   { *tID -> [{*uID | token_location}, ...] }

Crawling queries:
1. INSERT into `URLs` IF UNIQUE `uID`
2. INSERT into `Tokens` IF UNIQUE `tID`
3. INSERT into `Postings` SINGLE ITEM UPDATE IF EXISTS PRESERVE SORTED ORDER

Search queries:
1. SELECT `uID` FROM `Postings` MATCH WHERE EXISTS tid1 AND tid2 AND ... AND tidN ORDER BY total distance between all tokens
|
|
